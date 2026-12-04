# Model Card

## Summary

| | |
|---|---|
| Name | FAKMAT |
| Version | v1.2 (released 2026-12-04, trained 2026-11-13) |
| Task | Optical character recognition of a cropped license plate image |
| Plate formats | Turkish |
| Architecture | CCT (Compact Convolutional Transformer), small |
| Base model | fast-plate-ocr `cct-s-v2-global` (MIT) |
| Format | ONNX (opset produced by tf2onnx 1.17) |
| File | `models/fakmat-v1.2.onnx`, 5,282,389 bytes |
| SHA-256 | `daacc3a7fb7565a936dd226f7a9184e042b4a0197ec303d154ddb6b8d763a4ab` |
| License | GPL-3.0 |

## Intended use

- Reading plates at parking gates, barriers and access control points, from fixed IP cameras.
- Running on ordinary servers without a GPU.
- As the OCR stage after a plate detector. The model expects an image that contains only the plate.

Not intended for:

- Finding plates in a full image. Use a plate detector first (see `examples/read_image.py`).
- Plate formats other than Turkish. They may read partly, but they were not tested.
- Any use that tracks or identifies people without a lawful basis. Plate numbers are personal data in many countries (for example under KVKK in Turkey and GDPR in the EU). You are responsible for using this model lawfully.

## Input and output

| Tensor | Type and shape | Meaning |
|---|---|---|
| `input` | `uint8 [batch, 64, 128, 3]` | RGB plate crop resized to 128 × 64; the aspect ratio is not preserved; linear interpolation |
| `plate` | `float32 [batch, 10, 37]` | For each of 10 character slots, a probability over `0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ_` (`_` is padding) |
| `region` | `float32 [batch, 66]` | Probability over the 66 countries listed in `fakmat-v1.2.yaml` |

The text is the most likely character in each slot, with trailing `_` removed. The per-character probabilities are useful as a confidence score: in our system a reading is trusted only when every character is confident, and several frames of the same car are combined.

## Training data

| Source | Crops | Notes |
|---|---|---|
| Our gate cameras, training split | 5,404 | Event photos from three campuses; labels from operator confirmation, the registered vehicle list, or the same plate seen on 3+ different days |
| Our gate cameras, extra training crops | 2,723 | Training-split plates only; a once-seen plate was kept only if two independent readers both read the label exactly |
| Our gate cameras, validation | 422 | |
| Live readings and human labels (nightly training) | grows every day | Only strong decisions and human-confirmed plates |
| Turkish Number Plates (Roboflow, CC BY 4.0) | training split | Human-read or doubly-confirmed automatic labels |
| Turkish License Plate 250 (Zenodo, CC BY 4.0) | training split | File name is the label; conflicting cases were left to a human |

The images are not published. The split into train, validation and test is made by a SHA-256 hash of the plate text, so all crops of one vehicle are on the same side and the model cannot pass the exam by remembering a car.

## Evaluation

The exam is 582 plate crops from our cameras whose plates fall into the test split. A person checked each one. A crop counts as correct only if the whole plate is read exactly.

| Model | Correct | Exact plate accuracy |
|---|---|---|
| Automatic label (before human check) | 541 | 93.0% |
| fast-plate-ocr `cct-s-v2-global` (base) | 553 | 95.0% |
| FAKMAT v1.0 | 561 | 96.4% |
| FAKMAT v1.1 | 563 | 96.7% |
| **FAKMAT v1.2** | **566** | **97.3%** |

On a small external set of 9 human-read crops, v1.2 read 8 correctly. Speed: ~10 ms per crop with ONNX Runtime on an Intel Core i7-8700 CPU, batch size 1.

## Limitations

- Trained and tested on Turkish plates from one site's cameras. Angles, resolution, lighting and plate styles very different from ours may lower accuracy.
- Very small plates (narrower than about 40 px in the frame), strong glare, heavy motion blur and dirty plates cause most of the remaining errors.
- Two-line plates were rare in our data.
- The region (country) output comes from the base model's head and was not a target of our fine-tuning.

## Ethics and privacy

- No plate text, image or personal data is included in this repository or in the model file.
- The model reads text; it does not recognise people, faces or vehicles.
- Deploy it with signage, retention limits and access control appropriate to your jurisdiction.
