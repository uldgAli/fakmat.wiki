You need Python 3.12 or newer and `git`. No GPU is needed.

## 1. Get the model

```bash
git clone https://github.com/uldgAli/fakmat.git
cd fakmat
```

No git? Download `fakmat-model-v1.2.zip` from the [latest release](https://github.com/uldgAli/fakmat/releases/latest) and unzip it, then download the repository's `examples/` folder with **Code → Download ZIP**.

## 2. Install the libraries

```bash
python3 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r examples/requirements.txt
```

## 3. Read a plate

```bash
python examples/read_crop.py examples/samples/plate-34DMO101.jpg
```

Expected output:

```text
examples/samples/plate-34DMO101.jpg	34DMO101	lowest char confidence 0.841	region Turkey
```

`lowest char confidence` is the probability of the least certain character. Close to 1 means every character is clear.

## 4. Read plates in a full photo

`read_crop.py` needs an image of only the plate. For a whole camera frame, find the plates first:

```bash
python examples/read_image.py examples/samples/scene-34DMO101.jpg
```

```text
box=(487,517,790,585) detector=0.50 plate=34DMO101 lowest_char=0.874 (valid)
```

The first run downloads the plate detector (a few MB). `valid` means the text matches the Turkish plate format.

## 5. Try your own images

```bash
python examples/read_image.py /path/to/your/photo.jpg
python examples/read_crop.py crop1.jpg crop2.jpg crop3.jpg
```

Next: [Using the Model](https://github.com/uldgAli/fakmat/wiki/Using-the-Model) shows how to call FAKMAT from your own code.
