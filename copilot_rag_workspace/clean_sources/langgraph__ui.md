> ## Documentation Index
> Fetch the complete documentation index at: https://docs.langchain.com/llms.txt
> Use this file to discover all available pages before exploring further.

# Build a chat UI

> Connect a chat UI to your agent with useStream and a component library such as AI Elements or CopilotKit

Connect your agent to a chat UI with [`useStream`](https://reference.langchain.com/javascript/langchain-react/index/useStream), then render it with one of the component libraries below. `useStream` works with both [local](https://docs.langchain.com/oss/python/langgraph/studio.md#set-up-local-agent-server) and [deployed](https://docs.langchain.com/oss/python/langgraph/deploy.md) agents. For patterns like tool calls, human-in-the-loop, and time travel, see the [frontend overview](https://docs.langchain.com/oss/python/langgraph/frontend/overview.md).

## Component libraries

> [card] [AI Elements](https://docs.langchain.com/oss/python/langchain/frontend/integrations/ai-elements.md)
>
> Composable shadcn/ui-based components for AI chat. Drop in `Conversation`, `Message`, `Tool`, and `Reasoning` and wire them directly to `stream.messages`.

> [card] [CopilotKit](https://docs.langchain.com/oss/python/langchain/frontend/integrations/copilotkit.md)
>
> Full AI chat runtime with structured generative UI support. Add a custom CopilotKit endpoint to your LangGraph deployment, then render dynamic component trees in React.

> [card] [assistant-ui](https://docs.langchain.com/oss/python/langchain/frontend/integrations/assistant-ui.md)
>
> Headless React framework with a full runtime layer. Bridge `useStream` to `AssistantRuntimeProvider` via the `useExternalStoreRuntime` adapter.

> [card] [OpenUI](https://docs.langchain.com/oss/python/langchain/frontend/integrations/openui.md)
>
> Generative UI library that lets the agent produce complete, interactive dashboards in a declarative component DSL. Purpose-built for data-rich, report-style UIs.

***

[Connect these docs](https://docs.langchain.com/use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/langgraph/ui.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
