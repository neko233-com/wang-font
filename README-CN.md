# wang-font

[English](README.md) | 简体中文

TTF/OTF sfnt 表目录解析。

## API

- `Parse(hex)` 解析 TTF/OTF 或 TTC 第 0 个字体；`ParseFace(hex, faceIndex)` 按索引解析真实 TTC v1/v2 字体
- 读取 `head`（unitsPerEm、indexToLocFormat）、`hhea`（ascender/descender/lineGap/numHMetrics）与 `maxp`（numGlyphs）
- Hex 输入 API：拒绝非法/奇数长度 hex、越界字体索引、目录或表记录越界、重复或长度不足的必要指标表。TTC 表偏移相对集合起始位置。仅元数据解析，不是完整字体校验、字形整形或栅格化。

## 测试

```bash
wang test tests/Font.test.wang
wang test --native tests/Font.test.wang
```
