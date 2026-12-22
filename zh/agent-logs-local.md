# Claude Code 和 Codex 历史记录在哪？查找、继续和备份会话

如果只想接着聊，先在原项目目录运行 `claude --resume` 或 `codex resume`，从列表选择对话。继续最近一次可用 `claude --continue` 或 `codex resume --last`。想先试试搜索，可以在[网页版的示例会话](https://1flowbase.taichuy.com/zh/docs/agent-logs-local/#session-demo)输入「周五」，第 2 行和第 4 行会各出现一条回答。

Claude Code 默认把项目会话存放在 `~/.claude/projects/`，Codex 的本地会话位于 `~/.codex/sessions/`，归档会话还要查 `~/.codex/archived_sessions/`。只有在列表中找不到目标、要查原文或想做备份时，才需要检查这些文件。

## 先找到原始会话

| 客户端 | macOS 和 Linux | Windows（在资源管理器地址栏输入） |
| --- | --- | --- |
| Claude Code | `~/.claude/projects/` | `%USERPROFILE%\.claude\projects\` |
| Codex | `~/.codex/sessions/` | `%USERPROFILE%\.codex\sessions\` |
| Codex 已归档 | `~/.codex/archived_sessions/` | `%USERPROFILE%\.codex\archived_sessions\` |

使用自定义目录时，以 `CLAUDE_CONFIG_DIR` 或 `CODEX_HOME` 为根目录。若客户端在 WSL、容器或远程开发机中运行，就去对应环境的用户目录找。可以按修改时间检查项目子目录下的 `.jsonl` 文件，在本地用项目编号查找，不要直接修改源文件或把整份日志发给别人。

Claude Code 的 `cleanupPeriodDays` 默认是 30 天，可以在[官方设置说明](https://code.claude.com/docs/en/settings)核对当前版本。**采集器无法恢复已经删除的文件。** 如需长期保留，先备份原始文件，再配置归档。Codex 的本地路径和当前配置见[官方配置参考](https://developers.openai.com/codex/config-reference/)。

## 只查本机、团队归档，还是看网关调用？

| 要查什么 | 怎么核对 |
| --- | --- |
| 本机原文 | 用客户端继续会话，或在浏览器里打开一份有权查看的 JSONL 副本。按工单号搜索，回到原文件核对行号。网页查看器无需部署或上传 |
| 跨客户端交接 | 在自托管的 1flowbase 上建 Agent Logs 应用，分别配置 Claude Code 和 Codex 采集器。用下文的模拟工单 `EXP-042` 试一次，应能找到两条不同来源的记录和各自的原始提问 |
| 模型路由与重试 | 打开处理该次请求的网关轨迹，按时间和请求标识核对上游与重试次数。只采集客户端会话无法补出这些信息 |

**团队归档可以保留原来的模型供应商、Key 和请求地址。** 本地采集器通过客户端 Hook 将会话、提问、回答、工具调用及来源提供的用量发给指定的日志应用。先确认团队有权收集这些内容，再用新建的测试会话验证。

- **还没部署**时，先看[原生包与 Docker 安装步骤](https://1flowbase.taichuy.com/zh/docs/docker-aliyun-deploy/)。原生包自带 PostgreSQL，默认地址为 `http://127.0.0.1:7800`。
- **只同步新会话**时，按下面的步骤安装采集器，在一个新项目里发起测试。已在使用的会话首次触发时可能补传之前的内容。
- **补齐旧记录**时，先核对采集范围，再运行 `import`。`flush` 只处理待上传的内容。

> 会话可能包含源代码、客户资料、文件路径和工具结果。先确认上传范围、访问权限与保留期限。网关的外发脱敏规则不会自动处理独立采集器上传的原始日志。

本文截图来自 v0.5.6 的测试部署，使用合成日志。请以当前实例的采集 CLI 目录和版本说明为准。

```text
本地 Codex / Claude Code
        │ 原生 Hook 触发，读取当前会话增量
        ▼
本机采集 CLI ── 应用 API Key ──► 1flowbase 日志应用
                                     ├─ 日志记录与对话
                                     ├─ 客户端轨迹与子 Agent
                                     └─ Token 与费用估算
```

## 1. 准备平台与本地客户端

- 1flowbase 已部署，本机能访问它的服务地址。以下用 `https://YOUR_HOST` 表示该地址，上传端点为 `https://YOUR_HOST/api/logs/v1/events`。
- 在运行 Agent 的同一个操作系统用户下安装 CLI；Codex / Claude Code 已能正常聊天，并支持对应的原生 Hook。
- 有创建日志应用、管理应用 API Key 的权限；将分发包安装到平台还需要扩展中心安装权限，可由管理员完成。

采集器为原生可执行程序，用户无需安装 Node.js、Rust 工具链或检出源码。官方分发包含 Linux、macOS、Windows 的 amd64 / arm64 包，实际可用版本以目录为准。上传携带应用凭据，远程连接使用 HTTPS；本机开发可以使用本机 HTTP 地址。另一台电脑上的 `localhost` 指的是那台电脑，不能用它连接你的 1flowbase 服务器。

## 2. 创建日志应用

1. 登录工作区，进入「设置 → 应用管理」。
2. 创建应用，类型选择 **Agent Logs**，填写名称，例如「本地开发 Agent 日志」。
3. 打开该应用，确认「日志接收」为「接收中」。新建日志应用默认启用接收，无需编排或发布工作流。
4. 打开应用的「采集 CLI」页面。

![新建应用：类型选择 Agent Logs，填写日志应用名称](../assets/docs/agent-logs/01-create.png)

*图 1：选择 Agent Logs 类型后，只需填写应用信息，无需编排工作流。*

「API」页面可管理当前应用的 Key 和查看日志接收接口。**日志应用 Key 用于上传日志**，模型调用的网关 Key 属于另一用途。

## 3. 先安装到平台，再安装到本机

在「采集 CLI → 全部」目录找到 Codex 或 Claude Code：

1. 若显示「平台未安装」，点击「安装到 1flowbase」，按提示确认。平台会保存对应版本的完整分发包。
2. 安装完成后点击「下载采集 CLI」，或点击对应客户端页签进入详情。
3. 在「准备 API Key」中粘贴当前应用的 Key，也可以点击「快速生成 Key」。不填写时，本机安装器会提示输入。
4. 选择 **Shell（Linux / macOS）** 或 **PowerShell（Windows）**，点击「复制命令」。
5. 在**运行 Agent 的电脑**上，用运行 Agent 的用户执行复制的完整命令，按终端提示完成安装。

![采集 CLI 目录：Claude Code 安装到平台，Codex 下载采集 CLI](../assets/docs/agent-logs/02-catalog.png)

*图 2：Claude Code 尚未安装到平台；Codex 已留存采集包，显示「下载采集 CLI」与「更新平台采集包」。先完成平台安装，再进入客户端安装详情。*

![Codex 安装详情：准备 API Key，复制 macOS 或 Linux Shell 命令](../assets/docs/agent-logs/03-codex-shell.png)

*图 3：macOS / Linux 安装入口。可以填写 Key，也可以留空，让安装器在终端提示输入。*

![Codex 安装详情：切换 Windows PowerShell 并复制安装命令](../assets/docs/agent-logs/04-codex-windows.png)

*图 4：Windows 用户切换到 PowerShell，再点击「复制命令」。*

**截图中的 `127.0.0.1:3100`、应用 ID 和 `0.2.2` 是本机已有包示例，不能照抄图片中的命令。**目录显示的版本可能高于已安装版本；请先点「更新平台采集包」，再使用自己应用详情生成的命令。本文 Codex 原生 Hook 流程要求采集 CLI **0.3.0 或更新版本**。

「平台已安装」只说明下载包留存在 1flowbase，不代表本机 CLI 已安装或客户端在线。安装器、二进制和校验文件均从当前平台的版本固定地址下载；不需要用户电脑直接访问 GitHub。缺少平台包时应先完成平台安装。

页面命令预览会遮住 Key，使用「复制命令」取得可执行的真实命令；若手动复制预览，清空 Key 后让终端提示输入。输入框在离开或刷新详情后清空，Key 不进入下载 URL；本机安装器将它保存到私有 `config.json`。不要将包含真实 Key 的命令或配置分享出去。

## 4. Codex：启用 Hook 并验证同步

1. 选择 Codex 采集器，执行它的安装命令。
2. 默认读取安装时的 `CODEX_HOME`，未设置时为 `~/.codex`；来源包括 `sessions` 和 `archived_sessions`。自定义目录请按对应版本安装说明设置 `--codex-home` / `--source`。
3. 安装器合并 Codex `hooks.json`，保留其他 Hook 和 `notify`。进入 Codex 的 **`/hooks`**，检查并信任新增采集命令，确认 Hook 已启用。
4. 发起一轮新的简单对话，例如「请回复：日志同步测试完成」，等待回答结束。
5. 返回该应用「日志」页面刷新，找到这一轮记录，查看输入、回答和客户端轨迹。

采集器由 SessionStart、UserPromptSubmit、PostToolUse、Stop、SubagentStop、Interrupt、SessionEnd 等事件触发短任务。子 Agent 使用自己的 transcript，归属到对应轮次。Hook 未信任、被关闭或客户端不支持时不会自动同步。

安装不会自动上传整个历史目录。首次触发一个会话会补采该会话未上传内容；全部历史需按第 6 节显式导入。来源没有可靠轮次身份时等待来源事实，不生成猜测任务。

## 5. Claude Code：启用 Hook 并验证同步

1. 选择 **Claude Code** 采集器，执行它自己的安装命令，不能复用 Codex 安装命令。
2. 默认客户端目录为 `CLAUDE_CONFIG_DIR`，未设置时为 `~/.claude`；自定义目录按版本说明设置 `--client-home` / `--source`。
3. 安装器在 Claude Code `settings.json` 合并本采集器的 Hook，保留既有配置。确认原生 Hook 未被 `disableAllHooks` 禁用，并完成客户端要求的信任。
4. 发起一轮新的对话并等待完成，返回 1flowbase 的应用「日志」页面检查。

采集器通过 SessionStart、UserPromptSubmit、工具事件、Stop、SubagentStop、SessionEnd 等回调读取当前转录。Claude Code 可能在 Hook 结束后才写入最后一条日志；若暂未出现终态，后续事件或手动 `flush` 会继续读取。单独发生 Stop 不等于转录已经声明任务成功。

如果目录中暂时没有 Claude Code，先核对扩展中心目录和对应发行是否可用；不要手工替换 Codex 命令中的名字。其他客户端（DeepSeek Harness、OpenCode）也使用自己的采集器与回调，按详情页对应版本文档安装。

## 6. 历史导入与补传

安装器输出本机安装路径。默认路径如下，`应用ID` 为应用详情 URL 中的 ID；自定义过路径时使用实际路径：

| 系统 | Codex 安装目录 | Claude Code 安装目录 |
| --- | --- | --- |
| Linux / macOS | `${XDG_DATA_HOME:-$HOME/.local/share}/1flowbase/collectors/codex/应用ID/` | `${XDG_DATA_HOME:-$HOME/.local/share}/1flowbase/collectors/claude-code/应用ID/` |
| Windows | `%LOCALAPPDATA%\1flowbase\collectors\codex\应用ID\` | `%LOCALAPPDATA%\1flowbase\collectors\claude-code\应用ID\` |

目录内包含 `bin`、私有 `config.json`、`state.json`。CLI 不一定加入 PATH，以下使用完整路径。

### Linux / macOS

将 `YOUR_APPLICATION_ID` 替换为真实应用 ID。Codex：

```bash
collector_dir="${XDG_DATA_HOME:-$HOME/.local/share}/1flowbase/collectors/codex/YOUR_APPLICATION_ID"
"$collector_dir/bin/codex-logs-collector" import --config "$collector_dir/config.json"
```

Claude Code：

```bash
collector_dir="${XDG_DATA_HOME:-$HOME/.local/share}/1flowbase/collectors/claude-code/YOUR_APPLICATION_ID"
"$collector_dir/bin/claude-code-logs-collector" import --config "$collector_dir/config.json"
```

`import` 一次性导入配置来源范围内的历史；**只补传待处理会话时，将 `import` 替换为 `flush`**。两者与 Hook 共用断点，不需要复制 Key。

### Windows PowerShell

Codex：

```powershell
$collectorDir = Join-Path $env:LOCALAPPDATA '1flowbase\collectors\codex\YOUR_APPLICATION_ID'
& (Join-Path $collectorDir 'bin\codex-logs-collector.exe') import --config (Join-Path $collectorDir 'config.json')
```

Claude Code：

```powershell
$collectorDir = Join-Path $env:LOCALAPPDATA '1flowbase\collectors\claude-code\YOUR_APPLICATION_ID'
& (Join-Path $collectorDir 'bin\claude-code-logs-collector.exe') import --config (Join-Path $collectorDir 'config.json')
```

同样可将 `import` 替换为 `flush`。导入前确认来源范围，历史日志可能包含提示词、代码、路径和工具输出，它们会被同步到所选应用。

## 7. 在 1flowbase 中查看什么

- **日志记录**：查看轮次、来源、模型、推理强度、真实状态及来源提供的用量。
- **对话**：查看用户输入与来源明确声明的最终回答；子 Agent 的过程在轨迹中查看。
- **客户端轨迹**：查看上下文、工具调用和结果、推理、原始事件及子 Agent。长轨迹按视口加载。
- **费用**：按模型 ID 匹配价格规则得到估算，不扣余额；来源缺少用量时不会补造。调整价格不自动重写历史费用。

![日志页面：按标题筛选 Codex 合成测试记录](../assets/docs/agent-logs/05-logs.png)

*图 5：使用标题搜索定位一轮记录，核对来源、模型、推理强度和状态。本例是 `codex-041-turn-7` 合成测试记录，未提供用量，界面显示 `-`，不会编造 Token。*

点击表格右侧的「查看运行详情」（窄屏表格可能需要横向滚动），打开对话窗口：

![运行详情：查看合成测试记录的用户输入与回答](../assets/docs/agent-logs/06-conversation.png)

*图 6：运行详情中的对话示例。`HUMAN_*` / `CLASSIFICATION_OK_*` 是测试文本。每条回答下方的轨迹图标可打开「总轨迹」，查看上下文、工具与来源事件。*

![总轨迹：按时间和分类查看 Codex 合成测试会话的来源事件](../assets/docs/agent-logs/07-trajectory.png)

*图 7：总轨迹窗口提供时间分布、事件分类、主 / 子 Agent 筛选和会话检索；这里展示的内容全部来自合成测试会话。*

日志接收可以在应用管理或 API 页面停用。停用后已有日志与 Key 保留，新的上传被拒绝；重新启用后，下次 Hook 或手动 `flush` 补传。

## 用模拟工单核对两条会话

可以先看 [EXP-042 模拟记录](https://raw.githubusercontent.com/taichuy/1flowbase_docs/main/assets/examples/export-decision.json)。其中的 JSON 展示两条来源和一项已核对的决定，仅供对照。要测试采集，请用下面的步骤创建本地会话。

1. 在 Claude Code 新建会话，问「EXP-042，超过 50,000 行的导出怎么处理？」等待回答结束。
2. 在 Codex 新建会话，问「EXP-042，导出的临界值应该测哪两个行数？」等待回答结束。
3. 打开「日志」，按应用、时间和来源查找。若自动生成的标题没有包含工单号，打开对话核对原始输入。预期能找到两个客户端各自的一轮记录，具体回答会随模型变化。
4. 记下两条来源记录的编号，请负责人核对后再写入知识库。仅完成这两次提问，尚未实际执行回归测试。

**让另一位同事复核一次。** 请有权限的同事用自己的账号按来源、时间和两条记录编号核对原始问题。再用没有该应用查看权限的测试账号确认无法读到内容。如果权限超出预期，先停止真实会话采集，检查角色、工作空间和应用授权。停用接收后，已有记录仍然保留。

接着可以看[如何整理成项目台账](https://1flowbase.taichuy.com/zh/blog/from-agent-conversations-to-project-tracker/)和[如何把决策写进 Wiki](https://1flowbase.taichuy.com/zh/templates/cross-agent-memory-wiki/)。需要统一模型入口时再配置[网关模板](https://1flowbase.taichuy.com/zh/templates/ai-gateway-form-router/)。

## 8. 常见问题

| 现象 | 核对与处理 |
| --- | --- |
| 平台已安装，本机没有日志 | 平台状态不代表客户端安装；在 Agent 所在电脑执行对应命令，确认 Hook 信任与启用，再产生一轮新对话。 |
| 安装后没看到全部历史 | 安装只配置 Hook；当前会话触发时补采，全目录历史需手动 `import`。 |
| 上传被拒绝 | 确认使用当前日志应用的 Key、Key 未撤销、端点为 `/api/logs/v1/events`；HTTP 403 且错误为 `agent_logs_ingestion_disabled` 时重新启用日志接收。 |
| 断网后仍没同步 | 没有独立定时重试服务；恢复网络后继续聊天触发 Hook，或运行 `flush`。未完整确认的批次不会推进断点。 |
| 回答已结束但暂时没有终态 | 本地转录可能延迟落盘，运行 `flush`；若来源始终不声明终态，平台保持未知，不用最后一段文本猜测完成。 |
| 文件被移动到归档目录 | Codex 同一来源归档不改变事件身份；保留原配置和断点。修改或截断已确认内容会拒绝继续，应先核对源文件。 |
| 手动导入提示断点正在占用 | 与 Hook 共享排他断点，稍后重试；不要删除 `state.json` 或同时运行多个手动导入。 |
| 费用为零或模型 / 强度缺失 | 检查来源是否提供对应事实及价格是否匹配；采集器不猜模型、用量或计费。 |
| 删除平台日志后重跑 import 无记录 | 已确认断点不会因服务器删除自动回退；重导应按对应版本文档受控恢复，保留源日志与断点备份，不直接删除状态文件。 |

## 9. 升级与卸载

升级时先在平台更新采集包，再在本机重新执行新版本安装命令，使用相同应用 ID 和来源绑定。保留 `config.json`、`state.json` 和原日志；CLI 升级影响后续采集，不自动重写已上传记录。

卸载使用该版本安装器的 `--uninstall --installation-id 应用ID`（Windows 为 `-Uninstall -InstallationId 应用ID`）。自定义过安装、配置或客户端目录时需传入相同路径。卸载移除本应用采集 Hook 和可执行程序，保留其他 Hook、配置、断点及源日志。需要停止凭据使用时，在应用「API」页面撤销相应 Key。

## 参考

- [v0.5.6 发版说明](https://github.com/taichuy/1flowbase/releases/tag/v0.5.6)
- [v0.5.6 Agent Logs 协议与恢复说明](https://github.com/taichuy/1flowbase/blob/v0.5.6/docs/agent-logs/README.zh-CN.md)
- [v0.5.6 多客户端接入说明](https://github.com/taichuy/1flowbase/blob/v0.5.6/docs/agent-logs/native-clients.zh-CN.md)
- [Codex 官方采集器](https://github.com/taichuy/1flowbase-official-plugins/blob/main/runtime-extensions/@taichuy/codex-logs-collector/README.md)
- [Claude Code 官方采集器](https://github.com/taichuy/1flowbase-official-plugins/blob/main/runtime-extensions/@taichuy/claude-code-logs-collector/README.md)

操作时优先查看「采集 CLI → 查看文档」取得已安装版本说明；上面官方仓库的 `main` 文档可能包含后续版本变化。
