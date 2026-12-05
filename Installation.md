FAKMAT is a single ONNX file plus a small YAML file. Anything that can run ONNX models can run it. The easiest route is Python with the `fast-plate-ocr` library, which handles resizing and decoding for you.

## Requirements

| | |
|---|---|
| Python | 3.12 or newer (the pinned numpy needs 3.12) |
| OS | Linux, Windows or macOS, x86-64 or ARM64 |
| Hardware | Any modern CPU. A GPU is optional |
| Disk | ~6 MB for the model, ~300 MB for the Python libraries |

## Download

**Option A: clone the repository** (model and examples together)

```bash
git clone https://github.com/uldgAli/fakmat.git
cd fakmat
```

**Option B: download the release**

Go to [Releases](https://github.com/uldgAli/fakmat/releases/latest) and download `fakmat-model-v1.2.zip`. It contains:

```text
fakmat-v1.2.onnx
fakmat-v1.2.yaml
SHA256SUMS
MODEL_CARD.md
LICENSE
THIRD_PARTY_NOTICES.md
```

**Check the download** (recommended):

```bash
cd models                     # or the folder you unzipped
sha256sum -c SHA256SUMS       # macOS: shasum -a 256 -c SHA256SUMS
```

Both lines must say `OK`.

## Install the Python libraries

```bash
python3 -m venv venv
source venv/bin/activate              # Windows: venv\Scripts\activate
pip install -r examples/requirements.txt
```

`examples/requirements.txt` pins the versions we tested:

| Package | Version | Why |
|---|---|---|
| `fast-plate-ocr[onnx]` | 1.1.0 | loads the model, resizes, decodes |
| `open-image-models` | 0.6.0 | plate detector for full images (only `read_image.py` needs it) |
| `onnxruntime` | 1.31.1 | runs the model |
| `opencv-python-headless` | 5.0.0.93 | reads images |
| `numpy` | 2.5.4 | arrays |
| `pyyaml` | ≥ 6 | reads the model config (only `onnx_only.py` needs it) |

Need only crops, without the detector? `pip install "fast-plate-ocr[onnx]==1.1.0"` is enough.

## GPU (optional)

FAKMAT is fast enough on CPU for live cameras. If you still want a GPU:

```bash
pip uninstall -y onnxruntime
pip install onnxruntime-gpu==1.31.1
```

Then create the reader with `device="cuda"` (or `--device cuda` in `read_crop.py`).

## Docker (optional)

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY models/ models/
COPY examples/ examples/
RUN pip install --no-cache-dir -r examples/requirements.txt
ENTRYPOINT ["python", "examples/read_crop.py"]
```

```bash
docker build -t fakmat .
docker run --rm -v "$PWD/examples/samples:/data" fakmat /data/plate-34DMO101.jpg
```

## Troubleshooting

| Problem | Fix |
|---|---|
| `cannot read image` | Check the path. OpenCV cannot read some formats (HEIC); convert to JPG/PNG |
| `no plate found` | The plate is too small or too dark. Try a larger image, or crop it yourself and use `read_crop.py` |
| `ModuleNotFoundError: yaml` | `pip install pyyaml` |
| The detector download fails | `read_image.py` needs internet on its first run. Run it once on a connected machine, or use your own detector |
| Wrong characters on non-Turkish plates | Expected for now: see [Roadmap](https://github.com/uldgAli/fakmat/wiki/Roadmap) |
