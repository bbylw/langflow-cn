---
title: 快速上手
description: 跑通第一个模板 Flow，并通过 v2 Workflow API 从外部应用调用它。
sidebar:
  order: 3
---

这份指南带你跑通第一个模板 Flow，并通过 `POST /api/v2/workflows` 从外部应用调用它。

## 前置条件

- 已安装并启动 Langflow。
- 准备好 OpenAI API key。
- 创建你自己的 Langflow API key：点用户图标 → **Settings** → **Langflow API Keys** → **Add New**，命名后点 **Create API Key**，复制并妥善保管。
- 在命令行示例前，把凭据设为环境变量 `LANGFLOW_API_KEY`。请求里可以用 `x-api-key` header 传入。

## 运行 Simple Agent 模板

1. 点 **New Flow**，选择 **Simple Agent** 模板。

   这个模板包含一个 **Agent** 组件，它连着 **Chat Input**、**Chat Output** 和 **URL** 组件；**Calculator** 工具内置在 **Agent** 里，默认启用。运行时，输入经 Chat Input 交给 agent，agent 按需调用工具，再由 Chat Output 返回结果。MCP 服务器等很多组件都能作为 agent 的工具。

2. 在 **Agent** 组件里点 **Setup Provider** 选择模型服务商，填入凭据并启用要用的模型。
3. 在 **Language Model** 下拉框里选择一个已启用的语言模型。
4. 点 **Playground** 运行这条流程。
5. 先问一个简单的算术，比如「4 加 4 等于几」，触发 **Calculator** 工具；再问一个时事问题，触发 **URL** 工具的 `fetch_content` 动作。面板会展示 agent 的推理过程、选用的工具与工具输出。
6. 测试完成后点 **Close** 关闭 Playground。

:::caution
每个 provider 只存一个 key，所以这个 key 要能覆盖你选的所有文本与嵌入模型，且有可用额度。
:::

## 从外部应用调用你的 Flow

Langflow 既是编辑器也是可执行服务，可以用 Python、JavaScript 或 HTTP 调用一条 Flow。本地测试用开发服务器，生产环境请用稳定部署。默认本地地址是 `http://localhost:7860`。

Langflow 1.14 起，快速上手使用 **v2** API。若要复制 v1 的 `/api/v1/run` 片段，在 **API access** 面板里切到 **v1** 标签。

1. 编辑 Flow 时打开 **Share** → **API access**。
2. 复制 **Get the full result** 里的代码。片段已填好服务器地址、Flow UUID、请求头和请求参数；换成别的服务器或 Flow 时替换这些值。
3. 一个最小请求体如下：

   ```json title="请求体"
   {
     "flow_id": "FLOW_ID",
     "input_value": "hello world!"
   }
   ```

4. 把凭据作为 `x-api-key` 传入。成功时返回一个 JSON 对象，回复文本在 `output.text`；`output.text` 为 `null` 时，`output.reason` 会说明原因。各组件的结果在 `outputs` 里。
5. 下一次请求带上响应里的 `session_id`，即可继续同一段对话。

:::tip
用 tweaks 临时覆盖参数：在画布上选中组件，打开 **Parameters**，点要暴露字段旁的 **API**，请求片段里就会出现 `tweaks` 对象。tweaks 只对本次运行生效，不会改动已保存的 Flow。1.11 起 **Input Schema** 面板已移除，但标记为 API 的字段仍会出现在片段里。
:::

## 下一步

- 继续了解[构建 Flows](/docs/concepts/flows/) 与 [Playground](/docs/concepts/playground/)。
- 阅读 [Workflow API 快速上手](https://docs.langflow.org/workflow-api-quickstart)，了解 `sync`、`stream`、`background` 三种模式。
- 动手做一个完整应用：[教程：RAG 聊天机器人](/docs/get-started/tutorial-rag/)。
