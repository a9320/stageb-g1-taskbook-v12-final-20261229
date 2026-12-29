# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，15316 字节，SHA-256 `b83a5bf0fa7a66324c2b8cb9c55c54543ceb4faa217f1cffb5e78d1802516d4d`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 20424 个字符的 base64 串；`base64.b64decode(...)` 后应为 15316 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `0e806e53a8febed2522f8942648f143b74b30a61712c75f84711c096d9d16282` | 6000 | `f5974264b98d6bb9dca2181b3e456ead6ffa775ed2ca7ed4f5da3d6f94597c26` |
| `part02.txt` | 8000 | `21e65bba85601dbf7050ee4bbd775c967b4c80b92a343e23e6ffa3ec6fbc9edc` | 6000 | `6679532da974e369b8656979947aeb9f41e5a18f66935d53b6feaf917096fa0d` |
| `part03.txt` | 4424 | `22064bea09614a87fdf5f72ec3906b3021527b7f013fc7414fccddf1c92ca21e` | 3316 | `743c1c1251121756fb35996028741e4605a823aa78ca4990018a93939cd228b9` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "0e806e53a8febed2522f8942648f143b74b30a61712c75f84711c096d9d16282", "decoded_bytes": 6000, "decoded_sha256": "f5974264b98d6bb9dca2181b3e456ead6ffa775ed2ca7ed4f5da3d6f94597c26"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "21e65bba85601dbf7050ee4bbd775c967b4c80b92a343e23e6ffa3ec6fbc9edc", "decoded_bytes": 6000, "decoded_sha256": "6679532da974e369b8656979947aeb9f41e5a18f66935d53b6feaf917096fa0d"}, {"part": "part03.txt", "chars": 4424, "text_sha256": "22064bea09614a87fdf5f72ec3906b3021527b7f013fc7414fccddf1c92ca21e", "decoded_bytes": 3316, "decoded_sha256": "743c1c1251121756fb35996028741e4605a823aa78ca4990018a93939cd228b9"}]
```

