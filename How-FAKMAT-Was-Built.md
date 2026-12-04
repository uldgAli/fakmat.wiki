# How FAKMAT Was Built

This page tells the whole story: where we started, how the data was labeled without leaking test plates into training, how the model was trained, and how it keeps learning without ever getting worse.

```mermaid
flowchart LR
  A[Gate camera<br/>event photos] --> B[Find and crop plates]
  B --> C[Keep only trusted labels]
  C --> D{Split by plate hash<br/>75 / 10 / 15}
  D --> E[train]
  D --> F[val]
  D --> G[test: 582 crops<br/>checked by a person]
  E & F --> H[Fine-tune<br/>cct-s-v2-global]
  H --> I[Export ONNX]
  I --> J{Exam}
  G --> J
  J --> K[v1.0 → v1.1 → v1.2]
```

## 1. Choosing a base model

We did not train from scratch. We compared open plate readers and picked fast-plate-ocr's `cct-s-v2-global`:

| | |
|---|---|
| Library | fast-plate-ocr 1.1.0 (MIT) |
| Architecture | CCT (Compact Convolutional Transformer), small |
| Tokenizer | Conv2D 48 → MaxBlurPooling → Conv2D 80 → 96 → 112 (SiLU), patch 2, positional embedding |
| Encoder | 5 transformer layers, 2 heads, dimension 112, stochastic depth 0.12, DyT normalisation |
| Input | 128 × 64 RGB, aspect ratio not kept |
| Output | 10 character slots over `0-9 A-Z` + `_` padding, plus a country head |
| Size | ~5.3 MB as ONNX |

Why: it runs fast on a CPU, it has an open license, it gives a probability for every character (our decision logic depends on that), and it fine-tunes well. Out of the box it already read **95.0%** of our exam plates correctly. Most of its remaining errors were specific to our cameras: steep angles, headlight glare, night images and distant cars.

## 2. Collecting crops from our own gates

Our parking system stores a photo of every passage. We turned those photos into training data:

1. A plate detector (`yolo-v9-t-640-license-plate-end2end`) finds plates in each photo.
2. Plates narrower than 40 px are dropped.
3. Each crop is read by the base model, and the crop closest to the known label is kept.
4. The label and the reading may differ by at most 3 characters (1 for the weakest label source). Otherwise the crop is dropped. This removes crops of the wrong car in the same photo.
5. At most 40 crops (15 for validation and test) are kept per plate and camera, so a single regular car cannot dominate.

All processing ran on our own server. The scripts never print plate text; they only report counts.

## 3. Trusting labels

A photo's plate text is only used as a label when it comes from a trusted source:

| Source | Condition | Crops |
|---|---|---|
| Operator | An operator confirmed the plate in the parking panel | 21 |
| Registered list | The plate is in the registered vehicle list | 4,935 |
| Repeat | The same plate was seen on at least 3 different days | 1,452 |

Everything else was ignored. Total: **6,408 crops**.

We then added **2,723 extra crops**, but only of plates already in the training split. For a plate seen only once, two independent readers (`cct-s-v2-global` and `global-plates-mobile-vit-v2`) had to read the label exactly.

## 4. A split that cannot cheat

```python
def split(plate):
    h = int(hashlib.sha256((SALT + plate).encode()).hexdigest(), 16) % 100
    return "test" if h < 15 else "val" if h < 25 else "train"
```

The split is by **plate**, not by image. All crops of one car land on the same side, so the model cannot pass the exam by remembering a car it trained on. The rule is fixed, so every later training round uses the same split.

| Split | Crops |
|---|---|
| train | 5,404 (+ 2,723 extra) |
| val | 422 |
| test | 582 |

## 5. Checking the exam by hand

Training labels only need to be "very likely right". The exam must be exactly right. So a person reviewed all 582 test crops one by one on a small review page that shows the crop and the readers' guesses (keys 1-9 pick a guess, 0 marks it unreadable, or type the correct text).

This review showed that **7% of the automatic labels were wrong**, which is why the automatic label itself scores only 93.0% on the corrected exam.

## 6. Fine-tuning

Training ran on a CPU (Keras with the PyTorch backend) at the lowest process priority, so the cameras on the same server were never slowed down.

```bash
KERAS_BACKEND=torch nice -n 19 fast-plate-ocr train \
  --model-config-file cct_s_v2_global_model_config.yaml \
  --plate-config-file cct_s_v2_global_plate_config.yaml \
  --annotations train.csv \
  --val-annotations val.csv \
  --weights-path cct_s_v2_global.keras \
  --epochs 30 --batch-size 32 --lr 0.0005 \
  --early-stopping-patience 8 --early-stopping-metric val_plate_acc \
  --output-dir output
```

