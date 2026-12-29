# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，17469 字节，SHA-256 `897a693b2c503c87d95cd2a485bab0317009b1f2fcac1cc7416fe80a2ba0020e`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 23292 个字符的 base64 串；`base64.b64decode(...)` 后应为 17469 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `1caacdead1dd09d5ababaa7b4929936b416b92e200e3fc25d6cc577ba46661bd` | 6000 | `dae2b3417b617f42a4218ce2b721b0ad4d9100b17934e08f4cfea19b39e105f9` |
| `part02.txt` | 8000 | `dc2c7f59495b33e54f8bcfae546aa4e99bafa49fa49b5cbcef9a59a0b3e6f232` | 6000 | `50b5ac99be8c0140938843a4c3bad97e14a66e1b774033df1a1e9efae275717d` |
| `part03.txt` | 7292 | `f51b7114ff3e3ba9fc0a82cdc766a763346c0c40247bf0c9981ce6c3a2e0b90d` | 5469 | `180f4fe21922ed84128c16dafa9f7610917d712cdb8503ad0f69b290fbc550fd` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "1caacdead1dd09d5ababaa7b4929936b416b92e200e3fc25d6cc577ba46661bd", "decoded_bytes": 6000, "decoded_sha256": "dae2b3417b617f42a4218ce2b721b0ad4d9100b17934e08f4cfea19b39e105f9"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "dc2c7f59495b33e54f8bcfae546aa4e99bafa49fa49b5cbcef9a59a0b3e6f232", "decoded_bytes": 6000, "decoded_sha256": "50b5ac99be8c0140938843a4c3bad97e14a66e1b774033df1a1e9efae275717d"}, {"part": "part03.txt", "chars": 7292, "text_sha256": "f51b7114ff3e3ba9fc0a82cdc766a763346c0c40247bf0c9981ce6c3a2e0b90d", "decoded_bytes": 5469, "decoded_sha256": "180f4fe21922ed84128c16dafa9f7610917d712cdb8503ad0f69b290fbc550fd"}]
```

