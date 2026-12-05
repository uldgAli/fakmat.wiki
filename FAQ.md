**What does FAKMAT do?**
It reads the text on a cropped license plate image. It does not find plates in a photo; pair it with a plate detector (see [Using the Model](https://github.com/uldgAli/fakmat/wiki/Using-the-Model)).

**Which plates does it support?**
Turkish plates. Other formats may partly work, but they are not tested. Multi-format support is on the [Roadmap](https://github.com/uldgAli/fakmat/wiki/Roadmap).

**Do I need a GPU?**
No. It reads a crop in about 10 ms on a desktop CPU.

**Is the training data included?**
No. The training images come from real vehicles at our gates and stay on our servers. Only the trained model is published.

**Can the model reveal the plates it was trained on?**
The model file contains weights and the alphabet/country configuration. It contains no images or plate list. It is a small character reader, not a database of plates.

**Can I use it commercially?**
Yes, under the terms of GPL-3.0. If you distribute software that includes FAKMAT, that software must also be offered under GPL-3.0 with its source. Read the [LICENSE](https://github.com/uldgAli/fakmat/blob/main/LICENSE) and ask a lawyer if unsure.

**Is reading plates legal?**
It depends on where and why. Plate numbers are personal data in many countries (KVKK in Turkey, GDPR in the EU). You are responsible for lawful use: a clear purpose, signage, retention limits and access control.

**Why is my plate read wrong?**
Usually the crop is too small, blurred, or washed out by glare, or the plate is not Turkish. Check the lowest per-character confidence; values well below 0.8 mean the model is unsure. Reading several frames of the same car and combining them helps a lot.

**How do I check the download is intact?**
`sha256sum -c SHA256SUMS` in the `models` folder. Both files must print `OK`.

**Why the name FAKMAT?**
It is the name of the system the model was built for and runs on.

**How do I report a problem or share results?**
Open an issue on GitHub.
