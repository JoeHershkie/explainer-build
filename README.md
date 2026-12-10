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
