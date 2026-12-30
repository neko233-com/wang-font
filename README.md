# wang-font

English | [简体中文](README-CN.md)

TTF/OTF sfnt table directory parser.

## APIs

- `Parse(hex)` selects standalone TTF/OTF or collection face 0; `ParseFace(hex, faceIndex)` selects an exact TTC v1/v2 face
- Reads `head` (unitsPerEm, indexToLocFormat), `hhea` (ascender/descender/lineGap/numHMetrics) and `maxp` (numGlyphs)
- Hex input API rejects malformed/odd hex, invalid selected face or directory, out-of-range records and duplicate/undersized required metric tables. TTC offsets are absolute from the collection origin. This is a bounded metadata parser, not full font checksum/outline validation, shaping or rasterization.
- Exact `ByteCodec` dependency lock: `e5fda831df8bcdfb8f518cdf58fb2223ad042fce` (normal v3 named-source install).

## Test

```bash
wang test tests/Font.test.wang
wang test --native tests/Font.test.wang
```
