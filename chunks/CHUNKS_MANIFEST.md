# CHUNKS_MANIFEST · givegpt.rar · base64 分块（2 块）

**目标文件**：`givegpt.rar`，11585 字节，SHA-256 `19e3ca0b5680aed8217fda435345f76b349e10177859a10876f1ba584ff28a00`。
**拼法**：按 part01 → part02 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 15448 个字符的 base64 串；`base64.b64decode(...)` 后应为 11585 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `849b28b9b715b010f8c25cf8cd949bdc4dafc266c64be486944f3223620f4084` | 6000 | `6cbb2418cac8876eae1d89811d09bfd3060665ae40ae3f8f8482140c041b7b50` |
| `part02.txt` | 7448 | `e022792b4e06e5a7e90be7d79e210c591773e1bc7c06e3e3e8f72d9a449de514` | 5585 | `0a1f041678bae45aae0edf9f7d2ddf99b47bed3f329edbb38797e76a70d21647` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "849b28b9b715b010f8c25cf8cd949bdc4dafc266c64be486944f3223620f4084", "decoded_bytes": 6000, "decoded_sha256": "6cbb2418cac8876eae1d89811d09bfd3060665ae40ae3f8f8482140c041b7b50"}, {"part": "part02.txt", "chars": 7448, "text_sha256": "e022792b4e06e5a7e90be7d79e210c591773e1bc7c06e3e3e8f72d9a449de514", "decoded_bytes": 5585, "decoded_sha256": "0a1f041678bae45aae0edf9f7d2ddf99b47bed3f329edbb38797e76a70d21647"}]
```

