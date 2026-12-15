# HEIC photo decoding

The Atlas uses the browser's native photo decoder first. If it cannot open an HEIC or HEIF photo, it lazily loads a local copy of **heic-to 1.6.7**. Conversion happens on-device. The Atlas reads GPS from the original before it creates a JPEG thumbnail.

- [heic-to 1.6.7 corresponding source, build instructions and licenses](https://github.com/hoppergee/heic-to/tree/78345a3fcdb4a1d70d513fce2646aeff0127f7ba)
- Bundled executable: upstream `dist/iife/heic-to.js` (unmodified; Git blob `3954b65444fa867b2ae695851516efaa56b04544`), licensed LGPL-3.0 with its libheif/libde265 components. Upstream source and dependency references are under the pinned revision. The decoder is a separate, replaceable script.
- The accompanying `HEIC-LICENSE.txt` reproduces the upstream notice.