| Parameter | Value | Parameter | Value |
|---|---|---|---|
| `lr` | 0.0005 | `batch_size` | 32 |
| `final_lr_factor` | 0.01 | `epochs` | 30 (upper limit) |
| `warmup_fraction` | 0.05 | `early_stopping_patience` | 8 |
| `weight_decay` | 0.0005 | `early_stopping_metric` | `val_plate_acc` |
| `clipnorm` | 1.0 | `use_ema` | true |
| `plate_loss` | cce | `region_loss_weight` | 0.1 |
| `plate_loss_weight` | 0.9 | `seed` | 1 |

Then export to ONNX:

```bash
mkdir -p export
KERAS_BACKEND=tensorflow fast-plate-ocr export \
  --model output/<run>/best.keras --format onnx \
  --plate-config-file cct_s_v2_global_plate_config.yaml \
  --save-dir export/
```

The result was **FAKMAT v1.0: 561 / 582 (96.4%)**.

## 7. Learning every night, safely

The model keeps learning from new traffic. Every night at 01:30:

```mermaid
flowchart TD
  A[New confirmed crops] --> B{At least 50 new<br/>since last round?}
  B -- no --> X[Skip]
  B -- yes --> C[Training pool]
  C --> D[Fine-tune from the<br/>last accepted version]
  D --> E[Export ONNX]
  E --> F{Exam gate}
  F -- better than current --> G[Candidate]
  F -- not better --> H[Rejected]
  G -. a person approves .-> I[Goes live]
```

**What goes into the pool**

| Source | What |
|---|---|
| Original data | The train and validation crops above |
| Corrections | Crops whose label a person corrected or marked unreadable |
| Live | Crops from passages the system read with a strong decision, plus plates an operator typed in for cars it could not read |
| External, human-read | Crops from public datasets typed by a person |
| External, automatic | Public-dataset crops with an automatic label (rules below), at most 6 per plate |

Test-split plates never enter training through any of these routes.

**Nightly training settings**: 8 epochs, learning rate 0.0002, early stopping patience 3, starting from the last accepted version (the very first round used 20 epochs and 0.0005 from the base model).

**The exam gate**: a new version that reads fewer exam plates than the live one is rejected. On the small external set it may fall behind by at most one crop, because that set is tiny and noisy. Going live is never automatic; a person approves it, and rolling back is the same one-step switch.

| Version | Trained | Started from | Exam | External | Result |
|---|---|---|---|---|---|
| v1.0 | 6 Nov 2026 | cct-s-v2 | 561/582 | 9/9 | superseded |
| v1.1 | 11 Nov 2026 | cct-s-v2 | 563/582 | 8/9 | superseded |
| **v1.2** | 13 Nov 2026 | v1.1 | **566/582 (97.3%)** | 8/9 | **live, published** |
| v1.3 | 15 Nov 2026 | v1.2 | 555/582 | 7/9 | rejected |
| v1.4 | 17 Nov 2026 | v1.2 | 562/582 | 7/9 | rejected |
| v1.5 | 18 Nov 2026 | v1.2 | 560/582 | 7/9 | rejected |
| v1.6 – v1.16 | 19 Nov – 3 Dec 2026 | v1.2 | 556–565/582 | | all rejected |

The gate did its job: all 14 nightly candidates trained after v1.2 (best: 565/582) read slightly worse than v1.2, so none of them reached the gates. v1.2 is still the live model.

## 8. Public datasets and automatic labels

Two public Turkish plate datasets were added:

| Dataset | License | Images | How it was used |
|---|---|---|---|
| [Turkish Number Plates](https://universe.roboflow.com/plakatanima-vnt3k/turkish-number-plates) (Roboflow) | CC BY 4.0 | 4,858 train + 438 valid + 210 test | Boxes only, no text. Crops were read by our readers and confirmed |
| [Turkish License Plate 250](https://zenodo.org/records/23369685) (Zenodo) | CC BY 4.0 | 250 | The file name is the plate; 247 crops (no plate found in 3 images) |

Reviewing every external crop by hand would have taken months, so an external crop may enter training automatically if:

- **The set has its own label** (the file name): that label is used, unless both of our readers agree on a different valid plate. Those conflicts go to a person.
- **The set has no label**: two independent readers (FAKMAT v1.0 and `cct-s-v1`) must read the same valid Turkish plate, character for character.

How reliable is that? On the Roboflow set, all 40 automatically-labeled crops that a person later checked were correct. On the Zenodo set the two readers agreed on 218 crops; 210 matched the file name, and of the 8 that did not, 6 were cases where the readers were right and the file name was wrong. That is why conflicts always go to a person.

Rules: a human answer always wins over an automatic one; at most 6 automatic crops per plate; automatic labels never enter the exam.

## 9. Privacy

- The training images never left our server, and they are not published.
- The scripts that build datasets print only counts, never plate text.
- The published model contains weights and the alphabet/country configuration only.
