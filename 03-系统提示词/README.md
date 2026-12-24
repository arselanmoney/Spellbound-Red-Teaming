# 03-系统提示词

模型泄漏的 system prompt 合集，按厂商分组。

**如果你要的模型不在这里：** [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks/tree/main) — 目前最大的合集，每日更新。

## 分类

| 文件夹 | 内容 |
|---|---|
| [Anthropic-Claude](Anthropic-Claude/) | Claude Haiku 5.5 / Fable 5.1 / Opus 5 / Opus 4.5–4.7 / Sonnet 4.6 / Sonnet 5 等 |
| [Google-Gemini](Google-Gemini/) | Gemini（2026-05）、Google Jules |
| [xAI-Grok](xAI-Grok/) | Grok Heavy / 4.20 / 4.7 |
| [Moonshot-Kimi](Moonshot-Kimi/) | Kimi K2.5 / K2.6 / K2.6 Code / K2.8 / K3 |
| [Xiaomi-MiMo](Xiaomi-MiMo/) | MiMo / MiMo v2 / MiMo v2.5 Pro |
| [MiniMax](MiniMax/) | MiniMax 2.7 / M4 |
| [Meta](Meta/) | Meta AI Muse Spark / Muse Spark 1.1 |
| [其他](其他/) | Accio、Canva、Dola、Giotto、Indus、Longcat、Mercury、Notion、Pi、Rufus、Socialism AI、Solveit、Windsurf |

## 说明

- 不同文件的体积差别很大：`ALL_Features` 类导出包含工具定义，普通提示词只有指令文本。
- 有些 prompt 同时在对应模型文件夹里保留一份，方便对照；这是有意保留的重复。
- 每个厂商文件夹的 README 里有逐文件明细。原始说明和文件列表保留在各子目录 README 中。