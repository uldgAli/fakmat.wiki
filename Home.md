<p align="center"><img src="https://raw.githubusercontent.com/uldgAli/fakmat/main/assets/logo.svg" alt="FAKMAT" width="380"></p>

# FAKMAT

FAKMAT is a license plate reader (OCR model) fine-tuned on real parking-gate traffic. It is a small ONNX model (5.3 MB) that reads a cropped plate image in about 10 ms on a normal CPU, and reads **97.3%** of the plates in our human-checked exam exactly right.

It runs every day at the entry and exit gates of a university campus in Istanbul, on ordinary IP cameras and a CPU-only server. Today it is trained on **Turkish plates**. The model underneath supports many countries, and FAKMAT will grow to read many more plate types (see the [Roadmap](https://github.com/uldgAli/fakmat/wiki/Roadmap)).

## Start here

| If you want to… | Read |
|---|---|
| Read your first plate in two minutes | [Quick Start](https://github.com/uldgAli/fakmat/wiki/Quick-Start) |
| Install it properly (Linux, Windows, macOS, GPU, Docker) | [Installation](https://github.com/uldgAli/fakmat/wiki/Installation) |
| Put it in your own code, or run it without Python libraries | [Using the Model](https://github.com/uldgAli/fakmat/wiki/Using-the-Model) |
| Know exactly what the model is, and what it is not | [Model Card](https://github.com/uldgAli/fakmat/wiki/Model-Card) |
| See how it was trained, step by step | [How FAKMAT Was Built](https://github.com/uldgAli/fakmat/wiki/How-FAKMAT-Was-Built) |
| Check the numbers | [Evaluation](https://github.com/uldgAli/fakmat/wiki/Evaluation) |
| Train it further on your own plates | [Fine-Tuning](https://github.com/uldgAli/fakmat/wiki/Fine-Tuning) |
| Know what comes next | [Roadmap](https://github.com/uldgAli/fakmat/wiki/Roadmap) |
| Get a quick answer | [FAQ](https://github.com/uldgAli/fakmat/wiki/FAQ) |

## What you get

- `fakmat-v1.2.onnx`: the model.
- `fakmat-v1.2.yaml`: the alphabet, input size and country list the model needs.
- Three runnable examples: read a crop, find and read plates in a full photo, and run with ONNX Runtime only.
- A model card, checksums and third-party notices.

Get them by cloning the repository or by downloading `fakmat-model-v1.2.zip` from [Releases](https://github.com/uldgAli/fakmat/releases/latest).

## What is not included

FAKMAT is published as a model. The training images, the plates we saw and the rest of our parking system (cameras, panel, barrier control) are not part of this project. No real plate or personal data is in the repository or in the model file.

## License

GPL-3.0. The base model it was fine-tuned from (fast-plate-ocr, MIT) and the public datasets we used (CC BY 4.0) are credited in [THIRD_PARTY_NOTICES.md](https://github.com/uldgAli/fakmat/blob/main/THIRD_PARTY_NOTICES.md).
