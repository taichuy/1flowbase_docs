# Claude Code 用 GLM 看不到截图，怎么接入视觉模型？

Claude Code 里的 GLM 读不到截图时，先用一张[随机字符测试图](https://1flowbase.taichuy.com/zh/docs/glm-vision/#vision-check)定位问题。新开会话，附上 PNG，只问「六位字符是什么，在哪一格？」对照图片检查字符和位置，别把答案写进文件名。

| 接入方式 | 先检查什么 |
| --- | --- |
| 智谱 GLM Coding Plan | [智谱的视觉工具说明](https://docs.bigmodel.cn/cn/coding-plan/mcp/vision-mcp-server)列出 Claude Code 内置的 `image_analysis`。核对接入方式和调用记录。读图正确时可保留现有配置，省去第二次视觉调用 |
| 客户端只发出文字 | 重新附上 PNG，核对客户端是否按支持图片的模型配置发送。网关拿不到图片时，改路由也无法识别内容 |
| 第三方纯文本端点 | 确认客户端能把图片交给工作流。按下文配置视觉模型，让 1flowbase 将识别出的文字和位置交给 GLM 写代码 |

内置工具能读图，并不表示任意 GLM 文本端点都支持直接传图片。要确认图片经过了哪个模型，还需要查看这次请求的调用记录。

## 从哪里开始

- **已有工作流，想知道图片去了哪里。** 用[本页的看图测试卡](https://1flowbase.taichuy.com/zh/docs/glm-vision/#vision-check)做一次有图、一次无图的对照。无需上传自己的截图。
- **第一次搭建。** 准备可编辑工作流的 1flowbase 环境、一个文本模型和一个支持图片输入的模型。先[用纯文本验证模型入口](https://1flowbase.taichuy.com/zh/templates/ai-gateway-form-router/)，再添加图片处理分支。
- **涉及内部截图。** 视觉服务商会收到图片，文本服务商可能收到图片的识别结果。先用合成测试图，分别核实两个服务商的处理范围与费用。

这篇教程整理自原始 LINUX DO 实测帖：[1flowbase 重磅升级 - 将文本模型升级多模态 - GLM 5.2，DeepSeek V4 均跑通验证](https://linux.do/t/topic/2398693)。

## 为什么要这么做

GLM-5.2 的优势是长上下文、coding、agentic engineering。Z.ai 官方也把它定位在长任务和 coding agent 场景：[GLM-5.2: Built for Long-Horizon Tasks](https://z.ai/blog/glm-5.2)。

但前端、UI、设计稿、截图复刻、图表分析这类任务不只需要文本推理。用户经常要问：

```text
看这张截图，帮我复刻页面。
看这个 UI，告诉我布局哪里错了。
看这张图，生成 React / Tailwind 代码。
看这个 PDF 图表，抽出数据再分析。
```

如果只给主模型一个高层图片描述，它很难处理细节。更好的方式是让视觉模型先负责“看”，主力文本模型再负责“想、写、改、总结”。

Z.ai 已经有 GLM-5V-Turbo 这类多模态 Coding 模型，支持图片、视频、文本和文件输入：[GLM-5V-Turbo 文档](https://docs.z.ai/guides/vlm/glm-5v-turbo)。1flowbase 可以把它挂成 GLM-5.2 的工具。

## 1flowbase 扮演什么角色

普通模型路由器通常是在多个模型里选一个。1flowbase 做的是把多个模型和工具组合成一个新的虚拟模型：

- GLM-5.2 做主力模型，负责规划、推理和代码输出
- 图片输入先被拦截，不直接打到文本模型
- GLM-5V-Turbo、Gemini、GPT vision 或 OCR 模型作为工具被调用
- 多模态模型返回结构化视觉上下文
- GLM-5.2 基于视觉上下文继续完成最终回答
- 整个工作流可以发布为 Claude / OpenAI 兼容接口
- 每个节点的输入、输出、工具调用、Token、延迟、失败原因和日志都可见

对 Claude Code 来说，它只是调用了一个模型；对你来说，背后是一条可观测的多模型工作流。

## 工作流结构

最小可用结构如下：

```text
用户消息 + 图片
  -> 主 LLM：GLM-5.2
  -> 工具注册：vision_analyzer
  -> 分支 LLM：GLM-5V-Turbo 或其他视觉模型
  -> Tool Result：详细视觉分析
  -> 主 LLM：最终回答、代码补丁或执行计划
```

![GLM-5.2 主模型挂载多模态工具](https://cdn3.ldstatic.com/original/4X/0/a/c/0ac875ed5bc7dea21bd0679fdc28c70758646f18.jpeg)

同样的模式也可以用于 DeepSeek V4 或其他强文本模型。核心思想是：

```text
文本模型继续做主力推理。
多模态模型作为工具负责看图。
1flowbase 负责拦截、编排、发布和记录日志。
```

## 第一步：在 LLM 节点里开启工具注册

在主 LLM 节点里开启工具挂载能力，然后注册一个视觉工具，让主模型在遇到图片、截图、UI、PDF 页面或图表时主动调用。

推荐工具名：

```text
vision_analyzer
image_understanding
ui_screenshot_reader
design_to_code_helper
```

工具标识只建议使用大小写字母、数字和下划线。

![注册挂载工具](https://cdn3.ldstatic.com/original/4X/0/3/2/03209c96c60d68deebf1fb685db9cdd25c5cc611.png)

工具描述要写清楚什么时候调用，例如：

```text
当用户提供图片、截图、UI 设计稿、图表、PDF 页面，或任务需要视觉理解时，调用这个工具分析图像内容并返回结构化视觉信息。
```

## 第二步：配置图片拦截规则

如果把图片直接塞给文本模型，上游供应商可能会报错，因为该模型链路不支持图片。因此需要配置前置拦截，把图片引用交给工具参数。

图片拦截 JSON：

```json
[
  {
    "kind": "media_content_available",
    "media_kind": "image",
    "argument_path": [
      "media"
    ]
  }
]
```

含义是：当请求里存在图片媒体内容时，把它暴露到工具参数的 `media` 路径。

## 第三步：配置工具传参 Schema

主模型需要知道怎么调用这个视觉工具。可以直接使用下面的 JSON Schema：

```json
{
  "type": "object",
  "required": [
    "task"
  ],
  "properties": {
    "task": {
      "type": "string",
      "description": "给多模态模型的任务指示提示词"
    },
    "media": {
      "type": "array",
      "items": {
        "type": "object",
        "required": [
          "kind",
          "path",
          "source"
        ],
        "properties": {
          "kind": {
            "enum": [
              "image"
            ],
            "type": "string",
            "description": "媒体类型"
          },
          "path": {
            "type": "string",
            "description": "工作区内图片路径，例如 uploads/image_aionui_1781014667000.png"
          },
          "source": {
            "enum": [
              "workspace_path"
            ],
            "type": "string",
            "description": "媒体来源"
          }
        }
      },
      "description": "需要交给多模态模型处理的媒体引用"
    }
  }
}
```

保存后，主模型就可以把 `task` 和 `media` 交给多模态工具。

![配置视觉工具 JSON Schema](https://cdn3.ldstatic.com/original/4X/3/e/5/3e5d856833a79e5d648e2ecb60d3df1702a6486d.png)

## 第四步：接入多模态模型

分支 LLM 选择能看图的模型。常见选择：

- `glm-5v-turbo`：GLM 原生多模态 Coding 模型
- Gemini 视觉模型：适合截图、文档、图表理解
- GPT 视觉模型：适合通用图片理解
- OCR / 文档模型：适合扫描件、表格、PDF、手写体

建议让视觉工具返回结构化结果，而不是一句泛泛的图片描述。

可以要求它返回：

```text
- 页面布局和层级
- 可见文字
- 颜色、间距、字体、组件状态
- 图表轴线、数据点和异常值
- UI 错误、视觉异常、遮挡或错位
- 前端实现建议
```

这样 GLM-5.2 后续写代码时拿到的是可用上下文，而不是模糊 caption。

## 第五步：发布为虚拟模型接口

工作流预览跑通后，就可以发布成虚拟模型接口。

1flowbase 支持常见兼容协议：

```text
OpenAI Responses API
OpenAI Chat Completions API
Claude-compatible Messages API
```

外部客户端只需要调用一个模型名，例如：

```text
glm-5.2-vision
glm-5.2-with-eyes
glm-vision-coder
claude-code-glm-vision
```

而真正的执行过程由 1flowbase 在后台完成。

## 第六步：在 Claude Code 中使用

把 Claude Code、Cline、OpenCode、Continue 或其他本地 Agent 客户端配置到 1flowbase 发布出来的接口。

概念上需要这些信息：

```text
Base URL：1flowbase 发布接口地址
API Key：1flowbase 应用密钥
Model：发布后的虚拟模型名，例如 glm-5.2-vision
Protocol：Claude-compatible Messages API 或 OpenAI-compatible API
```

然后给 Claude Code 一张截图，例如：

```text
看这张 UI 截图，用 React 和 Tailwind 复刻这个页面。注意间距、颜色、字体、组件状态和响应式结构。
```

这时 GLM-5.2 仍然负责主推理和代码输出，多模态模型负责读图，1flowbase 负责中间编排。

## 查看日志和 Trace

执行后进入 1flowbase 日志，你应该能看到：

- GLM-5.2 主模型调用
- 视觉工具调用
- 被拦截的图片媒体
- 分支多模态模型执行
- 工具结果返回给主模型
- 每个节点的 Token、延迟、状态和错误

![Claude Code 图片工作流日志](https://cdn3.ldstatic.com/original/4X/d/4/6/d4694724223c2978f017a1e54599e93817e87617.jpeg)

这就是 1flowbase 和黑盒代理最大的区别：你不只拿到最终回答，还能看到回答背后的模型链路。

## 常见问题

**主模型说自己看不到图怎么办？**
先看工具调用里有没有 `media`。如果没有，说明图片没有通过拦截规则进入工具参数。

**上游文本模型直接报错怎么办？**
不要把 raw image input 直接发给 GLM-5.2 文本链路。应该通过 pre-intercept 拦截图片，然后让多模态工具处理。

**视觉结果太粗怎么办？**
加强 `task` 指令。不要只让模型“描述图片”，要明确要求布局、文字、颜色、位置、组件层级、错误点和实现建议。

**工具调用失败怎么办？**
检查是否真的传入了图片。在原始 LINUX DO 实测里，如果没有满足前置条件，工具会被直接拦截，并提示模型要求用户重新提供图片。

**成本变高怎么办？**
只在用户提供图片或明确要求视觉分析时调用视觉工具。普通文本代码任务仍然走 GLM-5.2 主路径。

## 如何证明走的是看图工具？

1. **不带图片。** 新开会话，通过同一个工作流问「把 12 和 7 相加」。确认有正确回答，记下请求时间，轨迹中应没有视觉调用。
2. **带图片。** [生成一张测试卡](https://1flowbase.taichuy.com/zh/docs/glm-vision/#vision-check)，下载 PNG，另开会话后把图片附在消息中。询问「图中六位字符是什么？它在四格中的哪一格？」不要把答案写进问题或文件名。
3. **核对三处结果。** 在第二次请求的执行轨迹中找 `media`、视觉工具返回值、最终回复。两处回答都应与图上的字符和位置一致。仅凭最终回复无法确定走了哪个模型。

| 观察到的结果 | 优先检查 |
| --- | --- |
| 请求里没有图片 | 客户端是否真的附上 PNG，当前接口是否接收图片 |
| 请求有图，工具参数中没有 `media` | `media_kind` 和 `argument_path` 是否与工具定义吻合 |
| 视觉工具给出正确答案，最终回复丢了字符 | 汇总步骤是否把工具输出交给主模型 |
| 纯文本请求也触发了视觉分支 | 将调用条件收窄到存在图片的消息，再比较两次轨迹 |

## 核心价值

```text
GLM-5.2 负责规划和写代码。
GLM-5V-Turbo 或其他视觉模型负责看图。
1flowbase 把它们组合成一个可观测、可发布的虚拟模型接口。
```

如果你正在用 GLM-5.2 跑 Claude Code，又希望它能处理截图、设计稿、图表或 PDF 页面，不需要等所有客户端原生支持每一种多模态链路。用 1flowbase 把视觉模型挂成工具，发布成一个兼容接口，再用日志看清每一次请求背后发生了什么。

## 下一步

如果这篇是你的入口，下一步通常会关心成本、路由或多模型组合：

- [查看本地会话的 Token 用量](https://1flowbase.taichuy.com/zh/docs/token-bom/)。该查看器只读取会话中已记录的用量，节点延迟和工具结果需在工作流轨迹中核对。
- [智能路由：一个模型接口，自动切换到合适的大模型](https://1flowbase.taichuy.com/zh/docs/smart-routing/)：把图片检查、便宜子任务、强模型推理和 fallback 放在同一个客户端接口背后。
- [Fusion 风格工作流：把多模型评审团发布成一个可观测的虚拟模型](https://1flowbase.taichuy.com/zh/docs/fusion-workflow/)：把多个模型视角组合成一个可观测的虚拟模型。

## 相关链接

- [1flowbase GitHub 仓库](https://github.com/taichuy/1flowbase)
- [原始 LINUX DO 实测帖](https://linux.do/t/topic/2398693)
- [Z.ai GLM-5.2 博客](https://z.ai/blog/glm-5.2)
- [Z.ai 模型切换文档](https://docs.z.ai/devpack/latest-model)
- [GLM-5V-Turbo 文档](https://docs.z.ai/guides/vlm/glm-5v-turbo)
