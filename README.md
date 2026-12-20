# Grid Core — Traceformer 记忆机制（V1.0）

分层记忆池：L1（段内）→ L2 → L3 → L4

- `traceformer/modules/grid_memory.py` — 记忆池 / 槽 / 读写 / 衰减 / 压缩（`compress_state`）
- `traceformer/injection.py` — 主动注入 `MemoryInjector`（历史文档/图片，可重复注入）
- `traceformer/modules/grid_memory_layer.py` — 使用记忆的注意力层
- `traceformer/modules/sparse_focus.py` — 稀疏聚焦（段内因果 + 记忆槽，无全量 attention）

要点：记忆本身没有 attention（打分 + top-k）；读打分 = 语义 TAG 余弦 + 词法 TAG 余弦 + 命中/年龄；写入 = IDF top-S token 选槽。

---

**主仓库**: https://github.com/Ansel-official/traceformer · **论文**: [Traceformer V1.0 论文](https://github.com/Ansel-official/traceformer/blob/main/docs/42-paper-v1.0.md) · **站点**: https://ansel-official.github.io/traceformer/

MIT License · © 2026 Ansel (Ansel-official)
