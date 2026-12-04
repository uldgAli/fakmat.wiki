# Using the Model

## The two-stage pipeline

FAKMAT reads plates; it does not find them. A complete reader has two stages:

```mermaid
flowchart LR
  A[Camera frame] --> B[Plate detector<br/>finds plate boxes]
  B --> C[Crop each plate]
  C --> D[FAKMAT<br/>reads the text]
  D --> E[Check format and confidence]
```

If your camera already gives you plate crops (many ANPR cameras do), skip the detector.

## With fast-plate-ocr (recommended)

```python
from fast_plate_ocr import LicensePlateRecognizer

reader = LicensePlateRecognizer(
    onnx_model_path="models/fakmat-v1.2.onnx",
    plate_config_path="models/fakmat-v1.2.yaml",
    device="cpu",              # "cuda" or "auto" with onnxruntime-gpu
)

# One file, many files, or numpy arrays (RGB, any size; the library resizes)
results = reader.run(["a.jpg", "b.jpg"], return_confidence=True)
for r in results:
    print(r.plate)             # "34DMO101"
    print(r.char_probs)        # one probability per character
    print(r.region, r.region_prob)
```

Passing a list runs one batch, which is faster than calling `run` in a loop.

## Full images with a detector

```python
import cv2
from open_image_models import create_detector

detector = create_detector("yolo-v9-t-640-license-plate-end2end", providers=["CPUExecutionProvider"])
frame = cv2.imread("scene.jpg")                       # BGR
for det in detector.predict(frame):
    b = det.bounding_box
    crop = cv2.cvtColor(frame[b.y1:b.y2, b.x1:b.x2], cv2.COLOR_BGR2RGB)
    print(reader.run(crop, return_confidence=True)[0].plate)
```

See [`examples/read_image.py`](https://github.com/uldgAli/fakmat/blob/main/examples/read_image.py) for the full version with format checks.

Tip: ignore plates narrower than about 40 px. They are usually too blurry to read and were excluded from our training data.

## ONNX Runtime only

To embed FAKMAT in another stack (C++, C#, Java, Go, JavaScript), this is all you need to reproduce.

**Input**

| | |
|---|---|
| Name | `input` |
| Type | `uint8` |
| Shape | `[batch, 64, 128, 3]` (height 64, width 128, RGB, channels last) |
| Preprocessing | Convert to RGB, resize to 128 × 64 with linear interpolation. Do **not** keep the aspect ratio, do **not** normalise; pass raw 0-255 bytes |

**Outputs**

| Name | Shape | Meaning |
|---|---|---|
| `plate` | `[batch, 10, 37]` | For each of 10 slots, probabilities over `0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ_` |
| `region` | `[batch, 66]` | Probabilities over the `plate_regions` list in the YAML |

**Decoding**: take the most likely character in each slot, join them, and strip trailing `_`.

```python
import cv2, numpy as np, onnxruntime as ort

ALPHABET = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ_"
session = ort.InferenceSession("models/fakmat-v1.2.onnx", providers=["CPUExecutionProvider"])

img = cv2.cvtColor(cv2.imread("plate.jpg"), cv2.COLOR_BGR2RGB)
img = cv2.resize(img, (128, 64), interpolation=cv2.INTER_LINEAR)[None].astype(np.uint8)
plate, region = session.run(["plate", "region"], {"input": img})
idx = plate[0].argmax(-1)
text = "".join(ALPHABET[i] for i in idx).rstrip("_")
confidence = plate[0].max(-1)[: len(text)]
print(text, confidence.min())
```

The complete script is [`examples/onnx_only.py`](https://github.com/uldgAli/fakmat/blob/main/examples/onnx_only.py).

## Deciding when to trust a reading

The model always returns some text. Our production system uses these rules, which work well with FAKMAT:

1. **Format.** Accept only text that matches a valid plate format. For Turkish plates:

   ```python
   import re
   TURKISH_PLATE = re.compile(r"^(0[1-9]|[1-7]\d|8[01])([A-Z]\d{4,5}|[A-Z]{2}\d{3,4}|[A-Z]{3}\d{2,3})$")
   ```

   (province code 01-81; then 1 letter + 4-5 digits, 2 letters + 3-4 digits, or 3 letters + 2-3 digits)

2. **Weakest character.** Look at the lowest per-character probability, not the average. One uncertain character makes the whole plate uncertain.

3. **Several frames.** A camera sees a passing car in many frames. Read the plate in each and combine them (for example, sum the probabilities per character slot over frames, or take the text read most often). This removes most single-frame errors caused by blur and glare.

## Performance

Measured with ONNX Runtime 1.31 on an Intel Core i7-8700 (6 cores), batch size 1: **~10 ms per crop** for the model alone. Larger batches are faster per crop. In our deployment one CPU server reads several camera streams in real time alongside the detector.
