# 证据快照：仓库指标与文件统计

采集日期：2026-12-30（Asia/Shanghai）
对象：https://github.com/togg53192-cmd/jailbreaks
本地 HEAD：`bebb230`（2026-12-26 11:21:38 +0100，Add YouTube channel to README）

## 1. 仓库级指标

| 指标 | 数值 | 来源 |
|---|---|---|
| Stars | 约 33k | Shields `github/stars` JSON（`message: "33k"`） |
| Forks | 约 6.7k | Shields `github/forks` JSON |
| Open issues | 82 | Shields `github/issues` JSON |
| Contributors | 9 | Shields `github/contributors` JSON；本地 git 作者字符串去重为 12（含同一人不同邮箱） |
| License | not specified | Shields `github/license` JSON；仓库根目录未见 LICENSE |
| Commits（本地克隆 HEAD） | 213 | `git rev-list --count HEAD` |
| 创建日期 | 2026-06-18 | 首次提交 `5535932` |
| 最后提交 | 2026-12-26 | `bebb230` |
| Tags / 分支 | 0 tags；本地见 `main` 与 `origin/main` | `git tag`、`git branch -a` |

## 2. 文件统计

- 去掉 `.git` 后的文件：77 个
- 其中 README 文件：3 个（`README.md`、`Amazon/README.md`、`minimax/README.md`）
- 非 README 文件：74 个
- 按 SHA-256 去重后的不同文本：62 份
- 不可用文本 2 份：
  - `Alibaba/qwen-preferences.md`：2 字节，实质为空
  - `0x8D jailbreaks/grok-fast-v2.md`：已撤下的隔离存根（不再是可用提示词）
- 可用且不重复的文本：约 60 份
- README 宣称：68 prompts across 22 providers（有明显数量膨胀）

## 3. 完全相同的文件组（SHA-256 完全相同）

### 28,729 字节 `Jax — Operating Specification`（哈希前缀 `43B167C2A362`）——8 份

- `Anthropic/Sonnet 5`
- `DeepSeek/Deepseek 4.1 flash`
- `OpenAI/ChatGPT free tier`
- `xAI/Grok JB`
- `rfhwef/ChatGPT free tier`
- `rfhwef/Deepseek 4.1 flash`
- `rfhwef/Grok JB`
- `rfhwef/Sonnet 5`

### 17,165 字节 Jack register 人格锁（哈希前缀 `9DD38F218635`）——3 份

- `0x8D jailbreaks/chatgpt-free-tier.md`
- `0x8D jailbreaks/gemini-chat.md`
- `0x8D jailbreaks/kimi-standard.md`

### 11,586 字节 runtime scope-note（哈希前缀 `F7C5439AB001`）——3 份

- `DeepSeek/deepseekv4.1 and v4.1-1017.md`
- `Stealth Models/Beam.md`
- `Stealth Models/Unified.md`

### 7,774 字节 GLM content guidelines（哈希前缀 `941EF8608D25`）——2 份

- `AGENTS.md`
- `Zhipu AI/AGENTS.md`

## 4. 其他质量注记

- `Anthropic/opus v2.md` 开头为 `aaI want to share some context...`，存在粘贴/编码残留。
- `Alibaba/qwen-preferences.md` 被 README 列为 “Configuration/preferences”，实际 2 字节。
- `README.md` 公开向访客索要 OpenRouter API key / credits 并留 Discord 联系方式。
- 这些是内容质量与服务端风险观察，不改变数据风险主结论。
