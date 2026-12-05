## The exam

- **582 plate crops** from our gate cameras, day and night.
- Only plates in the **test split** (chosen by a hash of the plate text). No crop of these vehicles was ever used for training.
- **Every crop was checked by a person**. Crops a person could not read were removed.
- Scoring is strict: a crop is correct only if **the whole plate** is read exactly. One wrong character means wrong.

## Results

| Model | Correct | Exact plate accuracy |
|---|---|---|
| Automatic label (before the human check) | 541 | 93.0% |
| fast-plate-ocr `cct-s-v2-global` (base model) | 553 | 95.0% |
| FAKMAT v1.0 | 561 | 96.4% |
| FAKMAT v1.1 | 563 | 96.7% |
| **FAKMAT v1.2 (published)** | **566** | **97.3%** |

Fine-tuning removed **13 of the 29 errors** the base model made on our exam (45% fewer errors).

External set (9 human-read crops from public datasets that fall into the test split): v1.2 reads 8 of 9.

## Speed

| Hardware | Batch | Time per crop |
|---|---|---|
| Intel Core i7-8700, ONNX Runtime 1.31, CPU | 1 | ~10 ms |

Measured over 50 runs after one warm-up run, model only (no image loading, no detector).

## What the remaining errors look like

We have not published a per-crop breakdown of the 16 remaining errors. On our cameras the hard cases are typically:

- **Glare**: headlights or low sun wash out one or more characters.
- **Very small or distant plates**: few pixels per character.
- **Motion blur** at night with long exposure.
- **Look-alike characters** when the image is poor: `0`/`O`/`D`, `8`/`B`, `1`/`I`.

In a live system most of these are fixed by reading several frames of the same car and combining them; see [Using the Model](https://github.com/uldgAli/fakmat/wiki/Using-the-Model#deciding-when-to-trust-a-reading).

## Reproducing on your data

You can grade FAKMAT on your own labeled crops in a few lines:

```python
import csv
from fast_plate_ocr import LicensePlateRecognizer

reader = LicensePlateRecognizer(onnx_model_path="models/fakmat-v1.2.onnx",
                                plate_config_path="models/fakmat-v1.2.yaml", device="cpu")
rows = list(csv.DictReader(open("labels.csv")))         # columns: image_path, plate_text
preds = reader.run([r["image_path"] for r in rows])
correct = sum(p.plate == r["plate_text"] for p, r in zip(preds, rows))
print(f"{correct}/{len(rows)} = {correct / len(rows):.1%}")
```

If you run FAKMAT on another country's plates or another camera setup, we would love to hear the numbers; open an issue.
