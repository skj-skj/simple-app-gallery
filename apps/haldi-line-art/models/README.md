# Models

Line-drawing models used by the ✨ AI styles. They run entirely in the browser; photos are never uploaded.

| File | Style | Source |
|---|---|---|
| `coloring-book-768.onnx` | "contour": bold, clean outlines | `informative-drawings_contour_768x768.onnx` |
| `sketch-768.onnx` | "anime": detailed pencil sketch | `informative-drawings_anime_768x768.onnx` |

- Model: *Informative Drawings: Learning to generate line drawings that convey geometry and semantics*, C. Chan, F. Durand, P. Isola, CVPR 2022 — https://github.com/carolineec/informative-drawings (MIT, see `LICENSE`).
- ONNX export: https://huggingface.co/x-Liola-x/informative-drawings-onnx (MIT).
- Input: 1×3×768×768 RGB in [0, 1] (`inputs`). Output: 1×1×768×768 drawing in [0, 1], 0 = ink (`outputs`).
