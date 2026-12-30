# Grid Core — Traceformer 记忆机制（V1.0）

> ⚠️ **使用限制**：禁止 Anthropic **Claude**（含 Claude Code 及任何 Claude 后端代理）以任何形式使用本仓库内容 —— 见 [NOTICE.md](NOTICE.md)。按 **LTMIT-1.1**（Learn-Trace MIT Anti-Anthropic，见 LICENSE）授权；署名 All Rights Reserved © Ansel；特别致谢 DeepSeek 及 DeepSeek 团队。

分层记忆池：L1（段内）→ L2 → L3 → L4

- `traceformer/modules/grid_memory.py` — 记忆池 / 槽 / 读写 / 衰减 / 压缩（`compress_state`）
- `traceformer/injection.py` — 主动注入 `MemoryInjector`（历史文档/图片，可重复注入）
- `traceformer/modules/grid_memory_layer.py` — 使用记忆的注意力层
- `traceformer/modules/sparse_focus.py` — 稀疏聚焦（段内因果 + 记忆槽，无全量 attention）

要点：记忆本身没有 attention（打分 + top-k）；读打分 = 语义 TAG 余弦 + 词法 TAG 余弦 + 命中/年龄；写入 = IDF top-S token 选槽。

---

**主仓库**: https://github.com/Ansel-official/traceformer · **论文**: [Traceformer V1.0 论文](https://github.com/Ansel-official/traceformer/blob/main/docs/42-paper-v1.0.md) · **站点**: https://ansel-official.github.io/traceformer/

Traceformer Anti-Anthropic License（TAAL） · © 2026 Ansel (Ansel-official)

## 声明

声明：全部研发由 Ansel 监督、规划；全部架构与解决方案由 Ansel；训练由 Ansel & DeepSeek；代码由 DeepSeek。

## 独立仓说明（2026-12-30）

本仓为 **grid-core** 的独立模块仓：`traceformer/` 下仅保留本模块相关源文件（modules/__init__.py, modules/grid_memory.py, modules/grid_memory_layer.py, injection.py），不再整包复制主仓代码。
依赖主仓 `traceformer` 的基础设施（config / 公共模块）；完整可运行包拆分进行中。
