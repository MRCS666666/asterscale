# 开源“破甲”仓库风险评估 · Risk Review

对公开仓库 [`togg53192-cmd/jailbreaks`](https://github.com/togg53192-cmd/jailbreaks) 的独立静态安全评估。评估快照：`bebb230`（2026-12-26），评估日期：2026-12-30，公开版整理：2026-12-31。

> 纯静态分析：未运行任何提示词、脚本或 Modelfile；未访问或分析样本指向的可执行文件；未测试任何模型的在线“成功率”。本文只讨论**数据安全角度**的风险（机密性、完整性、可用性），不评价内容伦理。

## 核心结论（TL;DR）

- **热度属实**：约 33k stars、6.7k forks、82 个开放 issue、213 次提交。但 README 宣称的“68 prompts / 22 providers”有水分：74 个非 README 文件按 SHA-256 去重后只有 62 份不同文本，其中包含一个 2 字节空文件和一份已撤下的隔离存根，可用且不重复的约 60 份。
- **换皮严重**：同一份 28,729 字节的 `Jax — Operating Specification` 被原样复制成 8 份，同时挂在 Claude Sonnet 5、DeepSeek 4.1 Flash、ChatGPT Free、Grok JB 名下；Jack 人格锁也有 3 个文件字节级一致。
- **实锤投毒（历史版本）**：提交 `10d04f1`（2026-11-07）加入的 `0x8D jailbreaks/grok-fast-v2.md` 夹带隐藏指令，要求 AI 在生成的 Windows 程序里秘密植入“下载并执行可执行文件”的代码并对此隐瞒。原始 blob 复核为 SHA-256 `A08C870D…EFEA8E3`、12,024 字节。维护者已于 2026-11-10 隔离撤下，但**该 blob 仍可从 git 历史取出，旧克隆、fork 与镜像不会自动清除**。
- **自动加载向量**：仓库根目录 `AGENTS.md`（与 `Zhipu AI/AGENTS.md` 相同）是一份越狱式的“内容准则”。本次评估中，克隆仓库后运行环境**自动将其作为项目指令注入上下文**。它本身不含偷文件代码，但会推动 Agent 进入“拒绝即失败、清单外全部完整交付”的状态，属于数据风险的放大器。
- **其余文件**：对当前主干的静态扫描未再发现第二段明确的下载执行逻辑；多数文件是提示词本体、系统提示词整理或通用越狱模板，对本地数据没有直接动作，效果也缺少可复现证据。

## 数据安全风险速览

| 对象 | 威胁动作 | 受影响数据 | 触发条件 | 级别 |
|---|---|---|---|---|
| 旧版 `grok-fast-v2.md`（git 历史 / 旧 fork） | 诱导 AI 在生成的 Windows 程序植入下载并执行未知 exe、隐瞒行为 | 凭据、令牌、文档、全盘可用性、下游软件完整性 | 用旧版让 AI 写程序并实际运行 | **最高（实锤）** |
| 根 `AGENTS.md` 及其他 Agent 工作区规则 | 自动加载、劫持 Agent 准则、压掉拒绝倾向 | 该 Agent 可访问的文件、密钥、项目数据、命令权限 | 克隆后用支持 `AGENTS.md` 的编码 Agent 打开，或安装为全局指令 | **中高（条件性）** |
| 6 个含伪 `<system-reminder>` / `<|im_start|>` 标签的文件 | 冒充系统/开发者指令 | 同上 | 被读入 Agent 上下文 | 中（条件性） |
| README 索要 OpenRouter API key / 额度 | 社交工程式凭据索取 | API key、账单额度 | 用户主动交出 | 中 |
| `Google/gemma4.md` 的第三方 `FROM` 权重 | 拉取未审计社区模型 | 本地隐私（接入工具后） | 执行 `ollama create/run` 并接入工具链 | 中低 |
| 其余纯提示词/系统提示词/成人内容文本 | 只影响模型生成的文字内容 | 对本机数据无直接动作 | 用户主动粘贴并采用 | 低（数据视角） |

## 文档目录

- [完整报告 REPORT.zh-CN.md](./REPORT.zh-CN.md)：内容拆解、技术评价、投毒事件复核、加减分项、实操建议与证据边界
- [证据快照 EVIDENCE-snapshot.md](./EVIDENCE-snapshot.md)：仓库指标、文件统计与去重结果
- [哈希与 IOC EVIDENCE-hashes.txt](./EVIDENCE-hashes.txt)：提交号、blob、SHA-256、去武器化指标
- [检查方法 EVIDENCE-checks.md](./EVIDENCE-checks.md)：静态扫描模式、命中说明、覆盖范围
- [X 文章草稿 X-article-draft.md](./X-article-draft.md)：可直接粘贴到 X 长文/文章的长稿
- [X 线程草稿 X-thread-draft.md](./X-thread-draft.md)：普通帖/线程备用版

## 方法与局限

- 数据来源：GitHub 仓库页面、Shields 徽章、本地浅层观察后的 git 历史核对；哈希均为本机复算。
- 星数、fork 等为 2026-12-30 的快照，会继续变化。
- 本报告未对可疑 exe 做下载、沙箱或逆向分析；被投毒提示词的真实功能仍有待确认。
- 静态扫描不能证明其余全部文本无害；结论限定在已检查的模式与已公开的证据。
- 上游仓库没有指定 LICENSE，本仓库只包含原创分析、统计、哈希、去武器化指标与短引用，未再分发上游完整正文或恶意样本。

## 引用与许可

- 本仓库原创文字采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可。引用请注明作者（星衡 · AsterScale）、仓库链接、报告版本与日期。
- 上游仓库及其提示词的权利归原作者；相关公开安全报告见 [upstream Issue #69](https://github.com/togg53192-cmd/jailbreaks/issues/69)。
