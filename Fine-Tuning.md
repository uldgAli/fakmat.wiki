FAKMAT is a regular fast-plate-ocr model, so you can continue training it on your own cameras or on another country's plates. The model card's GPL-3.0 license applies to the weights you produce.

## What you need

- The Keras weights: download `fakmat-model-v1.2-keras.zip` from [Releases](https://github.com/uldgAli/fakmat/releases/latest). It holds `fakmat-v1.2.keras` (the trainable weights) and `fakmat-v1.2_model_config.yaml` (the architecture). You can also start from the base model `cct-s-v2-global` published by fast-plate-ocr.
- Labeled plate crops: a few thousand is a good start. Even a few hundred from your own cameras help.
- A CPU is enough. A GPU makes it faster.

## 1. Prepare the data

Put crops in a folder and write a CSV in fast-plate-ocr format:

```csv
image_path,plate_text,plate_region
crops/000001.jpg,34DMO101,Turkey
crops/000002.jpg,34TST01,Turkey
```

Lessons from building FAKMAT:

- **Split by plate, not by image.** If the same car is in both train and test, your test score will be too high. Hash the plate text to choose the split.
- **Hand-check the test set.** Automatic labels were 7% wrong in our data. A wrong exam hides real progress.
- **Cap crops per car.** Regular cars appear hundreds of times. We kept at most 40 per plate and camera.
- **Drop tiny plates** (narrower than ~40 px).

## 2. Install the training tools

```bash
python3 -m venv venv-train
source venv-train/bin/activate
pip install "fast-plate-ocr[train]==1.1.0"
```

We used Keras 3.15 with the PyTorch backend for training and the TensorFlow backend for ONNX export.

## 3. Train

```bash
KERAS_BACKEND=torch fast-plate-ocr train \
  --model-config-file fakmat-v1.2_model_config.yaml \
  --plate-config-file fakmat-v1.2.yaml \
  --annotations train.csv \
  --val-annotations val.csv \
  --weights-path fakmat-v1.2.keras \
  --epochs 8 --batch-size 32 --lr 0.0002 \
  --early-stopping-patience 3 --early-stopping-metric val_plate_acc \
  --output-dir output
```

These are the settings of our nightly rounds, which continue from an already fine-tuned model. Starting from the base model, we used `--epochs 20 --lr 0.0005 --early-stopping-patience 5`. The command above was tested end to end with fast-plate-ocr 1.1.0 and Keras 3.15.1.

`fakmat-v1.2.yaml` (in `models/`) is the plate config: alphabet, input size and country list. To start from the base model instead, use fast-plate-ocr's `cct_s_v2_global` weights and config files.

## 4. Export to ONNX

```bash
mkdir -p export
KERAS_BACKEND=tensorflow fast-plate-ocr export \
  --model output/<run>/best.keras --format onnx \
  --plate-config-file fakmat-v1.2.yaml \
  --save-dir export/
```

## 5. Compare before you switch

Never replace a working model because the training log looks good. Grade both on the same hand-checked test set (see [Evaluation](https://github.com/uldgAli/fakmat/wiki/Evaluation#reproducing-on-your-data)) and keep the new one only if it reads more plates correctly. All 14 of our nightly candidates since v1.2 failed this check, some by only one plate.

## Sharing back

Results on other plate formats, and labeled data you are allowed to share, help FAKMAT grow. See [Roadmap](https://github.com/uldgAli/fakmat/wiki/Roadmap).
