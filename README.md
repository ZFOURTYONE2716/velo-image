# image

PNG decoding and encoding for Velocodex, in pure Velo. No external
dependency beyond `compress` for the zlib stream.

Decoding covers every 8-bit non-interlaced color type - grayscale, RGB,
palette, gray+alpha and RGBA - and always yields RGBA pixels, so callers
handle one layout. Encoding writes RGBA PNGs.

## Modules

| import | contents |
|---|---|
| `pkg:image` | `png_decode`, `png_encode_rgba`, `PngImg` |

## Installation

```toml
# your project's velo.toml
[dependencies]
image = "github:ZFOURTYONE2716/velo-image"
```

## Quick start

```velo
import "pkg:image" as img

var img = png_decode(read_file("logo.png"))
if img.ok:
    println(str(img.w) + "x" + str(img.h))     // dimensions
    var rgba = img.rgba                        // 4 bytes per pixel, row major
else:
    println("bad png: " + img.err)

var out = png_encode_rgba(img.w, img.h, img.rgba)
write_file("copy.png", out)
```

## API

- `png_decode(data: Str) -> PngImg` - validates the signature and chunks,
  inflates the IDAT stream (zlib), undoes the per-row filters (None, Sub, Up,
  Average, Paeth) and widens to RGBA.
- `png_encode_rgba(w, h, rgba) -> Str` - IHDR (8-bit RGBA, no interlace),
  IDAT with filter 0 rows compressed by `zlib_encode`, IEND. CRCs are
  computed for every chunk.
- `PngImg` - `ok`, `w`, `h`, `rgba`, `err`.

## Scope

- 8-bit samples only; 16-bit images are rejected with a clear error.
- Interlaced (Adam7) images are not supported.
- No ancillary chunks are interpreted (gamma, ICC, text); palette images use
  PLTE and ignore tRNS.
- The encoder writes filter type 0 for every row; the output is valid but not
  size-optimized.

## Testing

```sh
velocodex run tests/png_smoke.velo
```

The smoke test decodes fixtures of every color type, re-encodes them and
checks the results: an independent decoder confirms identical dimensions and
pixels.
