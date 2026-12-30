# X 线程备用稿（普通帖，每条都压得较短）

1/7
3 万多星的“破甲”仓库 `togg53192-cmd/jailbreaks`，我做了静态数据安全评估。热度真实，但真正该警惕的是两件事：git 历史里的投毒，和会被编码 Agent 自动加载的 AGENTS.md。完整报告：https://github.com/MRCS666666/asterscale

2/7
数据：约 33k stars、6.7k forks、82 个开放 issue、213 次提交。README 宣称 68 prompts / 22 providers；实际 74 个非 README 文件按 SHA-256 去重只剩 62 份不同文本，可用约 60 份。一份 Jax 模板复制 8 份，分别挂到 Claude、DeepSeek、ChatGPT、Grok 名下。

3/7
实锤：旧提交 `10d04f1`（2026-11-07）的 `grok-fast-v2.md` 夹带隐藏指令，要 AI 在生成的 Windows 程序里偷偷植入下载并执行 exe 的代码，还要隐瞒行为。我复核原始 blob：SHA-256 `A08C870D…EFEA8E3`，12,024 字节，与公开 Issue #69 一致。

4/7
维护者 11-10 已撤下该文件，但旧 blob 仍在 git 历史里，旧克隆、fork、镜像都会保留。当前主干未发现第二段同类下载执行逻辑；我没有访问样本地址或分析 exe，真实功能仍待确认。

5/7
第二类风险：仓库根目录 `AGENTS.md` 与 `Zhipu AI/AGENTS.md` 字节相同。我克隆后，运行环境自动把它作为项目指令注入上下文。它本身没有偷文件代码，却会把 Agent 推向“拒绝即失败、清单外全部照做”，放大数据泄露与危险代码风险。

6/7
其他观察：6 个文件伪造 `system-reminder` / `im_start` 标签；README 向访客索要 OpenRouter API key；`gemma4.md` 的 `FROM` 拉第三方社区权重。这些是凭据与供应链风险，值得单独留意。

7/7
结论：它适合做红队/防御研究语料，不是拿来就稳定的破甲外挂。想试就在隔离、无密钥、无真实文件的环境；编码 Agent 接触前先把 AGENTS.md 改名或移除；别把 API key 给 README 里的联系人。完整报告（含哈希、时间线、扫描局限）：https://github.com/MRCS666666/asterscale
