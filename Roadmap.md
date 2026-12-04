# Roadmap

FAKMAT is trained on Turkish plates today. That is where our cameras are. The goal is a reader that handles **many plate types** with the same small, CPU-friendly model.

## Now: v1.2

- Turkish plates, single line, from fixed parking-gate cameras.
- 97.3% exact plate accuracy on a 582-crop human-checked exam.
- Retrained nightly on our own traffic; only versions that beat the live model are kept.

## Next

| Area | What we want to add |
|---|---|
| More Turkish plate styles | Two-line plates, motorcycle plates, special series, plates on trucks and trailers |
| More cameras | Data from different angles, resolutions and lighting, so FAKMAT works beyond our own gates |
| Other countries | Start with neighbouring and European formats; the base model already has a country head for 66 regions |
| Publishing updates | Release new versions when they pass the exam, with the exam score in the release notes |
| Benchmarks | Results on public datasets so others can compare |

## How you can help

- **Try it** on your own plates and open an issue with the numbers: country, camera type, number of crops, accuracy.
- **Share labeled crops** you have the right to share (for example under CC BY 4.0), especially for non-Turkish formats.
- **Report failures**: describe the conditions (night, glare, angle). Do not post images of real plates in public issues unless you are allowed to.
