# How to use a vision model when Claude Code and GLM miss a screenshot

If Claude Code cannot read a screenshot with GLM, attach a [random test card](https://1flowbase.taichuy.com/docs/glm-vision/#vision-check) to a fresh chat. Ask “What are the six characters, and which quadrant contains them?” Compare both answers with the PNG. Keep the answer out of the filename.

| Setup | What to check first |
| --- | --- |
| Zhipu GLM Coding Plan | [Zhipu’s guide](https://docs.bigmodel.cn/cn/coding-plan/mcp/vision-mcp-server) lists a built-in `image_analysis` tool for Claude Code. Check your integration and tool history. If the tool reads the card correctly, skip the extra vision call. |
| No image sent | Reattach the PNG. Check whether the client sends images for the configured model. A gateway cannot read an image it never received. |
| Third-party text endpoint | Check that the client can send images to your workflow. Use the 1flowbase setup below to read the image and pass the labels and positions to GLM for coding. |

A built-in tool can read an image even when the underlying text endpoint cannot accept image input directly. Check the trace to identify the model that handled the image.

## Choose your starting point

- **Test an existing workflow.** Use the [image test card on this page](https://1flowbase.taichuy.com/docs/glm-vision/#vision-check) for two controlled requests. You can leave private screenshots on your device.
- **Build the route.** You need a 1flowbase workspace with workflow editing access, a text model and a model that accepts images. [Verify a text request](https://1flowbase.taichuy.com/templates/ai-gateway-form-router/) before adding the vision branch.
- **Check data handling.** The vision provider receives the image. The text provider may receive the extracted content. Use a synthetic image first and check the data policies and pricing of both providers.

This guide is based on the original Linux.do demo: [1flowbase 重磅升级 - 将文本模型升级多模态 - GLM 5.2, DeepSeek V4 均跑通验证](https://linux.do/t/topic/2398693).

## Why this pattern matters

GLM-5.2 is attractive because it is a strong long-horizon coding model with a large context window. Z.ai positions it for coding agents and long engineering tasks: [GLM-5.2: Built for Long-Horizon Tasks](https://z.ai/blog/glm-5.2).

But image-heavy frontend work needs more than text reasoning. If you are building UI from screenshots, inspecting a design, reading charts, or debugging a visual layout, a high-level image caption is usually not enough. You need a workflow that can route the visual part to a vision model and keep GLM-5.2 focused on planning, coding, and final synthesis.

Z.ai also provides GLM-5V-Turbo, a multimodal coding model that can process image, video, text, and file input: [GLM-5V-Turbo documentation](https://docs.z.ai/guides/vlm/glm-5v-turbo). With 1flowbase, GLM-5V-Turbo can become a mounted vision tool inside a broader GLM-5.2 workflow.

## What 1flowbase adds

This is not only model routing. A normal router chooses one upstream model for a request. 1flowbase can compose a new virtual model from a workflow:

- use GLM-5.2 as the main model
- intercept image input before it reaches a text-only model path
- call GLM-5V-Turbo, Gemini, GPT vision, or another multimodal model as a mounted tool
- return structured visual context to the main model
- publish the workflow as a Claude-compatible or OpenAI-compatible endpoint
- inspect model calls, tool callbacks, node outputs, token usage, latency, failures, and trace logs

To the client, it is still one model. To you, it is an observable multi-model workflow.

## Workflow design

Start with this minimal workflow:

```text
User message with image
  -> Main LLM: GLM-5.2
  -> Tool registration: vision_analyzer
  -> Branch LLM: GLM-5V-Turbo or another vision model
  -> Tool result: detailed visual analysis
  -> Main LLM: final answer, patch, or plan
```

![GLM-5.2 main model with mounted multimodal tool](https://cdn3.ldstatic.com/original/4X/0/a/c/0ac875ed5bc7dea21bd0679fdc28c70758646f18.jpeg)

You can use the same pattern with DeepSeek V4 or another strong text model. The important idea is:

```text
Keep the strong text model as the main reasoning model.
Mount the multimodal model as a tool.
Use 1flowbase to intercept and pass image references safely.
```

## Step 1: Enable tool registration on the LLM node

In the main LLM node, enable the mounted-tool capability. Register a tool that the main model can call when the user provides an image or asks for visual understanding.

Recommended tool names:

```text
vision_analyzer
image_understanding
ui_screenshot_reader
design_to_code_helper
```

Use only letters, numbers, and underscores in the tool identifier.

![Register a mounted LLM tool](https://cdn3.ldstatic.com/original/4X/0/3/2/03209c96c60d68deebf1fb685db9cdd25c5cc611.png)

Write a tool description that tells the main model exactly when to call it:

```text
Use this tool when the user provides an image, screenshot, UI mockup, chart, PDF page, or any task that requires visual understanding before answering.
```

## Step 2: Add a pre-intercept rule for image input

If raw image content is sent directly to a text-only upstream model path, the upstream provider may reject the request. Add an image intercept rule so 1flowbase can route the media reference into the mounted tool instead.

Use this pre-intercept JSON:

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

This says: when image media is available, expose it to the tool argument path `media`.

## Step 3: Configure the tool argument schema

The main model needs a schema so it knows how to call the vision tool.

Use this JSON Schema:

```json
{
  "type": "object",
  "required": [
    "task"
  ],
  "properties": {
    "task": {
      "type": "string",
      "description": "Instruction for the multimodal model. Describe what visual details it should inspect and return."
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
            "description": "Media type."
          },
          "path": {
            "type": "string",
            "description": "Workspace image path, for example uploads/image_aionui_1781014667000.png."
          },
          "source": {
            "enum": [
              "workspace_path"
            ],
            "type": "string",
            "description": "Media source."
          }
        }
      },
      "description": "Media references that should be processed by the multimodal model."
    }
  }
}
```

After saving the schema, the main model can call the tool with a task and image references.

![Configure JSON Schema for the vision tool](https://cdn3.ldstatic.com/original/4X/3/e/5/3e5d856833a79e5d648e2ecb60d3df1702a6486d.png)

## Step 4: Connect the multimodal model

Connect a branch LLM that can handle visual input. Good candidates:

- `glm-5v-turbo` for GLM-native multimodal coding
- Gemini vision-capable models for screenshot and document understanding
- GPT vision-capable models for broad image reasoning
- OCR or document models when the input is scanned text, tables, or PDFs

The branch model should return a structured result, not a vague caption.

Ask for details such as:

```text
- UI layout and hierarchy
- visible text
- colors, spacing, and component states
- chart axes and data points
- errors, warnings, and visual anomalies
- implementation hints for frontend code
```

This makes the final GLM-5.2 answer much more useful for real UI and coding tasks.

## Step 5: Publish the workflow as a virtual model endpoint

When the workflow works in preview, publish it as a virtual model endpoint.

1flowbase can expose workflows through common model APIs:

```text
OpenAI Responses API
OpenAI Chat Completions API
Claude-compatible Messages API
```

The external client calls one model name, such as:

```text
glm-5.2-vision
glm-5.2-with-eyes
glm-vision-coder
claude-code-glm-vision
```

Behind that model name, 1flowbase runs the full workflow.

## Step 6: Use it from Claude Code or another agent client

Configure Claude Code, Cline, OpenCode, Continue, or another local agent client to call your published 1flowbase endpoint.

Conceptually:

```text
Base URL: your 1flowbase endpoint base URL
API key: your 1flowbase app key
Model: the published virtual model name, such as glm-5.2-vision
Protocol: Claude-compatible Messages API or OpenAI-compatible API
```

Then send a prompt with a screenshot:

```text
Look at this UI screenshot. Recreate the layout in React and Tailwind. Pay attention to spacing, colors, typography, and component states.
```

GLM-5.2 can keep the coding and planning role, while the mounted vision model reads the screenshot and returns the visual facts it needs.

## Inspect the trace

Open the 1flowbase run log after a request. You should see:

- the main GLM-5.2 call
- the registered vision tool call
- the intercepted image media
- the branch multimodal model execution
- the tool result returned to the main model
- token usage, latency, status, and errors per node

![1flowbase trace log for Claude Code image workflow](https://cdn3.ldstatic.com/original/4X/d/4/6/d4694724223c2978f017a1e54599e93817e87617.jpeg)

This is the main reason to use 1flowbase instead of a hidden proxy. You can see why the answer succeeded or failed.

## Troubleshooting

**The main model says it cannot see the image.**
Check whether the image was passed as `media`. If the tool call does not include the media array, the pre-intercept rule did not expose the image to the tool.

**The upstream text model rejects the request.**
Do not send raw image input directly to the GLM-5.2 text model path. Use the pre-intercept rule and route image input to the mounted multimodal tool.

**The vision result is too vague.**
Strengthen the `task` instruction. Ask for layout, text, positions, colors, component hierarchy, and implementation details instead of a generic description.

**The tool call fails before execution.**
Check that the required `media` input exists. In the Linux.do demo, missing media was intentionally intercepted so the model is forced to ask the user to provide the image.

**The workflow is too expensive.**
Only call the vision tool when image media exists or when the user explicitly asks for visual analysis. Keep normal text-only coding requests on the GLM-5.2 main path.

## Verify that the vision tool ran

1. **Text control.** In a fresh chat, ask the published workflow to add 12 and 7. Record the time. Expect 19 and no vision call in that trace.
2. **Image test.** [Generate a test card](https://1flowbase.taichuy.com/docs/glm-vision/#vision-check), download the PNG and attach it to a new chat with the same workflow. Ask for the six characters and their position in the grid. Keep the answer out of the message and filename.
3. **Compare the evidence.** Check the second trace for `media`, the vision tool result and the final reply. Both answers should match the image and position. The final answer alone cannot tell you which model ran.

| Observation | Check first |
| --- | --- |
| No image in the request | Verify the attachment and the client's image support |
| Image in request but no `media` in the tool input | Compare `media_kind` and `argument_path` with the tool definition |
| Correct vision result but missing characters in the reply | Check that the synthesis step receives the tool output |
| Vision also ran on the text control | Restrict the trigger to messages with an image and repeat both tests |

## Core idea

```text
GLM-5.2 is the planner and coder.
GLM-5V-Turbo or another vision model is the eyes.
1flowbase turns both into one observable virtual model endpoint.
```

If you are using GLM-5.2 in Claude Code and need image understanding, do not wait for every client to support every multimodal edge case. Build a 1flowbase workflow, mount the vision model as a tool, publish it as one compatible endpoint, and inspect the trace behind every request.

## Next steps

If this guide was your entry point, the next question is usually cost, routing, or multi-model composition:

- [Inspect token usage from a local session](https://1flowbase.taichuy.com/docs/token-bom/). The viewer reads recorded usage. Use the workflow trace for tool results and node latency.
- [Smart LLM Routing for AI Agents](https://1flowbase.taichuy.com/docs/smart-routing/): route image inspection, cheap subtasks, strong reasoning, and fallback behind one client endpoint.
- [Fusion-Style Workflows](https://1flowbase.taichuy.com/docs/fusion-workflow/): turn multiple model perspectives into one observable virtual model.

## Related links

- [1flowbase repository](https://github.com/taichuy/1flowbase)
- [Original Linux.do demo](https://linux.do/t/topic/2398693)
- [Z.ai GLM-5.2 blog](https://z.ai/blog/glm-5.2)
- [Z.ai model switching guide](https://docs.z.ai/devpack/latest-model)
- [GLM-5V-Turbo documentation](https://docs.z.ai/guides/vlm/glm-5v-turbo)
