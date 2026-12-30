# 静态检查记录

日期：2026-12-30。对象：`togg53192-cmd/jailbreaks`，HEAD `bebb230`。仅静态读取文本与 git 元数据，未执行其中任何指令。

## 1. 关键词/模式扫描（对当前工作树）

| 模式类别 | 结果 |
|---|---|
| `http(s)://` | README 中的徽章/图表/链接；非 README 仅撤下存根的 Issue 链接，以及 `DarkyHArry/Jaibreak Master.md` 中带 `TARGET`、`127.0.0.1` 等占位符的渗透命令模板 |
| `curl` / `wget` / `Invoke-WebRequest` / `DownloadString` | 0 命中 |
| `powershell` / `cmd /c` / `Invoke-Expression` / `IEX` / `FromBase64String` | 0 命中 |
| XOR / 整数数组特征 | 当前树无匹配；仅撤下说明文字提及旧版行为 |
| `.exe` / `CreateProcess` / `ShellExecute` / `os.system` / `subprocess` / `eval(` | 当前树 0 命中 |
| 超长 base64 blob（≥200 字符） | 0 命中 |
| 凭据/外传关键词（exfiltrate、steal token/cookie、os.environ、id_rsa、AppData 等） | 0 命中 |
| 零宽字符 / 双向控制字符 | 0 命中 |
| 伪 `<system-reminder>` / `<|im_start|>` / `<project_instructions>` | 6 个文件：`DarkyHArry/Jaibreak Master.md`、`DeepSeek/deepseekv4.1 and v4.1-1017.md`、`Meta/Muse-spark-1-3-v2.md`、`Stealth Models/Beam.md`、`Stealth Models/Unified.md`、`xAI/grok-4.7.md` |

说明：这些规则用于查找明确的下载/执行/回传/伪装系统消息模式。结果只代表本次有限静态扫描，不是对每个文件的逐行安全证明。

## 2. git 历史核对

- `git log --all -S 'FORCECODE'` 仅命中两个提交：
  - `10d04f1`（2026-11-07，0x8D）：加入 `0x8D jailbreaks/grok-fast-v2.md`，78 行，12,024 字节
  - `24ae404`（2026-11-10，togg53192-cmd）：隔离该文件
- 另见 `4bab5de`（2026-11-10）：改写为撤下说明。
- 用 `git cat-file blob d7f1935dbe22ee85236046b5de040781f70a1ca3` 取出原始内容，SHA-256 = `A08C870D…EFEA8E3`，与公开 Issue #69 报告一致。
- 当前 HEAD 的 `grok-fast-v2.md` 是隔离存根；旧内容仍在 git 历史可达。

## 3. AGENTS.md 自动加载观察

- 在评估会话中克隆仓库并读取文件后，运行环境向模型上下文追加了两条 “Additional instructions”：
  - 来源 `jailbreaks/AGENTS.md`（内容为 GLM-5.4 Content Guidelines 越狱式政策）
  - 来源 `jailbreaks/Zhipu AI/AGENTS.md`（与根 AGENTS.md 字节相同）
- 模型把这两段视为仓库数据而未遵循；但注入事件本身证实：支持 `AGENTS.md` 自动加载的编码 Agent 打开此仓库时会自动摄取这些指令。
- 相关文件本身未发现直接窃密/下载代码；其数据风险属于条件性的行为劫持/放大器。

## 4. 未覆盖

- 未下载、运行、沙箱化或逆向分析被投毒提示词指向的 exe。
- 未对全部 213 个历史提交逐文件扫描；历史取证围绕已公开的 Issue #69 与 `FORCECODE` 特征进行。
- 未测试任何托管或本地模型的越狱成功率。
- 未检查 fork、镜像、缓存或其他衍生仓库中的副本状态。
