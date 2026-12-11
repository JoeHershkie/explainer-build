# explainer-build

Built file for the real-time visual explainer's chat drawings. Chat widgets load
`explainer.js` from jsDelivr:

    https://cdn.jsdelivr.net/gh/JoeHershkie/explainer-build@<tag>/explainer.js

This repo holds only the minified build. The source lives in a private repo.

## Bundled libraries (each under its own licence)
- d3 (ISC), topojson-client (ISC), world-atlas 110m outlines (ISC; Natural Earth, public domain)
- KaTeX (MIT, see lib/katex/LICENSE)
- three.js (MIT)
- 3Dmol.js (BSD-3-Clause)
- SmilesDrawer (MIT, see lib/smiles-drawer.LICENSE.md)

## On-device voice (voice/)
- Kitten TTS micro v0.8 (Apache-2.0, see voice/LICENSE.md), split into parts under 20 MB. Run in the browser by kitten-tts-webgpu (MIT), loaded from jsDelivr's npm mirror. Used only where the browser has WebGPU; otherwise the system voice reads.
