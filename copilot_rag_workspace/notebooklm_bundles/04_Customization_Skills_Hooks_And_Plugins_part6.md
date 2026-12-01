# COMPENDIO RAG NOTEBOOKLM: 04_Customization_Skills_Hooks_And_Plugins_part6
- **Generado (UTC)**: 2026-12-01T01:30:17.393391+00:00
- **Total Palabras**: 24,309 / 500,000 máx.
- **Instrucción de Citación para NotebookLM**: Al responder consultas técnicas, citar siempre el identificador `DOCUMENT_SOURCE` y la `CANONICAL_URL` declarados en el encabezado de cada sección.


---
# DOCUMENT_SOURCE: microsoft_vscode-docs::docs/agent-customization/language-models.md
- **CANONICAL_URL**: https://code.visualstudio.com/docs/agent-customization/language-models
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode-docs/main/docs/agent-customization/language-models.md
- **SHA256_FINGERPRINT**: `5655fd32496fd7c2db44cd2a6678d0f8d084928bae5aabd35beb067bd2a598f0`
- **LAST_VERIFIED_UTC**: 2026-11-27T07:32:19.459935+00:00
---

**MetaDescription**: Choose and configure language models for chat, inline editing, and utility tasks in VS Code.

# AI language models in VS Code

Visual Studio Code gives you access to multiple built-in language models, each optimized for different tasks. You can switch models for chat, inline suggestions, and utility tasks, and you can add more models by bringing your own API key.

For background on how language models work, their characteristics, and how to choose the right model, see [Language models concepts](/docs/agents/concepts/language-models.md).

## Choose how to access models

Start with the account, credentials, or model you already have:

* **GitHub Copilot access**: [Set up Copilot](/docs/setup/copilot.md), then [choose a model](#change-the-model-for-chat) from the providers available through your plan.
* **A provider account or harness-specific credentials**: Follow the [[product.prodname_anthropic_claude]](/docs/agents/run/agent-harnesses.md#claude) or [[product.prodname_openai_codex]](/docs/agents/run/agent-harnesses.md#codex) requirements for that harness. Supported accounts and authentication methods depend on the integration.
* **An API key or custom endpoint**: [Add a model provider](/docs/agent-customization/model-providers.md#bring-your-own-language-model-key) in the Language Models editor. This configures model access, not a different harness.
* **A locally running model**: Add a [model provider extension](/docs/agent-customization/model-providers.md#add-a-model-provider-extension), such as Ollama, or check the requirements for [Copilot-managed on-device models](/docs/agent-customization/model-providers.md#use-on-device-models).

The model provides reasoning, the harness coordinates tools and workflow, and the access provider determines authentication and billing. These choices are related, but aren't interchangeable. Compare [harness-specific access options](/docs/agents/run/agent-harnesses.md#requirements-and-setup) before reusing an account or key.

## Options for choosing a model

VS Code offers four ways to choose models for chat and agent tasks:

| Option | How it works | When to use it |
|--------|--------------|----------------|
| **[Copilot Fusion](#use-copilot-fusion)** | Chooses one model or orchestrates multiple models (for example, drafting, reviewing, and revising) for a task. | Substantial, well-scoped coding tasks where multi-step review is worth extra time and AI credits. |
| **[Auto](#use-auto-model-selection)** | Automatically selects a single model per request based on task complexity and availability. | Everyday work when you want good defaults without hand-picking models. |
| **[Model routers](#use-model-routers)** `feature(model-routers)` | Routes requests automatically using rules and preferred models that you define. | Recurring workflows where you already know which models you prefer for different task types. |
| **[Individual model](#change-the-model-for-chat)** | Uses a specific model you pick from the model picker, with optional [thinking effort and context size](#configure-thinking-effort-and-context-size). | Tasks that need a specific capability (fast edits, deep reasoning, vision, or a large context window) or direct control. |

For help deciding between these options and evaluating results on your own code, see [Compare and choose models for your coding tasks](/docs/agents/guides/choose-a-model.md). To run the same prompt across multiple models in parallel, use [Compare model results](/docs/agents/run/compare-models.md) in the Agents window.

## Change the model for chat

Different models have different strengths. Use a fast model for quick edits and simple questions, and a reasoning model for complex refactoring, architectural decisions, or multi-step tasks. Depending on the [harness](/docs/agents/concepts/agent-harnesses.md) you are using, the list of available models might differ.

Use the language model picker in the chat input field to change the model for chat conversations and code editing.

![Screenshot that shows the model picker in the Chat view.](images/language-models/model-dropdown-change-model.png)

You can extend the list of available models by [adding a model provider or local model](/docs/agent-customization/model-providers.md).

> [!NOTE]
> If you are a Copilot Business or Copilot Enterprise user, your administrator needs to enable certain models for your organization by opting in to `Editor Preview Features` in the [Copilot policy settings](https://docs.github.com/en/enterprise-cloud@latest/copilot/managing-copilot/managing-github-copilot-in-your-organization/managing-policies-for-copilot-in-your-organization#enabling-copilot-features-in-your-organization) on GitHub.com.

### Organization-managed model defaults

Your organization can set the starting model for new conversations in both the editor and the Agents window. The model picker marks the organization's choice as **Org default**, and the Settings editor shows an indicator for ``chat.defaultModel`` with a **Managed by organization** explanation.

The managed default takes precedence over your saved model preference for new conversations, but you can still select another available model for the current conversation. Existing conversations keep their model. Your saved preference is preserved and applies to new conversations again when the managed default is removed.

For administrator configuration, see [Set managed model defaults](/docs/enterprise/manage-ai-settings.md#set-managed-model-defaults).

## Configure thinking effort and context size

Some models support configurable thinking effort, context size, and other parameters.These control how much reasoning the model applies to each request, and how much context the model can consider at once. For background on thinking and reasoning, see [Thinking and reasoning](/docs/agents/concepts/language-models.md#thinking-and-reasoning).

By default, VS Code sets recommended effort levels and has adaptive reasoning enabled, where the model dynamically determines how much to think based on the complexity of each request. For most use cases, the default configuration works well.

> [!TIP]
> Higher thinking effort produces more thinking tokens, which increases [AI credit](/docs/agents/concepts/language-models.md#ai-credits-and-model-costs) consumption. Only increase thinking effort for genuinely complex tasks. Learn more about [optimizing AI credit usage](/docs/agents/guides/optimize-usage.md).

To configure model parameters:

1. Open the model picker in the chat input field and select a reasoning model.

1. Select the **>** arrow that appears next to the model name to open the model configuration submenu.

    > [!NOTE]
    > Non-reasoning models, such as GPT-4.1 and GPT-4o, do not show the thinking effort option in the model configuration submenu.

1. Select an effort level.

    ![Screenshot showing the model configuration submenu, with different effort levels and context size options.](images/language-models/thinking-effort-submenu.png)

The model configuration is remembered per session, so revisiting an earlier session keeps the same effort level and context size it was using. New conversations start from the effort level and context size you last set for that model.

> [!NOTE]
> The ``github.copilot.chat.anthropic.thinking.effort`` and ``github.copilot.chat.responsesApiReasoningEffort`` settings are deprecated. Configure thinking effort directly from the language model picker.

## Use auto model selection

With auto model selection, VS Code evaluates task complexity and real-time model availability to route each request to the optimal model. For background on how auto model selection works, see [Auto model selection](/docs/agents/concepts/language-models.md#auto-model-selection).

To use auto model selection, select **Auto** from the model picker in chat.

In [Copilot harness sessions](/docs/agents/run/agent-harnesses.md#copilot), **Copilot Fusion** replaces **Auto** when dynamic Auto tiers are enabled and the service offers a Fusion tier your account can run. If the picker shows **Copilot Fusion**, follow the [Fusion instructions](#use-copilot-fusion) instead.

Use **Optimize for**, when available, to choose a tier that matches your priorities. The offered tiers depend on the service and can include:

* **Efficiency** favors lower AI credit consumption.
* **Balance** balances capability and credit consumption.
* **Intelligence** favors more capable models for complex tasks.

Your organization can set a starting tier for new chats. The managed tier appears as **Default** in the **Optimize for** menu, but you can still choose a different tier. An explicit choice is preserved when the managed default changes or is removed.

You can see which model is used for generating a response by hovering over the chat response.

![Screenshot of a chat response, showing the selected model on hover.](images/language-models/chat-response-selected-model.png)

## Use Copilot Fusion

Copilot Fusion chooses models and a workflow to complete your task, so you don't need to select a model for each step. For background on how Fusion differs from Auto and when to use it, see [Copilot Fusion concepts](/docs/agents/concepts/language-models.md#copilot-fusion).

For details about orchestration, effort levels, availability, and AI credit usage, see [GitHub Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion) in the GitHub documentation.

To use Copilot Fusion:

1. Verify that ``chat.copilot.dynamicAutoTiers.enabled`` is enabled in the Settings editor. Changing it restarts the Copilot runtime after active requests finish.

1. Start a new chat with the [Copilot harness](/docs/agents/run/agent-harnesses.md#copilot).

1. In the model picker, select **Copilot Fusion**, then choose an available tier: **Standard**, **High**, or **Max**.

Enabling the setting doesn't grant access to Fusion tiers. If the service doesn't offer a Fusion tier that your account can run, the picker continues to show **Auto** instead.

## Use model routers

`feature(model-routers)`

Unlike Auto or Fusion, which choose models for you, a model router uses your own model choices and routing criteria. Define routes for recurring work, such as a faster model for small edits and a reasoning model for multi-file changes.

> [!NOTE]
> Model routers are available in VS Code Insiders for [Copilot harness sessions](/docs/agents/run/agent-harnesses.md#copilot) and are off by default.

### Create and select a router

1. Enable ``chat.copilot.modelRouter.enabled`` in the Settings editor.

1. Open a local folder in the [Agents window](/docs/agents/run/agents-window.md) and start a **Copilot** chat.

1. In the model picker, select **Routers** > **Create a Router**, or **New Router** if you already have one.

1. The action adds `/model-router` to your draft. Describe your routing preferences and send the request:

    ```prompt
    /model-router Use a reasoning model for debugging and multi-file changes, and a faster model for small edits. Choose models available to my account.
    ```

1. Review the router and any file or tool approvals. The skill validates it with `check_model_router`. Reopen **Routers** and select your router.

Send a task. The routing line identifies the route, model, and effort. The response footer identifies the answering model.

Open a router's **Details** to inspect its routes, model configurations, and switching mode. Select its file name to edit it. New and changed files are detected without reloading.

### Write a router file

Alternatively, create `<name>.model-router.yaml` in `~/.agents/model-routers/` on macOS or Linux, or `%USERPROFILE%\.agents\model-routers\` on Windows. Use lowercase letters, digits, and single hyphens for `<name>`, such as `daily-driver`.

Routers in `~/.copilot/model-routers/` are also supported. For duplicate names, `~/.agents/` takes precedence.

Adapt this example's models to your account, manually or with `/model-router`:

```yaml
version: 1
display-name: Daily Driver
description: Reasoning for multi-file work, faster responses for small edits.
routes:
  - name: build
    model: opus
    effort: high
    when: Debugging, implementing features, or changing behavior across files.
    guidance: Inspect the relevant code before editing. Run the relevant tests after changes.
  - name: quick
    model: haiku
    effort: low
    when: Small, well-defined edits, such as renaming a local variable or updating a comment.
```

* **Models:** Use a family for its newest available released model, an exact ID for a particular version, or a preference list such as `[opus, haiku]`.
* **Criteria:** Describe the work in `when`, with optional `examples` to distinguish requests. Put your preferred fallback first: an unclear first request uses the first available route.
* **Effort:** Set a supported `effort` level, or let the router choose when routing a request. Top-level `effort: off` keeps model defaults and ignores route effort.
* **Context:** Set `context-size: long` for a larger supported window. Once a chat uses long context, subsequent models retain it where supported.

After manual edits, ask `/model-router` to check for unavailable models, unsupported effort levels, and invalid YAML.

### Control switching and route guidance

By default, the first message after you select a router determines its route for the rest of the chat. To switch routes as the work changes, add at the top level:

```yaml
switching: auto
```

Short continuation replies generally keep the current route. Evaluate edited routing criteria in a new chat.

A route's `guidance` instructs the main agent, including steps, [skills](/docs/agent-customization/agent-skills.md), or [custom agents](/docs/agent-customization/custom-agents.md) to use. Switching routes replaces that guidance. Running background subagents delay guidance changes until a routed turn after they finish.

Top-level `guidance` influences routing decisions, not the agent's work. Put instructions such as running tests in route guidance. Guidance doesn't enforce workflows or permissions.

Switching models resets the prompt cache and can increase [AI credit usage](/docs/agents/concepts/language-models.md#ai-credits-and-model-costs). Guidance changes, higher effort, and larger context windows can also add cost.

### Check unexpected routing

For unexpected choices, ask `/model-router` to review overlapping criteria and add representative examples. Models must be available to your account and permitted by organization policies.

| Condition | Behavior |
|---|---|
| All models in a route are unavailable | The route is skipped. |
| Router file is invalid, missing, or has no available models | The chat keeps its current model and shows a notice. |
| Routing is unavailable for the first request | The first available route is used, with a notice. |
| Routing fails for a later request | The current route is kept. |

A fallback isn't necessarily the best match for your task.

## Manage language models

You can use the language models editor to view all available models, choose which models are shown in the model picker, and add more models by adding from built-in providers or from extension-provided model providers.

To open the Language Models editor, open the model picker in the Chat view and select **Manage Language Models** (gear icon) or run the **Chat: Manage Language Models** command from the Command Palette. The Language Models editor opens by default in a [modal overlay](/docs/editing/getting-started/userinterface.md#modal-editors) on top of the editor area.

![Screenshot that shows the Language Models editor.](images/language-models/language-models-editor.png)

The editor lists all models available to you, showing key information such as the model capabilities, context size, billing details, and visibility status. By default, models are grouped by provider, but you can also group them by visibility.

You can search and filter models by using the following options:

* Text search with the search box
* Provider: `@provider:"OpenAI"`
* Capability: `@capability:tools`, `@capability:vision`, `@capability:agent`
* Visibility: `@visible:true/false`

### Customize the model picker

You can customize which models are shown in the model picker by changing the visibility status of models in the Language Models editor. You can show or hide models from any provider.

Hover over a model in the list and select the eye icon to show or hide the model in the model picker.

![Screenshot that shows the Language Models editor with the eye icon to show or hide models in the model picker.](images/language-models/language-models-hide.png)

### Pin favorite models

Pin models to keep them in a fixed position at the top of the model picker. Pinned models appear in a dedicated **Pinned** section and don't shift around as you use other models.

To pin or unpin a model:

1. Open the model picker in the chat input field.

1. Hover over a model and select the pin icon to add it to the **Pinned** section.

1. To unpin a model, hover over it in the **Pinned** section and select the unpin icon.

## Add your own providers and local models

To connect models outside your GitHub Copilot plan or run models on your machine, see [Add model providers and local models](/docs/agent-customization/model-providers.md):

* [Bring your own language model key (BYOK)](/docs/agent-customization/model-providers.md#bring-your-own-language-model-key) for built-in providers, marketplace extensions, and custom API endpoints.
* [Use on-device models](/docs/agent-customization/model-providers.md#use-on-device-models) `feature(on-device-models)` for Copilot-managed models running locally with llama.cpp.

## Configure models for other features

In addition to the main chat model, you can configure which model is used for inline chat, inline suggestions, Voice Mode, and background utility tasks.

### Change the model for inline chat

You can configure a default language model for editor inline chat. This enables you to use a different model for inline chat than for chat conversations.

To configure the default model for inline chat, use the ``inlineChat.defaultModel`` setting. The setting lists all available models from the model picker.

If you change the model during an inline chat session, the selection persists for the remainder of the session. After you reload VS Code, the model resets to the value specified in the ``inlineChat.defaultModel`` setting.

### Change the model for inline suggestions

To change the language model that is used for generating inline suggestions in the editor:

1. Select **Configure Inline Suggestions...** from the Chat menu in the VS Code title bar.

1. Select **Change Completions Model...**, and then select one of the models from the list.

> [!NOTE]
> The list of available models might vary and change over time. When no alternative models are available, the option to change the model is not available.
>
> If you are a Copilot Business or Enterprise user, your Administrator needs to enable certain models for your organization by opting in to `Editor Preview Features` in the [Copilot policy settings](https://docs.github.com/en/enterprise-cloud@latest/copilot/managing-copilot/managing-github-copilot-in-your-organization/managing-policies-for-copilot-in-your-organization#enabling-copilot-features-in-your-organization) on GitHub.com.

### Change the model for Voice Mode

To use an OpenAI Live model for spoken agent conversations, [configure Voice Mode with your own OpenAI key](/docs/configure/accessibility/voice.md#use-your-own-openai-key). `feature(voice-mode)` The voice model handles the spoken conversation separately from the model selected for coding tasks in chat.

### Change the model for utility tasks

In addition to the main chat model, VS Code uses lightweight models in the background for utility tasks such as generating titles, creating commit messages and pull request descriptions, and detecting intent. The model you select for a chat or agent session does not control these utility tasks. By default, these tasks use built-in utility models provided by GitHub Copilot. You can override which model is used for these tasks with any available model, including [BYOK](/docs/agent-customization/model-providers.md#bring-your-own-language-model-key) and extension-provided models.

There are two settings for utility models, depending on the type of task:

* ``chat.utilityModel``: Override the model used for general utility flows, such as generating titles and summaries, settings search, and Git review.
* ``chat.utilitySmallModel``: Override the model used for fast, lightweight utility flows, such as commit messages, pull request titles and descriptions, rename suggestions, branch name generation, prompt categorization, and intent detection. A fast and inexpensive model is recommended for this setting.

Both settings default to **Default**, which uses the built-in utility model from GitHub Copilot.

If you use BYOK models without signing into a GitHub account, the built-in utility models are not available. VS Code shows a notification in the Chat view that prompts you to configure utility models. Set ``chat.utilityModel`` and ``chat.utilitySmallModel`` to a BYOK model to enable utility features like title generation, commit message creation, and pull request description creation.

#### Configure the default utility model for BYOK models

When you select a [BYOK](/docs/agent-customization/model-providers.md#bring-your-own-language-model-key) model as the main agent model, use the ``chat.byokUtilityModelDefault`` setting to control which model built-in utility flows use by default. This setting accepts the following values:

* **None**: Do not use a default utility model.
* **Main Agent Model**: Use the selected BYOK main agent model for utility flows.
* **GitHub Copilot**: Use the default GitHub Copilot utility models.

> [!NOTE]
> By default, utility flows use GitHub Copilot utility models when a Copilot token is available. If no Copilot token is available, configure ``chat.utilityModel`` and ``chat.utilitySmallModel``, or select **Main Agent Model**, to enable utility features.

This setting has no effect when the main agent model is provided by GitHub Copilot. A specific model configured in ``chat.utilityModel`` or ``chat.utilitySmallModel`` takes precedence over this default.

## Related resources

* [Understand language models](/docs/agents/concepts/language-models.md)
* [Add model providers and local models](/docs/agent-customization/model-providers.md)
* [Compare and choose models for your coding tasks](/docs/agents/guides/choose-a-model.md)


---
# DOCUMENT_SOURCE: microsoft_vscode-docs::docs/agent-customization/migrate-customizations.md
- **CANONICAL_URL**: https://code.visualstudio.com/docs/agent-customization/migrate-customizations
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode-docs/main/docs/agent-customization/migrate-customizations.md
- **SHA256_FINGERPRINT**: `e7fbe62d4b9016efb448563830b74f9384fdc06ef47ec1b89c6a1db219354d70`
- **LAST_VERIFIED_UTC**: 2026-11-25T07:44:00.987309+00:00
---

**MetaDescription**: Migrate agent customizations and resolve harness compatibility gaps in VS Code.

# Migrate customizations to the Copilot harness in VS Code

Move your existing Local customizations to the Copilot harness without losing the workflows you rely on. Use the migration list for supported file moves and conversions, then verify the result with a representative task before retiring the original setup.

Start with the path for your customization below. You don't need to complete every migration in this article. For answers about keeping Local available, MCP secrets, custom discovery paths, and agent tool names, see the [migration FAQ](#frequently-asked-questions).

The Local harness `feature(local-harness)` is deprecated and will be removed by **February 2027**. Complete your customization migration before then. For the broader workflow transition, including session continuity, organization rollout, and policy verification, follow [Move from Local to the Copilot harness](/docs/agents/run/move-to-copilot.md).

> [!NOTE]
> This article covers migration to the Copilot harness. For the Claude or Codex harness, use the locations and formats in the provider documentation.
>
> Claude and Codex harnesses are disabled when [Copilot enterprise-managed settings apply](/docs/enterprise/manage-ai-settings.md#claude-and-codex-availability), unless your administrator explicitly permits them. Contact the IT team that deployed the settings to discuss access.

## Choose a migration path

| Existing customization | Destination or replacement | How to migrate | What to recheck |
|------------------------|----------------------------|----------------|-----------------|
| Workspace or profile MCP servers | Portable Copilot MCP configuration | [Migrate compatible server entries](#migrate-mcp-servers). Review unsupported properties manually. | Authentication, available tools, enabled state, and sandbox settings |
| Workspace or user prompt files | Project or user skills | [Convert prompt files](#convert-prompt-files-to-skills). Use **Migrate with Agent** when the workflow also needs an agent or tool configuration. | Explicit invocation and any omitted `agent`, `model`, or `tools` properties |
| Agents and instructions in profile user data | Copilot user folders | [Move user customizations](#move-user-agents-and-instructions). | Discovery and behavior in a new Copilot session |
| Files in configured search locations | Native workspace or user folders | [Move files from configured locations](#move-customizations-from-configured-locations). | Destination scope and duplicate active copies |
| Hooks in files, settings, agents, or plugins | Supported Copilot hook sources and scripts | Use [Migrate with Agent](#migrate-local-format-hooks-with-the-agent) for detected Local-format files, or [migrate manually](#prepare-hooks-for-migration). No automatic hook conversion is available. | Event timing, script inputs and outputs, approvals, and failure paths |
| User-defined tool sets | Workflow-specific tool configuration | [Replace tool-set references](#replace-tool-sets). | Required capabilities and tool restrictions |
| Chat participants | A publisher-provided replacement or a direct agent request | [Replace participant workflows](#replace-chat-participants). | Service access, attached context, and expected results |
| Plugins or extension-provided customizations | A compatible installation | [Manage these separately](#customizations-without-automatic-migration). | Publisher setup, harness compatibility, and required extensions |

Use the [publisher guidance](#if-you-maintain-a-participant) only if you maintain a participant implementation. Installing a replacement doesn't require you to build a plugin.

## Open the migration list

Before changing a customization:

* Commit or back up workspace files, scripts, and user settings that you might change.
* Choose a small task that works with the original customization. Record its expected result, required tools, and approvals so you can compare them after migration.
* Review the source and destination for each item. Original and migrated copies don't synchronize.
* If you don't maintain the repository, use **Migrate with Agent** to prepare a pull request, or ask a repository maintainer to make the change.

A notice appears in chat when a workspace requires customization migrations. Select **Review Migrations** to open the list. To open it directly:

1. In the Chat view or Agents window, select **Copilot** as the **Session Target**.
1. Run **Chat: Open Customizations** from the Command Palette (``Shortcut: workbench.action.showCommands``).
1. Select **Migrations**.

The migration tree groups the detected work by workspace and user scope.

Choose how to handle the migration:

* **Migrate**: select items in a group, review or change the destination when available, and select **Migrate**. VS Code performs the supported file move or conversion.
* **Migrate with Agent**: start a guided migration in chat for customizations that need semantic changes or repository work. This action uses Copilot credits. The agent creates a recovery bundle, preserves source files by default, and asks separately before it cleans up the source. For workspace migrations, it can prepare a pull request.
* **Review**: open an item under **Needs manual review** to understand why it cannot migrate automatically and edit its source configuration.

Use **Ignore** from a migration group's actions when you do not want to handle that group now. Select **Show Ignored Migrations** to restore ignored groups.

Keep your backup until you [verify the migration](#verify-the-migration). Automatic MCP migration removes successfully migrated source entries, while **Migrate with Agent** preserves source files by default. Where an original remains, retire it only after verification and avoid leaving both copies active.

## Why migration is needed

The Copilot harness reads customizations from Copilot folders and portable formats. Move custom agents, instructions, and skills from editor-specific storage and configured custom locations to native harness folders so they can be discovered across Copilot clients. VS Code can [forward files from configured locations](#move-customizations-from-configured-locations) for compatibility with existing editor workflows, but other clients do not inherit those settings.

> [!NOTE]
> **For Local harness sessions `feature(local-harness)`:** The agent reads VS Code profile customizations and the additional locations configured through those settings. Moving a customization for the Copilot harness doesn't change which sources the Local harness reads.

Moving customizations to those locations has these benefits:

* The Copilot harness can load them directly without relying on an editor to provide them.
* Workspace customizations stay with the repository and can be shared through source control.
* VS Code and GitHub Copilot CLI read the same Copilot customization files. The GitHub Copilot app also uses repository and Copilot CLI skills and MCP server configuration.
* You can remove old location settings and avoid maintaining duplicate copies.

The destination depends on the migration type and scope. User-data migrations stay at user scope. Workspace migrations stay with the workspace. The migration tree shows the destination selected for each group.

For a complete list of customization types and supported locations, see the [Copilot customization cheat sheet](https://docs.github.com/en/copilot/reference/customization-cheat-sheet). Learn how these customizations appear in the [GitHub Copilot app](https://docs.github.com/en/copilot/how-tos/github-copilot-app/customize-github-copilot-app).

## Migrate MCP servers

MCP server migration moves compatible configurations to files that the Copilot harness reads directly:

Migration is different from [editor forwarding](/docs/agents/reference/mcp-configuration.md#editor-forwarding-to-copilot), which can make eligible existing definitions available without moving their configuration. Neither path preserves every editor-specific capability. Check [MCP support and limitations](/api/extension-guides/ai/mcp.md#mcp-support-in-copilot) if your workflow depends on prompts, resources, sampling, or interactive UI.

| Existing configuration | Destination |
|------------------------|-------------|
| Workspace `.vscode/mcp.json` | `.mcp.json` at the corresponding workspace root |
| VS Code profile `mcp.json` | `$COPILOT_HOME/mcp-config.json`, or `~/.copilot/mcp-config.json` when `COPILOT_HOME` is not set |

The automatic migration writes workspace servers to `.mcp.json` at the workspace root. Commit the file to source control when your team should share the configuration. For a remote or Dev Container session, paths and user configuration belong to the machine or container where the agent runs.

To migrate MCP servers:

1. Expand the **MCP Servers** group for the workspace or your profile.
1. Select the servers you want to migrate.
1. Review the source, destination, and any properties that the destination format cannot preserve.
1. Select **Migrate** for the group. You can also open one server and select **Migrate** from its detail page.
1. Open the destination file and test the server with the Copilot harness.

Test authentication and the capabilities your workflow needs, not only whether the server starts. Editor sampling model permissions, development mode, and editor-provided UI are not portable configuration properties.

VS Code writes and verifies each destination entry before removing the migrated entry from its source file. Unselected servers and servers that cannot be migrated stay in their current files.

A migration with changes can remove VS Code-specific metadata, including registry update information, version metadata, development-mode behavior, or per-server sandbox settings. The migration page lists the changes for each server.

> [!IMPORTANT]
> Disabled state is not stored in `.mcp.json` or `mcp-config.json`. VS Code preserves workspace disablement in the current profile when possible, but user-level disablement can be lost. Other Copilot clients and other machines can treat the migrated server as enabled. Review the server's enabled state in each client before use.

Servers that cannot migrate automatically appear under **Needs manual review**. Select **Review** to open the server details and the source configuration. Resolve configuration errors, missing values, or duplicate server names, and then retry. You can also use **Migrate with Agent** for guided help. For MCP formats and supported locations, see the [MCP configuration reference](/docs/agents/reference/mcp-configuration.md#configuration-file).

### Check MCP values before migration

Use the following table to decide whether a server can migrate automatically and what to review.

| Source configuration | Migration result | What to do |
|----------------------|------------------|------------|
| Standard `command`, `args`, `env`, `url`, and `headers` values | Migrates automatically and adds `tools: ["*"]` | Inspect the server's tools. Replace `*` with the specific tools Copilot should invoke when you do not want every server tool available. |
| `${workspaceFolder}`, `${workspaceRoot}`, `${workspaceFolderBasename}`, `${workspaceRootFolderName}`, `${cwd}`, or `${pathSeparator}` | Migrates after VS Code resolves the variable and writes its current value | Review the resulting value before you share the destination file or use it on another machine. |
| `gallery`, `version`, `dev`, or `sandboxEnabled` | Migrates with changes and removes these properties | Review the migration warning. Decide how to handle updates, development behavior, or sandboxing after migration. |
| Eligible non-password `promptString` or `pickString` inputs declared in the same source file | Migrates to environment-variable references | Review the generated variable names and defaults. Stdio entries can include default or empty values in `env`. HTTP entries use references in URLs or headers. |
| Password inputs, command inputs, `${command:...}`, or other unsupported variables | Does not migrate automatically | If environment variables meet your requirements, [replace the input with an environment-variable reference](#replace-input-prompts-with-environment-variables). Do not copy a resolved secret into the MCP file. |
| `${config:...}` | Eligible setting references migrate to environment-variable entries based on the effective setting values | Review generated values before sharing the file. Unlike an environment-variable reference, this conversion can write setting values into the destination configuration. |
| `${env:NAME}` | Eligible references migrate automatically to `${NAME}` | The reference is preserved without writing the resolved environment value. Define the variable in the environment of the host that runs or connects to the server. |
| `cwd` | Does not migrate automatically | Add `cwd` manually only when the server requires it, and verify the path on the machine where the agent runs. |
| `envFile` | Does not migrate automatically | Export the required variables in the environment used to start the agent and reference them from `env`. Do not copy secret values into the MCP file. |
| SSE transport | Does not migrate automatically | Use `type: "sse"` only when the server does not support Streamable HTTP. SSE is deprecated. |
| A VS Code `oauth` object | Does not migrate automatically | Remove the nested object to use OAuth discovery, or translate supported client settings to the flat Copilot OAuth fields. Authenticate when Copilot prompts you. |
| Environment variables with `null` values | Does not migrate automatically | Remove the entry or provide a supported value. |
| Additional VS Code-specific properties | Does not migrate automatically | Remove or replace the unsupported property before you retry. |
| A different server with the same name in the destination or another workspace root | Migration stops without changing the source | Rename or remove the conflicting server, and then retry. |

Input variables need special attention. The VS Code MCP format can prompt for values such as API keys through `${input:api-key}`. The Copilot MCP format does not use this input flow. Migration converts eligible non-secret inputs to environment variables, but password and command inputs require manual changes.

> [!IMPORTANT]
> VS Code per-server sandbox settings and top-level `sandbox` rules do not transfer to the Copilot harness configuration. The Copilot harness uses session-level sandbox settings. Local stdio MCP servers run in the Copilot harness sandbox only when local sandboxing and MCP server sandboxing are enabled. Remote HTTP and SSE servers are not locally sandboxed. Review these settings before enabling a migrated server.

When a server requires manual work:

1. Keep the original configuration until the Copilot server starts and provides the expected tools.
1. Open the source configuration and identify each unsupported field or variable.
1. Follow the [Copilot CLI MCP server guidance](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers) for the destination configuration.
1. Decide how to provide secrets, authentication, or environment-specific paths. Do not copy sensitive values into a committed file.
1. Test the server with the Copilot harness before you remove the original entry.

### Replace input prompts with environment variables

Portable `.mcp.json` and Copilot user `mcp-config.json` support environment-variable references. If your security requirements permit environment variables, use them instead of input prompts. This keeps credential values out of the configuration file, but does not provide prompting or secret storage.

For example, an HTTP server in `.vscode/mcp.json` might use `"Authorization": "Bearer ${input:api-key}"`. Create the corresponding portable entry with `${SERVICE_API_KEY}` instead:

```json
{
    "mcpServers": {
        "service": {
            "type": "http",
            "url": "https://api.example.com/mcp",
            "headers": {
                "Authorization": "Bearer ${SERVICE_API_KEY}"
            },
            "tools": ["*"]
        }
    }
}
```

Replace the example URL with your server's endpoint. For a stdio server, reference the variable in its `env` values instead:

```json
{
    "env": {
        "API_KEY": "${SERVICE_API_KEY}"
    }
}
```

Add this `env` object to the server's existing command and arguments. To update a portable entry, use **Chat: Open Customizations** > **MCP Servers** and select the server. For Copilot user configuration, enter references in the headers or environment-variable fields of the [configuration form](/docs/agents/run/manage-mcp-servers.md#edit-an-mcp-server-configuration), then select **Save**. For workspace-root `.mcp.json`, select **Other Properties** and edit the source JSON because the form rejects `${...}` expressions. Enter the reference, not the credential value.

Before testing:

1. Provide `SERVICE_API_KEY` through your organization's approved environment or credential-injection mechanism. It must be available to the host that runs the stdio server or connects to the HTTP server.
1. For a remote or Dev Container session, configure the variable in that host or container. Setting it in an unrelated terminal does not update an already-running Agent Host. If you change the launch environment, restart the affected client or Agent Host so it inherits the change.
1. Verify that the server connects and its tools work in a Copilot session. Remove an old input declaration only after no remaining server uses it, and retire the original server entry after verification.

Use `${NAME}` rather than the VS Code-specific `${env:NAME}` in the portable file. For non-secret defaults, `${NAME:-default}` is also supported. Do not put a secret in a default or replace a reference with a literal credential in the form or JSON.

Environment variables are not a secret store. This migration does not meet a requirement to avoid both environment variables and credentials in files. See [prompted-secret limitations](#can-copilot-pass-a-prompted-secret-to-an-http-mcp-server-without-an-environment-variable-or-a-file).

## Convert prompt files to skills

Copilot harness sessions use [agent skills](/docs/agent-customization/agent-skills.md) for reusable workflows and do not load `*.prompt.md` files. Convert workspace and user prompt files to skills to use those workflows with the Copilot harness. Prompt files remain supported in Local harness `feature(local-harness)` sessions.

> [!IMPORTANT]
> Conversion preserves explicit invocation by adding `disable-model-invocation: true` to the generated skill. If you later remove that restriction, the agent can select the skill automatically for relevant tasks. Review the description and instructions with the repository maintainer before enabling automatic invocation for a shared skill. Convert a personal workflow to a user skill instead.

To convert prompt files:

1. Expand **Convert Prompt to Skills** for the workspace or your profile.
1. Select the prompt files to convert.
1. Review the source and destination. Open a prompt if you want to inspect it.
1. Select **Migrate**.

Conversion maps the prompt file's `name`, `description`, and argument guidance to the skill. It does not preserve prompt-specific `agent`, `model`, or `tools` selection. VS Code lists omitted properties after migration. If the prompt depends on a specific agent, model, or tool set, use **Migrate with Agent** to create a corresponding custom agent or adapt the workflow.

In a new Copilot session, invoke the converted skill explicitly and compare its output and tool activity with the original prompt's result. Check any replacement agent or tool restrictions separately. Remove the old prompt file only after the workflow meets your requirements.

## Move user agents and instructions

The Copilot harness does not read custom agents and instructions stored in VS Code profile user data. User customization migration copies agents to `~/.copilot/agents` and instructions to `~/.copilot/instructions` without changing their names, types, or contents.

To move user customizations:

1. Expand **User Data** under **Your profile**.
1. Select the custom agents and instructions to move.
1. Review the user destination shown for the group.
1. Select **Migrate**.

The migrated files are not included in [Settings Sync](/docs/configure/settings-sync.md).

After migration, start a Copilot harness session and verify that the agents and instructions are available. See [custom agent locations](/docs/agents/reference/custom-agent-file-reference.md#custom-agent-file-locations) and [instruction file locations](/docs/agents/reference/custom-instructions-reference.md#user-instructions) for the supported destinations.

## Move customizations from configured locations

Use native Copilot folders rather than adding custom search locations. Native locations let the harness discover customizations without relying on the editor. GitHub Copilot CLI and the GitHub Copilot app do not inherit VS Code location settings.

The following settings remain supported for compatibility with existing editor workflows and are not deprecated:

* ``chat.agentFilesLocations``
* ``chat.instructionsFilesLocations``

The ``chat.agentSkillsLocations`` setting is deprecated. Move skills to native harness folders rather than adding new skill search locations. The older `chat.modeFilesLocations` setting is also deprecated.

VS Code forwards files discovered in additional configured locations to Agent Host harnesses, including Copilot. The harness does not read the settings itself. Additional locations supplement the harness's built-in locations without removing them.

Although these settings remain supported, custom locations are not recommended for Copilot workflows because they are editor-specific. If an MCP tool downloads specialist agents, update it to write to a native workspace or user agent folder rather than adding another search location.

Move existing files to the native Copilot folders for their scope:

| Customization | Workspace destination | User destination |
|---------------|-----------------------|------------------|
| Custom agents | `.github/agents` | `~/.copilot/agents` |
| Instructions | `.github/instructions` | `~/.copilot/instructions` |
| Skills | `.github/skills` or `.agents/skills` | `~/.copilot/skills` or `~/.agents/skills` |

To migrate custom locations:

1. Expand **Custom location settings** for the workspace or your profile.
1. Select the agents, instructions, and skills to move.
1. Review or change the destination for the group.
1. Select **Migrate**.

Prompt files from ``chat.promptFilesLocations`` are handled by [prompt file migration](#convert-prompt-files-to-skills), not location migration.

Standalone GitHub Copilot CLI does not inherit these editor settings. It separately supports additional instruction directories through `COPILOT_CUSTOM_INSTRUCTIONS_DIRS`. VS Code does not migrate or clear that environment variable.

> [!NOTE]
> The migration list can suggest moving files from configured locations even when they work through editor forwarding. Review the destinations and avoid leaving duplicate active copies after migration. The migration suggestion behavior is tracked in [microsoft/vscode#342185](https://github.com/microsoft/vscode/issues/342185).

## Verify the migration

After completing the migration path for your customization:

1. Start a new Copilot harness session in the repository and environment where you intend to use it.
1. Confirm that the migrated agents, instructions, skills, MCP servers, or plugins appear in the Agent Customizations editor. This checks discovery, not whether they work.
1. Repeat the representative task you chose before migration without restating the customization's guidance.
1. Check actual inclusion or invocation through references, tool activity, or hook execution logs, as applicable. Compare the output, tools, and approvals with your expected result.
1. For a replaced tool set, check for missing capabilities and preserved tool restrictions. For a replaced participant, test its workflows, unavailable-service errors, approvals, input collection, and any MCP App interactions.
1. Check that old and migrated copies aren't both active.
1. Review and commit workspace migrations when your team should share them. Remove remaining old files and settings only after the migrated customization works.

For remote or Dev Container sessions, perform these checks in the destination environment. User customization folders belong to the machine or container where the agent runs. Hook migrations also require the [script and live-session checks](#verify-before-retiring-the-original) below.

## Customizations without automatic migration

The migration list does not automatically convert every customization type:

* **Custom agents with Local harness-specific behavior**: use **Migrate with Agent** when an agent depends on Local harness `feature(local-harness)` tool names, tool sets, hooks, or other behavior that needs semantic changes.
* **Tool sets**: deprecated and not supported in the Copilot harness. [Replace tool-set references](#replace-tool-sets) with tools configured for the workflow.
* **Chat participants**: deprecated and not supported in the Copilot harness. [Replace participant capabilities](#replace-chat-participants) with plugins that combine skills, MCP tools, and, when needed, MCP Apps.
* **Hooks**: there is no automatic hook conversion. Use [Migrate with Agent](#migrate-local-format-hooks-with-the-agent) for detected Local-format files. For other sources or manual migration, follow [Migrate hooks](#migrate-hooks) to review discovery, command configuration, script inputs, and output decisions.
* **Plugins and marketplaces**: manage these separately from the migration list. See [Discover and install plugins](/docs/agent-customization/agent-plugins.md#discover-and-install-plugins).
* **Extension-provided customizations**: extensions can provide tools, MCP servers, custom agents, skills, and instructions. Keep the contributing extension installed. Extension tools are available only in editor chat while the extension runs. Learn how to [manage extension tools for the Copilot harness](/docs/agents/run/tools.md#add-extension-tools-for-the-copilot-harness).

## Migrate hooks

Migrate a hook's configuration **and** its script. A file can load in the Copilot harness while its script no longer matches a tool, reads the wrong arguments, or returns an output the destination does not use. Copying a file or changing an event name alone does not verify a migration.

This procedure applies to personal hooks as well as shared hooks. VS Code, the GitHub Copilot app, and GitHub Copilot CLI use the same Copilot harness and hook format. The migration is from the older Local hook contract to that shared contract, not to a command-line tool.

The [Copilot hooks reference](https://docs.github.com/en/copilot/reference/hooks-reference) documents the shared configuration and command-hook payloads. The [Local hooks reference](/docs/agents/reference/hooks-reference.md) describes the source format for an existing Local hook.

### Migrate Local-format hooks with the agent

The Agent Customizations editor marks detected Local-format hooks as **Needs attention**. This warning identifies a compatibility risk, not proof that the hook is broken.

1. Complete [Prepare hooks for migration](#prepare-hooks-for-migration) before starting.
1. In **Hooks**, open the affected hook and select **Review Migrations**. Alternatively, [open the migration list](#open-the-migration-list) directly.
1. Review the **Local-Format Hooks** group, which lists your detected workspace and user hook files.
1. Select **Migrate with Agent** in a local **Copilot** session. The agent reviews the hook file and its scripts together and asks before changing the intended behavior.
1. Review the resulting changes and [verify the migration](#verify-the-migration) before relying on the hook.

Unlike a file move, hook migration can update the configuration and scripts in place. The recovery bundle includes the hook file and directly referenced scripts within the workspace or hook folder. Keep your own backup of other dependencies. For plugin or administrator-managed hooks, work with the publisher or administrator instead of changing an installed copy.

To migrate manually, use the preparation, source inventory, and conversion guidance below.

### Prepare hooks for migration

Before editing a configuration or starting a Copilot session:

1. Back up the original configuration **and** its scripts, including user settings that are not in source control.
1. Record which hooks are enabled, disabled, or excluded by Local discovery settings. In Copilot sessions, ``chat.useHooks`` uses User settings or policy to control repository and custom-agent hooks, but does not stop user hooks, policy hooks, or hooks loaded directly from plugin folders. `chat.useClaudeHooks` and `chat.hookFilesLocations` do not configure Copilot discovery. A previously ignored file can become active without being moved. Review [hook execution controls](/docs/agent-customization/hooks.md#control-which-hooks-run).
1. Keep unvalidated configurations outside discovered sources. For example, stage a standalone file with a `.json.disabled` suffix, and use a new script filename rather than overwriting the original. For inline settings, prepare the new `hooks` entries separately before merging them.
1. Preserve intentionally disabled hooks using the destination's controls. Do not activate the original and converted configurations together.

For standalone Copilot hook files, top-level `disableAllHooks: true` skips only the hooks in that file. In repository Copilot settings, the same property skips hooks from all non-policy sources for that repository. Policy hooks are not disabled by this control. See [disabling hooks](https://docs.github.com/en/copilot/reference/hooks-reference#disable-all-hooks), and coordinate managed-hook changes with your administrator.

### Find every hook source

Inventory each configuration and the scripts it invokes before changing anything. Preserve personal hooks at user scope and shared hooks with their repository or plugin.

| Source | What to review for the Copilot harness |
|--------|---------------------------------------|
| Repository hook files | Use `.github/hooks/*.json` at the repository root. Review the script paths as well as the JSON. |
| User hook files | Use `*.json` files under `~/.copilot/hooks/`, or `%USERPROFILE%\.copilot\hooks\` on Windows. Copilot uses `$COPILOT_HOME/hooks/` when `COPILOT_HOME` is set. Check the destination process's home directory. |
| Additional Local locations | `chat.hookFilesLocations` does not configure Copilot discovery. Move the configuration and its dependencies to a supported source, or package shared hooks in a plugin. |
| Repository settings | The Copilot harness reads an inline `hooks` map from `.github/copilot/settings.json` and `.github/copilot/settings.local.json`. It also reads repository `.claude/settings.json` and `.claude/settings.local.json`. Preserve other settings; do not replace a settings file with a standalone hook-file envelope. |
| User settings | Copilot reads inline hooks from `~/.copilot/settings.json`, not `~/.copilot/config.json`. Do not assume a Local hook in `~/.claude/settings.json` is discovered by Copilot. Move it to a documented Copilot user source. |
| Custom agent frontmatter | Preserve the agent's `hooks` map and review the [agent-scoped hook contract](https://docs.github.com/en/copilot/reference/hooks-reference#agent-scoped-hooks). VS Code forwards scoped hooks for converted agents, including plugin-provided agents. Verify execution and expected decisions before completing the migration. Copilot excludes scoped hooks from remote or organization-hosted agent definitions. |
| Installed plugins | Update the plugin's source package or obtain an updated version from its publisher. Do not patch an installation cache. Keep scripts with the plugin and review its path variables, events, and payloads. See [hooks in plugins](/docs/agents/reference/agent-plugin-reference.md#hooks-in-plugins). |
| Administrator-managed hooks | Coordinate changes with the administrator. Policy hooks and managed plugin hooks have different discovery and trust rules from personal files. See [enterprise hook controls](/docs/enterprise/manage-ai-settings.md#enable-or-disable-hooks). |

The Copilot harness combines applicable hooks from multiple sources; adding a repository copy does not replace a user or plugin copy. Avoid running both the original and migrated hook. For a shared setup used across repositories, consider distributing the converted hooks and scripts in a plugin rather than copying them into each repository.

Plugin-wide hooks and hooks in a plugin-provided agent's frontmatter are separate configurations. Keep an agent's scoped hooks in its frontmatter when packaging it. Moving them to plugin-wide or repository-wide execution broadens which agents trigger them and is not an equivalent migration.

### Compare configuration and script contracts

The following table compares the [Local implementation](https://github.com/microsoft/vscode/blob/1.142.0/src/vs/workbench/contrib/chat/common/promptSyntax/hookSchema.ts) with the documented [Copilot command-hook contract](https://docs.github.com/en/copilot/reference/hooks-reference#command-hooks). Compatibility aliases do not make the two execution environments identical.

| Area | Existing Local hook | Copilot migration action |
|------|---------------------|--------------------------|
| File format | A `hooks` event map, commonly with PascalCase names. Local also accepts Copilot event and command aliases. | Use the documented standalone JSON format with `version: 1`, or an inline `hooks` map in a supported settings file. |
| Command selection | `command`, with `windows`, `linux`, and `osx` overrides. Local also accepts `bash` and `powershell`. | Standalone command hooks document `command` as a fallback and `bash` or `powershell` as platform commands. Preserve separate Linux and macOS behavior in a script if needed. Agent-scoped hooks also document `windows`, `linux`, and `osx`; do not assume identical field support for every source. |
| Arguments | Event data arrives on stdin, not as positional command arguments. | Continue reading JSON from stdin. `exec` with `args` is a separate, shell-free invocation option, not an event-payload mapping. Do not combine it with shell command fields. |
| Working directory | Relative `cwd` resolves from the workspace root; Local also resolves absolute paths and `~`. | Copilot supports repository-relative or absolute `cwd`. Recheck paths when moving a user hook, plugin, or workspace to a remote host or worktree. |
| Environment | `env` adds values to the extension host's inherited environment. | Review the destination's inherited variables and documented expansion rules. Neither `env` nor `cwd` grants additional sandbox access. |
| Timeout | Default 30 seconds. Local prefers `timeout` over `timeoutSec` if both are present. | Default 30 seconds. Copilot prefers `timeoutSec` over its `timeout` alias. Specify only one field. |
| Common input | ISO timestamp, `session_id`, `hook_event_name`, and optional transcript information. | camelCase events use `sessionId` and a numeric epoch-millisecond `timestamp`. PascalCase aliases select compatible snake_case fields and ISO timestamps. |
| Tool input | `tool_name`, `tool_input`, and `tool_use_id`. | camelCase events use `toolName` and `toolArgs`. PascalCase `PreToolUse` can report names such as `Read`, `Write`, or `Edit` instead of runtime names. Inspect the actual tool arguments; names and schemas are not a one-to-one Local mapping. |
| Tool result | `PostToolUse` receives `tool_response`. | `postToolUse` receives `toolResult`; the compatible format uses `tool_result`. Rewrite result readers, not just input readers. |
| Tool decisions | Nested `hookSpecificOutput.permissionDecision` and optional `updatedInput`. | Use the documented top-level `permissionDecision`, `permissionDecisionReason`, and `modifiedArgs`. Return `{}` when there is no hook decision, rather than granting approval with `allow`. |
| Post-tool context | `hookSpecificOutput.additionalContext`. | Return top-level `additionalContext`. A post-tool hook runs after the action; it cannot undo the completed action. |
| Exit codes | Exit `2` is blocking. Other nonzero exits produce a nonblocking warning. | GitHub documents command `preToolUse` errors and nonzero exits as denying the tool, but timeouts as continuing through normal permissions. Other events have different failure behavior. Test each event's error path. |

For complete output and failure rules, see [Copilot decision control](https://docs.github.com/en/copilot/reference/hooks-reference#pretooluse-decision-control) and [command-hook exit codes](https://docs.github.com/en/copilot/reference/hooks-reference#exit-codes-for-command-hooks).

### Review event timing

Use this table to find the event that corresponds to the same point in the agent's workflow, not as a mechanical rename list. Changing a configured event from PascalCase to camelCase also changes its stdin payload.

| Local event | Copilot event | Behavior to verify |
|-------------|---------------|--------------------|
| `SessionStart` | `sessionStart` | Copilot includes new and resumed sessions. Do not assume `source` is always `new`. |
| `UserPromptSubmit` | `userPromptSubmitted` | Runs before the submitted prompt reaches the model. Verify any prompt-blocking behavior and the reason shown in chat. |
| `PreToolUse` | `preToolUse` | Runs before a tool executes. Verify the tool name, argument schema, and permission result. |
| `PostToolUse` | `postToolUse` | Runs after a successful tool. Copilot has a separate `postToolUseFailure` event. |
| `PreCompact` | `preCompact` | Copilot documents manual and automatic triggers. It is a notification, not a way to prevent compaction. |
| `SubagentStart` | `subagentStart` | Review the agent identity fields and which subagent types emit events. The hook reference excludes the built-in `general-purpose` agent. |
| `SubagentStop` | `subagentStop` | Review response and identity fields, block decisions, and continuation limits. |
| `Stop` | `agentStop` | The agent is finishing a turn. This is **not** `sessionEnd`, which indicates session termination. |

### Handle fields without a documented equivalent

Do not carry these assumptions into a migrated script:

* **Common Local outputs:** `continue`, `stopReason`, and `systemMessage` are not a documented cross-event Copilot command-hook contract. Choose the destination's event-specific output. Do not treat denying one tool as stopping the whole session.
* **Nested output envelopes:** accepting a PascalCase input alias does not establish support for every Local `hookSpecificOutput` field. Emit the documented Copilot output.
* **Transcripts and tool IDs:** do not require `transcript_path` or `tool_use_id` on every event. Copilot documents transcript paths for particular events in the agent's workflow, not all tool events. A transcript filename or substring is not proof that the agent read or followed an instruction.
* **Matcher behavior:** Local ignores matcher values. Copilot applies documented matcher rules, including different semantics for compatible `PreToolUse` names. Recheck every filter, including invalid patterns and tools it should not match.
* **SDK callback types:** programmatic callbacks are not JSON-file command hooks. A field in SDK source, such as a callback-only prompt override, is not evidence that a shell hook can use it.
* **Enforcement:** `ask` depends on an interactive approval flow; do not assume it pauses an unattended session. GitHub also documents fail-open timeouts, including for policy hooks. Neither instructions nor a migrated hook alone establishes a security boundary.

### Example conversion

This example requests manual review for one tool. It does not run the tool or interpolate its arguments into a shell command. Use a disposable session and a harmless tool when verifying it.

Keep the original `review-tool.cjs`. Save the converted script as `review-tool-copilot.cjs`, and stage its configuration as `.github/hooks/review-copilot.json.disabled` until the direct checks pass. The suffix keeps the new file out of hook discovery.

**Before, Local configuration:**

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "type": "command",
        "command": "node .github/hooks/review-tool.cjs",
        "env": { "REVIEW_TOOL_NAME": "<local-tool-name>" },
        "timeout": 10
      }
    ]
  }
}
```

**Before, Local script:**

```javascript
const fs = require('node:fs');
const event = JSON.parse(fs.readFileSync(0, 'utf8'));
const toolName = process.env.REVIEW_TOOL_NAME;
if (!toolName || typeof event.tool_name !== 'string') {
  throw new Error('Configure REVIEW_TOOL_NAME and provide a Local tool event.');
}
process.stdout.write(JSON.stringify(event.tool_name === toolName ? {
  hookSpecificOutput: {
    hookEventName: 'PreToolUse',
    permissionDecision: 'ask',
    permissionDecisionReason: 'Review this tool call before it runs.'
  }
} : {}));
```

**After, Copilot configuration:**

```json
{
  "version": 1,
  "hooks": {
    "preToolUse": [
      {
        "type": "command",
        "command": "node .github/hooks/review-tool-copilot.cjs",
        "env": { "REVIEW_TOOL_NAME": "<copilot-tool-name>" },
        "timeoutSec": 10
      }
    ]
  }
}
```

**After, Copilot script:**

```javascript
const fs = require('node:fs');
const event = JSON.parse(fs.readFileSync(0, 'utf8'));
const toolName = process.env.REVIEW_TOOL_NAME;
if (!toolName || typeof event.toolName !== 'string') {
  throw new Error('Configure REVIEW_TOOL_NAME and provide a Copilot tool event.');
}
process.stdout.write(JSON.stringify(event.toolName === toolName ? {
  permissionDecision: 'ask',
  permissionDecisionReason: 'Review this tool call before it runs.'
} : {}));
```

Replace the placeholders with names observed in each session, not with a guessed rename. Use the [tool-name diagnostic](/docs/agent-customization/hooks.md#create-your-first-copilot-hook) to identify a harmless tool in the Copilot session. A hook that validates arguments must also validate the structure of `toolArgs` before using it. This example requires Node.js on the execution host, not a CLI installation.

A post-tool reminder needs an output conversion too:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "additionalContext": "Review the edited documentation against the writing guidelines."
  }
}
```

The Copilot command-hook output is:

```json
{
  "additionalContext": "Review the edited documentation against the writing guidelines."
}
```

### Personal hooks and inline settings

Use the same converted script for a personal hook. Store `review-tool-copilot.cjs` in your user hook directory, not in a repository. Stage this configuration as `~/.copilot/hooks/review-copilot.json.disabled`:

```json
{
  "version": 1,
  "hooks": {
    "preToolUse": [
      {
        "type": "command",
        "command": "node \"<absolute-user-hooks-path>/review-tool-copilot.cjs\"",
        "env": { "REVIEW_TOOL_NAME": "<copilot-tool-name>" },
        "timeoutSec": 10
      }
    ]
  }
}
```

Replace `<absolute-user-hooks-path>` with the user hook directory on the execution host. Keep the quotes around the script path, including when it contains spaces:

| Platform | Example JSON `command` value |
|----------|------------------------------|
| macOS | `"node \"/Users/<user>/.copilot/hooks/review-tool-copilot.cjs\""` |
| Linux | `"node \"/home/<user>/.copilot/hooks/review-tool-copilot.cjs\""` |
| Windows | `"node \"C:\\Users\\<user>\\.copilot\\hooks\\review-tool-copilot.cjs\""` |

If `COPILOT_HOME` is set, use its `hooks` directory instead. The review script does not create a log. If you use the [diagnostic script](/docs/agent-customization/hooks.md#create-your-first-copilot-hook), its log is written beside the script in your user directory.

Alternatively, keep the configuration inline in `~/.copilot/settings.json` while leaving the script in the user hook directory. Merge the following `hooks` member into the existing settings object **after validating the script**:

```json
{
  "hooks": {
    "preToolUse": [
      {
        "type": "command",
        "command": "node \"<absolute-user-hooks-path>/review-tool-copilot.cjs\"",
        "env": { "REVIEW_TOOL_NAME": "<copilot-tool-name>" },
        "timeoutSec": 10
      }
    ]
  }
}
```

Preserve unrelated settings and existing hook entries. If `hooks` or `preToolUse` already exists, merge into it rather than adding a duplicate JSON property. The standalone hook-file `version` property is not needed for this inline map. Choose either the standalone file or inline settings for this hook, not both.

For a shared plugin, use the [bundled-script configuration](/docs/agents/reference/agent-plugin-reference.md#reference-plugin-paths-in-hook-commands) instead of a personal absolute path.

### Check the converted script directly

These checks invoke only the converted script, not an agent or the named tool. Keep its hook configuration inactive while running them. In a terminal at the repository root, pass a matching event on stdin:

**macOS or Linux:**

```bash
printf '%s\n' '{"toolName":"view","toolArgs":{"path":"README.md"}}' |
  REVIEW_TOOL_NAME=view node .github/hooks/review-tool-copilot.cjs
printf '\nExit code: %s\n' "$?"
```

**Windows PowerShell:**

```powershell
$env:REVIEW_TOOL_NAME = 'view'
'{"toolName":"view","toolArgs":{"path":"README.md"}}' |
  node .github/hooks/review-tool-copilot.cjs
Write-Host "`nExit code: $LASTEXITCODE"
```

For a personal hook, replace the script argument with its quoted absolute path. The matching fixture must return the following JSON and exit with code `0`:

```json
{
  "permissionDecision": "ask",
  "permissionDecisionReason": "Review this tool call before it runs."
}
```

Repeat with the following stdin values, keeping `REVIEW_TOOL_NAME=view`:

| Input | Expected stdout | Expected exit code |
|-------|-----------------|--------------------|
| `{"toolName":"grep","toolArgs":{}}` | `{}` | `0` |
| `{}` | No decision JSON; an error on stderr | Nonzero |
| `not-json` | No decision JSON; a parse error on stderr | Nonzero |

These fixtures check the script's input and output handling. They do not establish live tool coverage or approval behavior. For the session check, set `REVIEW_TOOL_NAME` to the actual name found with the [tool-name diagnostic](/docs/agent-customization/hooks.md#create-your-first-copilot-hook), then verify the hook in an interactive Copilot session.

### Verify before retiring the original

1. Run the [direct script checks](#check-the-converted-script-directly) while the destination configuration is inactive. For your own scripts, also exercise argument validation and malformed input.
1. Disable the original hook without deleting its backup. Activate only the converted configuration you intend to use. For the standalone example, rename `review-copilot.json.disabled` to `review-copilot.json`; for settings, merge the validated hook entries into the existing `hooks` map.
1. Select **Copilot** as the **Session Target** and start a new disposable session. Confirm the intended source is discovered and the hook actually fires. A visible file alone is not proof of execution.
1. Test allow, deny, and approval paths as applicable. Separately test a command error and a timeout; they do not necessarily have the same result.
1. Test the relevant events in the agent's workflow, including resuming a session or completing a subagent when used. Check that each hook runs once, not once per duplicate source.
1. Repeat in the target operating system, remote host, container, or worktree. Verify `cwd`, script dependencies, user folders, and sandbox access without logging credentials or full prompts.
1. Only then retire the old configuration. Publish shared changes through the repository or plugin's normal review process.

## Replace tool sets

User-defined tool sets are deprecated and are not supported in the Copilot harness. A tool-set file groups existing tools under a reusable name; it does not implement the tools. Move the tool selection, not the file.

> [!NOTE]
> Tool-set files remain a Local harness `feature(local-harness)` compatibility feature. Tool groups displayed in the Copilot **Tools** tab and supported built-in tool aliases are separate from user-defined tool-set files.

Choose a replacement based on why you used the tool set:

| Previous use | Replacement |
|--------------|-------------|
| Select the same capabilities for a recurring role | Specify the supported tools directly in a [custom agent's `tools` property](/docs/agents/reference/custom-agent-file-reference.md#tools). |
| Control which editor-provided tools are available | Manage tool availability in the [Agent Customizations editor's **Tools** tab](/docs/agents/run/tools.md#manage-available-tools). This selection persists in your profile; it is not a per-request tool-set alias. |
| Attach a named group to a prompt, such as `#reader` | Describe the task and select the relevant custom agent. A user-defined `#reader` alias has no direct replacement. |
| Share a workflow and its external integrations | Package the workflow as a skill and its tools as an MCP server in an [agent plugin](/docs/agent-customization/agent-plugins.md). A plugin packages capabilities; it does not recreate a tool-set alias or enforce a tool allow-list. |

To replace an existing tool set:

1. Open its `.toolsets.jsonc` file and list the tools it contains. Expand references to other tool sets.
1. Find uses of the set in custom-agent `tools` lists, prompt files, and prompt text. Convert prompt files to skills by following [prompt file migration](#convert-prompt-files-to-skills).
1. In a Copilot harness session, review the available tools in the **Tools** tab. Match each old tool to the capability you need. Do not assume Local tool IDs have identical Copilot equivalents.
1. Configure the replacement custom agent with supported tool names. Keep workflow instructions in the agent or skill, rather than copying the tool-set JSON into it.
1. Test the workflow and inspect the tools it actually uses before removing the original set.

For example, a `reader` set might combine code search, symbol usages, diagnostics, and source control changes. Create a review agent with the corresponding available tools, rather than copying `reader` into its `tools` list. If a capability depends on an extension, keep the extension installed and the editor connected. If no equivalent tool is available, adapt the workflow to consume explicitly attached context, add an appropriate integration, or document the missing capability.

> [!IMPORTANT]
> A skill's instructions do not replace a tool allow-list. Converting a prompt to a skill does not preserve its `tools` selection. Tool availability is also separate from [permissions and approvals](/docs/agents/run/approvals.md).

## Replace chat participants

Chat participants, including extension-provided `@participant` integrations, are deprecated and are not supported in the Copilot harness. The Chat Participant API remains available for Local harness `feature(local-harness)` compatibility, but new integrations should not depend on it.

### If you use a participant

For built-in participant workflows, ask the Copilot agent directly. For example, replace `@vscode how do I enable word wrapping` with `How do I turn on word wrapping in the editor?`. For codebase or terminal questions, attach the relevant files, terminal output, or other [context](/docs/chat/copilot-chat-context.md).

For an extension-provided participant, check whether its publisher provides an [agent plugin](/docs/agent-customization/agent-plugins.md), MCP server, or extension tools. Install the replacement and follow its setup instructions. Removing the `@name` prefix does not give Copilot access to the participant's private data, services, or implementation.

There is no automatic conversion of an installed participant. If its publisher has not provided a replacement, ask for one. Keep Local compatibility only while you still need the original integration.

### If you maintain a participant

This section is for extension publishers replacing a participant implementation. If you only use an installed participant, follow the [user guidance](#if-you-use-a-participant) instead.

Start with an **agent plugin containing skills and an MCP server**. Skills describe the domain workflow, and MCP tools provide the data and actions needed to complete it. Add a custom agent when users need an ongoing specialist role. This separates reusable expertise from the code that accesses a service and makes the integration usable beyond one editor.

Choose based on the interaction, not the participant as a whole:

* **[MCP elicitation](/api/extension-guides/ai/mcp.md#elicitation):** use when a tool needs input and standard host controls are sufficient. Supply a question and schema without building a frontend, for example to select exercise difficulty.
* **[MCP Apps](/api/extension-guides/ai/mcp.md#mcp-apps):** use when the interaction needs your own layout, controls, or visualization. Implement a frontend, for example an interactive exercise that accepts answers and shows feedback.

An integration can use both. Prefer [extension tools](/api/extension-guides/ai/tools.md) when the integration needs editor APIs or live editor context that an independent MCP server cannot access.

Inventory the responsibilities of your participant before choosing its components:

| Participant responsibility | Migration approach | What to review |
|----------------------------|--------------------|----------------|
| Domain instructions and examples | Put task-specific knowledge in a skill. Use a custom agent for a persistent role, or instruction files for standing project guidance. | Move the useful instructions, not the entire request-handler implementation. |
| Slash commands such as `@tutor /exercise` | Create explicitly invoked skills for the workflows. Set `disable-model-invocation: true` when they should run only on request. | Choose the skill name and argument guidance. Plugin skills use the plugin's command prefix, not the old `@participant` syntax. |
| Service access, retrieval, or actions | Expose bounded operations as MCP tools and include the server configuration in the plugin. | Preserve authentication, input validation, cancellation, error reporting, and approval requirements. Do not put secrets in the plugin. |
| Missing information or a structured choice during a tool call | Use MCP elicitation to collect input through host-rendered controls. | Requests require an active turn and are canceled in Autopilot. Handle declined or canceled input without continuing the action that needs it. Keep credentials out of forms. |
| Custom forms, visualizations, or interactive exercise UI | Return an MCP App from a tool and implement the interaction in its UI. | This requires a new UI implementation, not a conversion of `ChatResponseStream` calls. |
| Selection, diagnostics, or other editor state | Let users attach context, or expose editor-specific operations through extension tools. | An MCP server does not automatically have access to VS Code APIs. Extension tools require the contributing extension and a connected editor. |
| A procedure that must run in a fixed order | Keep the procedure in a script or tool implementation and use the skill to describe when to call it. | Model instructions are not a substitute for deterministic execution or validation. |
| Custom model calls, conversation history, or response rendering | Refactor a bounded operation into a tool, or retain the bespoke experience in extension commands and views. | A custom agent or skill does not take over the harness's conversation loop. Participant history, feedback events, routing rules, and arbitrary response parts have no automatic mapping. |

Neither an elicitation response nor an MCP App confirmation replaces host tool approvals or service authorization.

MCP Apps require a client that supports their UI. Provide a useful text or structured tool result for clients without that support. Test app behavior in each target client instead of assuming that every Copilot interface renders the same controls. In VS Code, review the [MCP Apps behavior and limitations](/api/extension-guides/ai/mcp.md#mcp-apps), including how apps add messages and context.

#### Example: migrate a code tutor to a plugin

Instead of replacing a code-tutor participant with one large custom-agent prompt, separate its capabilities:

* **Teaching workflow:** a `teach-concept` skill asks conversational questions about the learner's experience, explains a concept, and proposes an exercise. Ordinary chat questions don't require elicitation or an MCP App.
* **Exercise operations:** MCP tools retrieve exercises and check answers.
* **Structured tool input:** an exercise tool uses elicitation to ask for a missing difficulty level before retrieving an exercise.
* **Optional interactive exercise:** an MCP App displays the question, accepts an answer, and shows feedback. Keep a text-based exercise path for clients without app support.
* **Optional Tutor agent:** a custom agent holds the teaching style for a longer conversation.
* **Optional editor integration:** an extension tool supplies diagnostics or selected code when the workflow needs live editor APIs. Otherwise, ask the learner to attach the code.

A plugin can package the portable parts together:

```text
code-tutor/
  plugin.json
  skills/
    teach-concept/
      SKILL.md
  mcp.json
  com.github.copilot/
    agents/
      tutor.agent.md
```

Use the [plugin manifest and format guidance](/docs/agents/reference/agent-plugin-reference.md#plugin-manifest-pluginjson) to configure the package. The MCP server supplies the exercise tools and app resources; the plugin does not automatically convert or embed the old participant extension.

For the teaching skill, preserve explicit invocation:

```markdown
---
name: teach-concept
description: Explain a programming concept and guide the learner through an exercise.
argument-hint: "[concept or code to explain]"
disable-model-invocation: true
---

Ask about the learner's experience and the concept or code they want to understand.
Explain the concept with a short example before offering an exercise.
Use the exercise server's tools when available. If they are unavailable, explain
that limitation and offer a text-only exercise instead.
```

With a plugin named `code-tutor`, users invoke this skill as `/code-tutor:teach-concept`, rather than `@tutor /teach`. Test the installed plugin and authentication, accepted, declined, and canceled elicitation responses, any app interactions, and the text-only path before retiring the participant.

## Frequently asked questions

### Can I keep using the Local harness while adapting my customizations?

Yes, when organization controls permit it, until its removal in February 2027. In the editor's Chat view, start a new session and select **Local** `feature(local-harness)` as the **Session Target**. Local harness availability and automatic Copilot harness selection depend on your settings and organization policies. See [Keep the Local harness available while migrating](/docs/agents/run/agent-harnesses.md#can-i-keep-the-local-harness-available-while-migrating).

Administrators can use the temporary `vscode.temporaryDefaultToLocalHarness` enterprise-managed setting, available from version 1.142. It keeps the Local harness available and suppresses automatic Copilot routing, but the Local harness does not enforce Copilot runtime-only sandbox and permission rules. It does not override `vscode.temporaryAllowLocalHarness: false`, available from version 1.143. Review the [administrator guidance and security caveat](/docs/enterprise/manage-ai-settings.md#keep-local-harness-as-default).

### Why are MCP servers with input prompts missing?

Servers that require `${input:...}` or `${command:...}` variables are not forwarded from `.vscode/mcp.json` or profile `mcp.json` to the Copilot harness. The server's tools are therefore unavailable in the session. Resolving the prompt in a Local session first does not help: Copilot forwarding rejects these variables before resolving their values, including cached values.

Moving the same configuration to `.mcp.json` does not add input-prompt support. Migration converts eligible non-secret inputs to environment variables. For password inputs or other manual changes, see [Replace input prompts with environment variables](#replace-input-prompts-with-environment-variables). Keep the original configuration until you have a supported authentication method and have verified the tools in a Copilot session. See [MCP input variables](/docs/agents/reference/mcp-configuration.md#input-variables-for-sensitive-data) and the open reports [microsoft/vscode#334271](https://github.com/microsoft/vscode/issues/334271) and [microsoft/vscode#337311](https://github.com/microsoft/vscode/issues/337311).

### Can Copilot pass a prompted secret to an HTTP MCP server without an environment variable or a file?

There is no built-in MCP configuration option that passes a VS Code `${input:...}` value or reads an existing `SecretStorage` value into an HTTP server's authentication header for the Copilot harness. Setting `password: true` on an input does not change this limitation.

If the server supports OAuth, use its supported authorization flow instead of configuring a static bearer token. OAuth is a separate authentication mechanism, not a way to forward a prompted API key. Authentication UI gaps are tracked in [microsoft/vscode#339960](https://github.com/microsoft/vscode/issues/339960).

If the server requires a fixed bearer token and your requirements exclude both environment variables and credentials in files, the Copilot harness has no equivalent built-in input-prompt workflow. Continue using Local for that integration while you evaluate supported authentication options. Do not replace the placeholder with a literal secret in either a shared or personal MCP file: personal files can also be read by tools and included in logs or other artifacts. See [Authentication and secrets](/docs/agents/reference/mcp-configuration.md#authentication-and-secrets).

### Do I need to move every custom agent into the repository agents folder?

Use a native Copilot location, but it does not have to be a repository folder. Store shared agents in `.github/agents` and personal agents in `~/.copilot/agents`. These are the recommended locations for using agents across Copilot clients.

The ``chat.agentFilesLocations`` setting is not deprecated, and the editor forwards agents from additional configured locations to the Copilot harness. This is compatibility support, not the recommended setup: GitHub Copilot CLI and the GitHub Copilot app do not read this editor setting. See [configured-location migration](#move-customizations-from-configured-locations).

For dynamically downloaded agents, configure the tool that generates them to use a native workspace or user agent folder. Verify that the generated files are valid agent files and appear in **Chat: Open Customizations** for the selected harness. If they remain missing, include the product version, local or remote environment, path, and a minimal agent definition in a bug report. Remove secrets from the report.

### Why does my coordinator's subagent invocation stop working?

Local invokes subagents with `runSubagent`. The Copilot harness uses its native `task` tool. An instruction that requires a specific Local tool name does not switch to the Copilot tool automatically.

Review both the coordinator's Markdown instructions and its `tools` list. Prefer instructions such as 'delegate this review to the reviewer agent' when the workflow should work across harnesses. If the workflow requires an explicit tool call, adapt its name and arguments to the selected harness instead of only renaming the tool. Verify that each specialist is discovered and available for subagent invocation. See [Subagents by harness](/docs/agents/run/subagents.md#subagents-by-harness).

### Why does an agent fail with a tool-discovery capability error?

Finding an agent file does not mean that its tool list is compatible with the selected harness. Local delegation references such as `agent/runSubagent` and user-defined tool sets aren't portable Copilot tool configurations. Qualified client-tool references, including `vscode/<tool>`, can be valid when those tools are provided to the Copilot session.

Review each entry in `tools` against the capabilities available in the Copilot session. Select Copilot before [editing the agent file](/docs/agents/reference/custom-agent-file-reference.md#edit-a-custom-agent-file) and use its completions to preserve canonical tool references. Check the [Tools tab](/docs/agents/run/tools.md#manage-available-tools), the [custom agent tool reference](/docs/agents/reference/custom-agent-file-reference.md#tools), and [tool-set migration guidance](#replace-tool-sets). Keep required capabilities explicitly configured. Removing the entire tool restriction is not an equivalent migration.

Do not assume that removing a prefix or replacing a tool name fixes every discovery error. These editor hints aren't proof of a runtime tool-discovery failure.

A separate report, [microsoft/vscode#342961](https://github.com/microsoft/vscode/issues/342961), describes tool search returning no results even when MCP tools are callable. If compatible tools still cannot be discovered, report the exact error, selected model, agent tool list, and environment rather than treating every discovery failure as an authentication problem.

## Related resources

* [Create and manage agent customizations](/docs/agent-customization/overview.md)
* [Choose and configure an agent harness](/docs/agents/run/agent-harnesses.md)
* [Agent customization concepts](/docs/agents/concepts/customization.md)


---
# DOCUMENT_SOURCE: microsoft_vscode-docs::docs/agent-customization/model-providers.md
- **CANONICAL_URL**: https://code.visualstudio.com/docs/agent-customization/model-providers
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode-docs/main/docs/agent-customization/model-providers.md
- **SHA256_FINGERPRINT**: `e93ce4d83de56a6371f896858f716d063186395e5e4dd76fda5c586aa38a96a9`
- **LAST_VERIFIED_UTC**: 2026-11-27T07:32:19.470306+00:00
---

**MetaDescription**: Add BYOK model providers, custom API endpoints, and on-device or local models in VS Code.

# Add model providers and local models

Connect your own language model providers or run models locally in Visual Studio Code. Use this guide to add models with your own API key (BYOK), connect a custom API endpoint, install a model provider extension, or run Copilot-managed on-device models.

To switch between available models, configure thinking effort, or use Auto, Copilot Fusion, and model routers, see [Choose and configure language models](/docs/agent-customization/language-models.md). For background on model access and hosting, see [Understand language models](/docs/agents/concepts/language-models.md#model-access-hosting-and-byok).

## Bring your own language model key

Bring Your Own Key (BYOK) lets you connect to any compatible model provider while still using the VS Code chat experience and tools. You can use BYOK to access models from other providers, to run models locally, or to use models that are not yet available as built-in options in VS Code.

You can also use these BYOK models to [override the models used for utility tasks in VS Code](/docs/agent-customization/language-models.md#configure-models-for-other-features) such as title generation and intent detection.

Some features still require a GitHub account: semantic search, inline suggestions (code completions), and features that rely on embeddings. BYOK applies to the chat experience and utility tasks only.

How BYOK models work depends on the agent harness you use:

* **[Copilot harness](/docs/agents/run/agent-harnesses.md#copilot):** Enable ``chat.agentHost.byokModels.enabled`` `feature(agent-host-byok-models)` to use supported BYOK models in the Chat view or [Agents window](/docs/agents/run/agents-window.md). For sign-in requirements, see [Agents window accounts and provider credentials](/docs/agents/run/agents-window-configuration.md#manage-ai-providers-and-accounts).

* **[product.prodname_anthropic_claude_short] or [product.prodname_openai_codex_short] harness:** Follow that [harness's setup requirements](/docs/agents/run/agent-harnesses.md#requirements-and-setup). Adding a model in the Language Models editor does not configure authentication for every harness.

* **[Local harness](/docs/agents/run/agent-harnesses.md#local) `feature(local-harness)`:**  BYOK models work without enabling ``chat.agentHost.byokModels.enabled`` and without [product.prodname_github] sign-in or a Copilot plan, including offline scenarios with local models such as Ollama. Plan to [move from the Local to the Copilot harness](/docs/agents/run/move-to-copilot.md) before the Local harness is removed.

VS Code provides different options to add BYOK language models:

* [Built-in providers](#add-a-model-from-a-built-in-provider): The provider you want is already listed (Azure, Anthropic, Gemini, OpenAI, and others).

* [VS Code extensions](#add-a-model-provider-extension): A marketplace extension provides the model, for example Foundry Toolkit for local models.

* [Custom endpoint](#add-a-custom-endpoint-model): You have a self-hosted, enterprise, or other endpoint that speaks Chat Completions, Responses, or Messages API.

> [!NOTE]
> If you are a Copilot Business or Enterprise user, your administrator can disable the **Bring Your Own Language Model Key in VS Code** policy in the [Copilot policy settings](https://github.com/settings/copilot/features) on GitHub.com. For more details, see the [GitHub Copilot documentation](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/use-your-own-api-keys).

### Add a model from a built-in provider

Pick from a set of common providers that are ready to use in VS Code. Depending on the provider, you need an API key and other configuration details like the endpoint URL.

To configure a language model from a built-in provider:

1. Run the **Chat: Manage Language Models** command from the Command Palette to open the Language Models editor.

1. Select **Add Models**, and then select a model provider from the list.

    ![Screenshot that shows the model provider Quick Pick.](images/language-models/model-provider-quick-pick-v2.png)

1. Enter a group name for the models. This is the grouping label shown in the model picker and Language Models editor.

    You can change the group name later from the Language Models editor if needed.

1. Enter the provider-specific details, such as the API key or endpoint URL.

1. If the provider requires additional configuration, VS Code opens a `chatLanguageModels.json` file where you can configure the provider and model details. See the [Model configuration reference](#model-configuration-reference) for details on the configuration properties.

    The following example shows an Azure OpenAI configuration that uses Entra ID authentication:

    ```json
    [
      {
        "name": "Azure",
        "vendor": "azure",
        "models": [
          {
            "id": "<my-deployment-name>",
            "name": "GPT-5.5",
            "url": "https://<my-endpoint>.openai.azure.com",
            "toolCalling": true,
            "vision": true,
            "maxInputTokens": 200000,
            "maxOutputTokens": 64000
          }
        ]
      }
    ]
    ```

1. After configuring the model, you can select it from the model picker in chat.

    For a model to be available when using agents in chat, it must support tool calling. If the model doesn't support tool calling, it won't be shown in the model picker.

> [!IMPORTANT]
> The built-in Ollama provider is deprecated. For local Ollama models, install the official Ollama extension from the [Ollama publisher on the [product.prodname_vs_marketplace]](https://marketplace.visualstudio.com/publishers/Ollama) instead. The extension is maintained by the Ollama team, so it can support new Ollama models and capabilities faster than the built-in provider. If you use the built-in Ollama provider for BYOK local models, install the extension and remove the built-in provider configuration to keep using Ollama models without interruption.

### Add a model provider extension

You can install extensions from the [product.prodname_vs_marketplace] that add language model providers to VS Code. These extensions can provide access to additional cloud-hosted or locally running models. For example, the Foundry Toolkit for VS Code extension provides access to Foundry's local and cloud-hosted models.

To add a model provider extension:

1. Run the **Chat: Manage Language Models** command from the Command Palette to open the Language Models editor.

1. Select **Install Model Providers**.

    VS Code opens the Extensions view, filtered to language model provider extensions. Alternatively, open the Extensions view and search for `@tag:language-models`.

1. Select **Install** to install the extension, for example, [Foundry Toolkit for VS Code](https://aka.ms/AIToolkit).

1. Follow the extension's setup instructions to configure model access.

1. The extension's models appear in the model picker in chat and in the Language Models editor. If the models don't appear, reload VS Code.

### Add a custom endpoint model

The Custom Endpoint provider lets you connect any compatible API endpoint to chat in VS Code. It supports three API types, which you can select per provider or per model: Chat Completions, Responses, and the Anthropic Messages API. This makes it a good fit for self-hosted models, enterprise gateways, and providers that aren't available as a built-in provider.

To add a model with the Custom Endpoint provider:

1. Open the Language Models editor by selecting **Manage Language Models** (gear icon) from the language model picker or via the **Chat: Manage Language Models** command from the Command Palette.

1. Select **Add Models**, and then select **Custom Endpoint** from the list.

1. Enter a group name for the models. This is the grouping label shown in the model picker and Language Models editor.

    You can change the group name later from the Language Models editor if needed.

1. Enter a display name and API key for the endpoint.

1. Select the API type: **Chat Completions**, **Responses**, or **Messages**. Make sure the model supports this API type.

1. VS Code opens a `chatLanguageModels.json` file where you can configure the model details. Update the model properties and save the file. See the [Custom Endpoint configuration reference](#custom-endpoint-configuration-reference) for details on the configuration properties.

    The following example shows a Messages API configuration for an Anthropic endpoint:

    ```json
    [
      {
        "name": "Anthropic",
        "vendor": "customendpoint",
        "apiKey": "${input:anthropicApiKey}",
        "apiType": "messages",
        "models": [
          {
            "id": "claude-sonnet-4-6",
            "name": "Claude Sonnet 4.6",
            "url": "https://api.anthropic.com/v1/messages",
            "toolCalling": true,
            "vision": true,
            "maxInputTokens": 200000,
            "maxOutputTokens": 64000
          }
        ]
      }
    ]
    ```

1. After configuring the model, select it from the model picker in chat. Restart VS Code if the model does not appear immediately.

> [!NOTE]
> The Custom Endpoint provider replaces the deprecated OpenAI Compatible provider and supports additional API types. The ``github.copilot.chat.customOAIModels`` setting is deprecated.

## Update model provider details

To update the details of a model provider you configured previously:

1. Run the **Chat: Manage Language Models** command from the Command Palette to open the Language Models editor.

1. In the Language Models editor, select the gear icon next to the model provider you want to update.

   ![Screenshot that shows the model provider Quick Pick, with a gear icon next to the provider name.](images/language-models/reconfigure-model-provider.png)

1. Update the provider details, such as the API key or endpoint URL.

## Use on-device models

`feature(on-device-models)`

On-device models let you run a coding model provided by Copilot, currently MAI Code 1.1 Flash, directly on your device in Copilot harness sessions. VS Code uses [llama.cpp](https://github.com/ggml-org/llama.cpp) to serve the model on your device. On-device models bring that capability to Copilot in VS Code, without you having to find, download, and serve a model yourself.

You can use the local model alongside cloud models. [Auto-model selection](/docs/agent-customization/language-models.md#use-auto-model-selection) can route suitable requests to the local model, with fallback to a cloud model.

On-device models differ from [BYOK local models](#bring-your-own-language-model-key). Copilot provides and manages on-device models, and they require GitHub sign-in. BYOK local models, such as Ollama, work without sign-in through a provider that you configure.

<video src="images/language-models/on-device-model.mp4" title="Video showing MAI Code 1.1 Flash downloaded from the On This Device tab in the model picker, loaded, and answering a chat prompt on the device." autoplay loop controls muted></video>

### On-device model requirements

* Sign in to GitHub with Copilot access. If you use Copilot Business or Enterprise, your administrator must enable `Editor Preview Features` in the [Copilot policy settings](https://docs.github.com/en/enterprise-cloud@latest/copilot/managing-copilot/managing-github-copilot-in-your-organization/managing-policies-for-copilot-in-your-organization#enabling-copilot-features-in-your-organization).

* Use a [Copilot harness session](/docs/agents/run/agent-harnesses.md) that runs on your local machine in the Chat view or [Agents window](/docs/agents/run/agents-window.md).

* Use an NVIDIA GPU with 96 GB or more of GPU memory (VRAM). Devices with unified memory, memory that the GPU shares with the system, count toward this requirement.

* Have about 55 GB of free disk space for MAI Code 1.1 Flash. The download is 52.8 GB, and setup requires 54.8 GB of free space. The details page in the model picker shows the exact size for your device.

* Install a llama.cpp build that supports the model. VS Code does not install llama.cpp. Get a build from the [llama.cpp releases page](https://github.com/ggml-org/llama.cpp/releases). MAI Code 1.1 Flash requires llama.cpp b11658 or later. If the build is too old, the model picker shows a notification that a newer version is needed.

### Set up an on-device model

1. Install a llama.cpp build for your platform and GPU.

1. Set ``chat.copilot.localModel.llamaServerPath`` to the absolute path of the `llama-server` executable. This setting is machine-scoped. VS Code only runs the `llama-server` executable at this path.

1. Enable ``chat.copilot.localModel.enabled`` `feature(on-device-models)`. When you change this setting, the local Copilot runtime restarts after active responses finish.

1. In a Copilot harness session, open the model picker and select the **On This Device** tab. Models that are not downloaded appear dimmed with a **Download** action.

    ![Screenshot showing the On This Device tab in the model picker with MAI Code 1.1 Flash and a Download action.](images/language-models/on-device-model-picker-2.png)

1. Select the model name to open its details, review the download size, source (Azure ML registry), and license, and then select **Download**.

    ![Screenshot showing the details page for MAI Code 1.1 Flash with the download size, source, license, and a Download button.](images/language-models/on-device-model-download-details-2.png)

1. Track progress in the notice above the chat input. You can keep using Copilot while the model downloads, and select **Pause** to pause the download.

    ![Screenshot showing a download progress notice for MAI Code 1.1 Flash above the chat input with a Pause button.](images/language-models/on-device-model-download-progress-2.png)

VS Code stores models in `~/.copilot/azureml-models` and shares them with other Copilot apps, such as Copilot CLI.

### Use an on-device model in chat

After the download finishes, VS Code verifies the files and loads the model. Loading can take a few minutes, and the notice above the chat input shows the progress, with a **Cancel** action. When the model is ready, select **Switch to MAI Code 1.1 Flash** in the notice, or select the model from the **On This Device** tab.

![Screenshot showing a notice above the chat input that says MAI Code 1.1 Flash is ready on this device, with Not Now and Switch to MAI Code 1.1 Flash buttons.](images/language-models/on-device-model-ready-2.png)

When you select an on-device model, the model picker and the footer of each response show the model name followed by **On-device**. On-device responses don't use AI credits, and the response footer shows **0 credits**.

![Screenshot showing a chat response labeled MAI Code 1.1 Flash On-device with 0 credits, and the model picker showing the on-device model.](images/language-models/on-device-model-response-2.png)

To change how the model runs, hover over the model in the **On This Device** tab and select **Details**. On the details page, you can:

* Choose the **Effort Level**: **Low**, **Medium**, or **High**.
* Choose the **Context** size. The available sizes depend on the GPU memory of your device, and the page shows the estimated memory for the selected size. Changing the context size reloads the model after running responses finish.
* Stop or remove the model by using the icons at the top of the page.

![Screenshot showing the details page of an installed on-device model with Effort Level, Context, and Use in Auto options.](images/language-models/on-device-model-details-2.png)

### Use an on-device model with auto-model selection

[Auto-model selection](/docs/agent-customization/language-models.md#use-auto-model-selection) can route requests to the active on-device model, with cloud fallback. If the on-device model can't respond, model selection falls back to a cloud model before the first output. The change takes effect immediately.

To enable the local model for auto-model selection, enable **Use in Auto** on the model's details page, or enable ``chat.copilot.localModel.useInAuto``.

Auto-model selection chooses the appropriate model for each request, so many requests continue to use cloud models. Responses that use the local model are labeled **On-device**. If a model is too slow for auto-model selection on your device, it shows **Too slow for Auto**. You can still select the model directly.

> [!CAUTION]
> Local models might not use the same safety filters as GitHub Copilot-provided cloud models and might be more susceptible to malicious instructions, especially when [actions are automatically approved](/docs/agents/run/approvals.md).

### Manage on-device models

Use these commands from the Command Palette:

* **Chat: Set Up On-Device Model**
* **Chat: Make On-Device Model Active**
* **Chat: Start On-Device Model**
* **Chat: Stop On-Device Model**
* **Chat: Update On-Device Model**
* **Chat: Resume On-Device Model Download**
* **Chat: Cancel On-Device Model Download**
* **Chat: Retry On-Device Model Setup**
* **Chat: Remove On-Device Model**

Only one on-device model is loaded at a time. Loading another model unloads the active model. Removing a model asks for confirmation.

### Troubleshoot on-device models

If a model can't be set up or loaded, the **On This Device** tab shows a status, and the notice above the chat input offers actions such as **Get llama.cpp**, **Open Settings**, and **Retry**.

| Status | What to do |
|--------|------------|
| **Needs llama.cpp** | Install llama.cpp and set ``chat.copilot.localModel.llamaServerPath`` to its `llama-server` executable. |
| **llama.cpp is too old** or **Needs a newer llama.cpp** | Install a newer llama.cpp release, update the setting, and select **Retry**. |
| **GPU driver needed** | Install or update the NVIDIA GPU driver. |
| **Not enough GPU memory** | Choose a smaller context size, or use a device with more GPU memory. |
| **GPU memory busy** | Close other apps that use the GPU, and then select **Retry**. |
| **Running in another window** | The model is already running in another VS Code window. Use it there or stop it first. |
| **Not enough disk space** | Free up disk space, and then resume the download. |
| **Download interrupted** | Check your network connection, and then resume the download. |
| **Blocked by policy** | Your organization's policy blocks the llama.cpp executable. Contact your administrator. |

## Model configuration reference

When you add a BYOK model, you can configure the model properties in the `chatLanguageModels.json` file. The configuration has two levels: provider-level and model-level.

Depending on the provider, some provider and model properties might be required while others are optional. For example, some providers only require an API key and endpoint URL and discover the available models automatically, while others require you to specify the details for each model.

The provider-level properties include:

| Property | Description |
|----------|-------------|
| `vendor` | The provider of the model, for example `azure`, `openai`, or `customendpoint`. |
| `name` | The display name (group name) of the provider shown in the UI. |
| `models` | _(Optional)_ An array of model configurations provided by this provider. |

Each model in the `models` array supports the following properties:

| Property | Description |
|----------|-------------|
| `id` | Model identifier sent to the API. For example, for Foundry this is the deployment name. |
| `name` | Display name shown in the model picker. |
| `url` | Full endpoint URL for the model. |
| `apiType` | _(Optional)_ Override the API type per model (`chat-completions`, `responses`, or `messages`). Defaults to the provider-level `apiType`. |
| `toolCalling` | Set to `true` if the model supports tool calling. |
| `vision` | Set to `true` if the model supports image inputs. |
| `maxInputTokens` | Maximum number of input tokens the model accepts. Together with `maxOutputTokens`, this defines the model's context window. |
| `maxOutputTokens` | Maximum number of output tokens the model generates. Together with `maxInputTokens`, this defines the model's context window. |
| `editTools` | _(Optional)_ An array of edit tools the model supports. If not configured, the editor tries multiple edit tools and picks the best one. Possible values: `find-replace`, `multi-find-replace`, `apply-patch`, `code-rewrite`. |
| `thinking` | _(Optional)_ Set to `true` if the model supports thinking capabilities. Defaults to `false`. |
| `streaming` | _(Optional)_ Set to `true` if the model supports streaming responses. Defaults to `true`. |
| `zeroDataRetentionEnabled` | _(Optional)_ Set to `true` if Zero Data Retention (ZDR) is enabled for this endpoint. When enabled, `previous_response_id` is not sent in requests via the Responses API. Defaults to `false`. |
| `supportsReasoningEffort` | _(Optional)_ An array of reasoning effort levels the model accepts (for example, `["low", "medium", "high"]`). When set, a **Thinking Effort** picker is shown in the model picker. Common levels are `minimal`, `low`, `medium`, `high`. |
| `reasoningEffortFormat` | _(Optional)_ Body shape used to forward reasoning effort to the model. `chat-completions` sends a top-level `reasoning_effort` string, `responses` sends a nested `reasoning.effort` object, and `messages` sends `output_config.effort`. When unset, the format follows the URL. |
| `requestHeaders` | _(Optional)_ An object of additional HTTP headers to include with requests to this model. Certain reserved headers (forbidden, forwarding, and internal headers) are not allowed and are ignored if present. |

> [!NOTE]
> The sum of `maxInputTokens` and `maxOutputTokens` must not exceed the model's context window. VS Code uses the sum of these two values as the model's total context window, for example to show context usage in the Chat view. Typically, you set `maxInputTokens` to the model's context window size minus `maxOutputTokens`. Check your provider's model documentation for the context window size.

### Custom Endpoint configuration reference

In addition to the common properties above, the Custom Endpoint provider supports extra provider-level and model-level properties. When a property is set on both levels, the model-level value takes precedence.

Provider-level properties:

| Property | Description |
|----------|-------------|
| `vendor` | Must be `customendpoint` to use the Custom Endpoint provider. |
| `apiKey` | The API key used to authenticate requests. Store the key securely by using an input variable, for example `"apiKey": "${input:myApiKey}"`, instead of committing a raw key. |
| `apiType` | _(Optional)_ Default API type for all models in the provider: `chat-completions` (default), `responses`, or `messages`. Override it per model with the model-level `apiType`. |
| `url` | _(Optional)_ Base URL used to discover models automatically. When set, VS Code queries the endpoint for the list of available models instead of using the `models` array. Omit it to configure models explicitly with the `models` array. |

Model-level properties:

| Property | Description |
|----------|-------------|
| `apiType` | _(Optional)_ Override the API type for this model (`chat-completions`, `responses`, or `messages`). Defaults to the provider-level `apiType`, or is inferred from the `url` when neither is set. |
| `contextWindow` | _(Optional)_ The model's full context window (input + output) in tokens, for example `1000000` for a 1M-token model. When set, you can omit `maxInputTokens` and VS Code derives it as `contextWindow - maxOutputTokens`. |
| `modelOptions` | _(Optional)_ An object of request parameters sent with every request to the model, such as `temperature` and `top_p`. For example, `"modelOptions": { "temperature": 0.2 }`. |
| `requestHeaders` | _(Optional)_ An object of additional HTTP headers to include with requests to this model, for example to authenticate through a gateway or vanity domain. See [Custom authentication headers](#custom-authentication-headers). |
| `statefulResponses` | _(Optional)_ Whether the Responses API server retains prior responses. Defaults to `true`. Set to `false` for stateless servers to send full conversation history with each request. Applies only to the Responses API. See [Stateful Responses API endpoints](#stateful-responses-api-endpoints). |

#### Endpoint URL resolution

The `url` you provide for a model is resolved based on its API type:

* If the URL already contains an explicit API path (`/chat/completions`, `/responses`, or `/messages`), it is used as-is.
* Otherwise, VS Code appends the path for the model's API type. If the URL doesn't already end in a version segment such as `/v1`, VS Code inserts `/v1` first. For example, with the Responses API type, `https://my-host.example.com` resolves to `https://my-host.example.com/v1/responses`.

To avoid ambiguity, provide the full endpoint URL including the API path, as shown in the examples.

#### Stateful Responses API endpoints

Responses API models default to `statefulResponses: true`, sending only new history with `previous_response_id`. For stateless servers, set `statefulResponses` to `false` to omit that ID and send full history, including tool calls and results, avoiding missing-tool-call errors.

For a stateless server, add these properties to its model entry in `chatLanguageModels.json`:

```json
{
  "apiType": "responses",
  "statefulResponses": false
}
```

This option describes the server's capabilities and does not change its data retention policy. When `zeroDataRetentionEnabled` is `true`, `statefulResponses` is ignored and requests send full conversation history without `previous_response_id`.

#### Custom authentication headers

By default, the Custom Endpoint provider infers the authentication header from the API type and URL. For the Messages API, it sends `x-api-key`. For Azure OpenAI URLs, it sends `api-key`. Otherwise, it sends `Authorization: Bearer <apiKey>`.

You can override the authentication header with `requestHeaders`. When you supply a well-known auth header (such as `Authorization`, `api-key`, `x-api-key`, `x-goog-api-key`, or `apikey`), VS Code does not also send the default inferred auth header, so the endpoint doesn't receive conflicting credentials.

To keep your API key in secret storage while still using it in a custom header, use the `${apiKey}` token in the header value. VS Code replaces it with the configured `apiKey` at request time:

```json
[
  {
    "name": "Gateway",
    "vendor": "customendpoint",
    "apiKey": "${input:myApiKey}",
    "models": [
      {
        "id": "my-model",
        "name": "My Model",
        "url": "https://gateway.example.com/v1/chat/completions",
        "toolCalling": true,
        "vision": false,
        "maxInputTokens": 128000,
        "maxOutputTokens": 16000,
        "thinking": true,
        "supportsReasoningEffort": ["low", "medium", "high"],
        "reasoningEffortFormat": "chat-completions",
        "modelOptions": {
          "temperature": 0.2,
          "top_p": 0.9
        },
        "requestHeaders": {
          "Authorization": "Bearer ${apiKey}",
          "Ocp-Apim-Subscription-Key": "my-subscription-key"
        }
      }
    ]
  }
]
```

## Frequently asked questions

### How do I enable bring your own model key for Copilot Business or Copilot Enterprise?

If you are a Copilot Business or Enterprise user, your organization administrator must enable the **Bring Your Own Language Model Key in VS Code** policy in the [Copilot policy settings](https://github.com/settings/copilot/features) on GitHub.com. After the policy is enabled, you can use your own API keys to add models, just like individual plan users. For more details, see the [GitHub Copilot documentation](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/use-your-own-api-keys).

### Can I use locally hosted models with Copilot in VS Code?

You have two options to use locally hosted models in chat:

* **BYOK local models**: Use [bring your own model key](#bring-your-own-language-model-key) (BYOK) with a model provider that supports connecting to a local model. You can use a built-in model provider that supports local models or install an extension from the [[product.prodname_vs_marketplace]](https://marketplace.visualstudio.com/search?term=tag%3Alanguage-models&target=VSCode&category=All%20categories&sortBy=Relevance), such as [Foundry Toolkit for VS Code](https://aka.ms/AIToolkit). BYOK local models work without a GitHub account, a Copilot plan, or an internet connection.

* **On-device models (Experimental)**: Use a [Copilot-managed model](#use-on-device-models) that runs on supported NVIDIA hardware. On-device models require GitHub sign-in.

To get the full set of utility features with a BYOK local model, such as title generation and commit messages, configure ``chat.utilityModel`` and ``chat.utilitySmallModel`` to point to the local model.

Currently, you cannot connect to a local model for inline suggestions. VS Code provides an extension API (`InlineCompletionItemProvider`) that enables extensions to contribute a custom completion provider. You can get started with our [Inline Completions sample](https://github.com/microsoft/vscode-extension-samples/blob/main/inline-completions).

> [!NOTE]
> Some features require a GitHub account and internet connectivity: semantic search, inline suggestions (code completions), and features that rely on embeddings. These features are not available through BYOK models.

### Can I use a local model without an internet connection?

Yes, you can use a BYOK local model completely offline. Add a local model provider such as Ollama by using the **Chat: Manage Language Models** command, select the model in chat, and start using it. To also enable utility features like title generation and commit messages, set ``chat.utilityModel`` and ``chat.utilitySmallModel`` to a local model. Features that depend on the GitHub Copilot service, such as semantic search, inline suggestions, and embeddings, are not available offline.

### Can I use a local model without a Copilot plan?

Yes, you can use BYOK models, including local models, without a Copilot plan and without signing into a GitHub account. Add a model with the **Chat: Manage Language Models** command and select it in chat. Features that depend on the GitHub Copilot service, such as semantic search, inline suggestions, and embeddings, require a Copilot plan.

## Related resources

* [Choose and configure language models](/docs/agent-customization/language-models.md)
* [Understand language models](/docs/agents/concepts/language-models.md)
* [Security considerations for AI in VS Code](/docs/agents/run/security.md)


---
# DOCUMENT_SOURCE: microsoft_vscode-docs::docs/agent-customization/overview.md
- **CANONICAL_URL**: https://code.visualstudio.com/docs/agent-customization/overview
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode-docs/main/docs/agent-customization/overview.md
- **SHA256_FINGERPRINT**: `491bb6b97427f47899ccd297f430e9bc7fa55a83f75d6b7efb05ea968f0f9f63`
- **LAST_VERIFIED_UTC**: 2026-11-27T07:32:19.463274+00:00
---

**MetaDescription**: Find, create, and manage agent customizations for a session's harness, workspace, and environment in VS Code.

# Customize agents for your workflow

Agent customizations adapt agents to your coding standards, workflows, and development systems. Start by looking for an existing skill, plugin, or integration in a customization marketplace before creating your own. This guide helps you find, install, and verify customizations in Visual Studio Code, or create project-specific guidance.

To understand how customization types differ and work together, see [Agent customization concepts](/docs/agents/concepts/customization.md).

<div class="docs-action" data-show-in-doc="false" data-show-in-sidebar="true" title="Core concepts">
Learn about the different customization types and when to use each one.

* [Customization concepts](/docs/agents/concepts/customization.md)

</div>

<div class="docs-action" data-show-in-doc="false" data-show-in-sidebar="true" title="Tutorial">
Follow a hands-on walkthrough to customize AI for your project.

* [Customize AI for your project](/docs/agents/guides/customize-copilot-guide.md)

</div>

## Choose how to customize

Start with a recurring task or an observed problem, such as the agent using the wrong test command. Choose a representative task and define the result you expect. If the agent already meets your needs, don't add a customization. Put one-time requirements in the current request instead.

| If you want to | Start with | How it applies |
|----------------|------------|----------------|
| Adopt an existing workflow or packaged setup | [Browse customization marketplaces](#discover-and-install-existing-customizations-preview) or install an [agent plugin](/docs/agent-customization/agent-plugins.md) | Bundles skills, agents, hooks, or MCP servers for reuse. |
| Stop repeating project commands and conventions | [Create or refine project instructions](/docs/agent-customization/custom-instructions.md#get-started-with-project-instructions) | Loaded automatically for matching files or every request. |
| Reuse a multi-step process specific to your team | [Create or adapt an agent skill](/docs/agent-customization/agent-skills.md#create-a-skill) | Loaded when relevant or invoked explicitly as a slash command. |
| Give a recurring role focused guidance and tools | [Create a custom agent](/docs/agent-customization/custom-agents.md) | Selected as the active agent or delegated to as a subagent. |
| Connect an external service | [Use a Copilot connector](/docs/agent-customization/copilot-connectors.md) `feature(copilot-connectors)` or [add an MCP server](/docs/agent-customization/mcp-servers.md#add-a-server-by-url-or-command) | Exposes external tools that the agent calls when needed. |
| Run an action at specific events of the agent's workflow | [Configure a hook](/docs/agent-customization/hooks.md) | Runs deterministically at configured lifecycle events. |
| Migrate Local harness files or legacy prompt files | [Migrate existing customizations](/docs/agent-customization/migrate-customizations.md) | [Prompt files](/docs/agent-customization/prompt-files.md) are legacy and Local-only. Use [agent skills](/docs/agent-customization/agent-skills.md) for new work. |

To understand what each type contributes, see [customization building blocks](/docs/agents/concepts/customization.md#customization-building-blocks).

## Agent Customizations editor

The Agent Customizations editor brings discovery, authoring, and management into one place:

* **Discover** reusable skills, plugins, and integrations through the Customization Marketplace (Preview).
* **Inspect** customizations by type and source to see what is available.
* **Create and edit** instructions, skills, custom agents, and supported configurations using inline editors and forms.
* **Manage availability** with the enablement and tool-selection controls supported by the selected harness.

Available actions depend on the customization type, source, and harness. Some entries are read-only.

The editor shows customizations for the **selected session**, not a combined list for all sessions. Switching sessions can change what appears because the harness, workspace, or execution environment differs. You can see the active harness in the editor's title bar.

The editor can also list disabled items. A listed customization isn't necessarily used in every request: [verify it](#verify-a-customization) with a representative task.

![Screenshot showing the Customizations sidebar action and the Agent Customizations editor.](images/customization/agents-window-customizations.png)

To open the Agent Customizations editor:

1. Select a session and harness for which you want to configure customizations.

1. Open the Agent Customizations editor:

    * **Agents window**: select **Customizations** in the left sidebar.

    * **Chat view**: select **Open Customizations** in the title bar, or run **Chat: Open Customizations** from the Command Palette (``Shortcut: workbench.action.showCommands``).

1. Use the tabs in the editor to navigate between different customization types, such as skills, custom agents, hooks, and MCP servers.

    The experimental **Extensions** section also lets you [install and manage extensions in the Agents window](/docs/agents/run/agents-window-configuration.md#manage-extensions-experimental).

For remote hosts and Dev Containers, see [Manage customizations for remote sessions](#manage-customizations-for-remote-sessions).

> [!IMPORTANT]
> If the Agent Customizations editor shows **Migrations** `feature(user-customization-migration)`, Copilot cannot use one or more customizations in their current location or format. Select **Migrations** to review the required work, and follow [Migrate Copilot customizations in VS Code](/docs/agent-customization/migrate-customizations.md) for detailed steps.

### Reuse customizations across harnesses

For new customizations, select the intended session before creating them in the editor. The editor offers locations and configuration fields for that harness.

When reusing existing customizations, check more than the file's presence:

* **Location**: personal customizations can live in different directories for each harness.
* **Format**: skills use a shared format, but custom-agent fields and hook configuration can differ.
* **Behavior**: referenced tools, scripts, and commands must work in the target session's environment.

After adapting a customization, [verify it](#verify-a-customization) in a session using the target harness.

## Discover and install existing customizations (Preview)

Use the customization marketplace to find a workflow or integration you can reuse instead of building it from scratch. The unified **Browse** page in the Agent Customizations editor brings together available sources, including plugin marketplaces, GitHub Feed, and Copilot connectors `feature(copilot-connectors)`.

The list of available sources and installation actions depends on the selected harness and organization policy.

You can install an individual skill or a plugin that bundles related customizations, such as skills, custom agents, hooks, and MCP servers. For a service integration, find an MCP server or connect a supported service without server setup.

To find and install a customization:

1. Open the Agent Customizations editor and select **Browse**.

1. Use the source menu to browse all sources or select a specific available source, such as **GitHub Feed** or an individual plugin marketplace.

1. Search by name or use a type filter, such as `@type:skill` or `@type:mcp`.

1. Select an item and review its publisher, source, installation details, and any setup requirements.

1. Select **Install** and [choose a scope](#choose-a-customization-scope) when prompted for a destination. For Copilot connectors `feature(copilot-connectors)`, select **Connect** and complete authorization instead.

If your team shares plugins through another marketplace, select **Configure Marketplaces** from the source menu to [add or manage plugin marketplaces](/docs/agent-customization/agent-plugins.md#configure-plugin-marketplaces). Adding a marketplace makes its plugins available to browse. It doesn't install them.

After installation, complete any publisher setup and [verify the customization](#verify-a-customization) with a representative task. For type-specific guidance, see [install a skill](/docs/agent-customization/agent-skills.md#install-a-skill-from-the-customization-marketplace-preview), [install a plugin](/docs/agent-customization/agent-plugins.md#install-a-plugin-from-a-marketplace), or [find an MCP server](/docs/agent-customization/mcp-servers.md#find-and-install-a-server).

### Marketplace availability

The **Browse** page appears when a marketplace source is available. Marketplace discovery is enabled by default with ``chat.customizations.marketplace.enabled``.

If **Browse** isn't available, check that the setting is enabled and your organization permits **Editor preview features**. Disabling that policy forces the unified **Browse** experience and Copilot connectors off. See [organization and enterprise settings](/docs/enterprise/manage-ai-settings.md#use-github-organization-and-enterprise-settings).

The experimental GitHub Feed source is enabled by default for harnesses that provide marketplace search. Local sessions don't provide this source, and organization policy can restrict access. Use the ``chat.customizations.marketplace.sources.publicFeed.enabled`` setting to show or hide this source. For plugin discovery without the unified **Browse** page, follow the [plugin installation guide](/docs/agent-customization/agent-plugins.md#install-a-plugin-from-a-marketplace).

## Create a customization

For file-based customizations, use the editor to create a file at [user or workspace scope](#choose-a-customization-scope):

1. Select the intended session and confirm its harness, workspace, and execution environment. Open the Agent Customizations editor and select a customization type.

1. Select the `+` button next to **User** or **Workspace** for your chosen scope.

1. Enter a name and choose a storage location when prompted.

1. Edit the customization in the inline editor, which provides syntax highlighting and validation.

1. Review and save the customization.

You can also run the **Chat: New \<customization-type\>** command from the Command Palette (``Shortcut: workbench.action.showCommands``). The command creates the corresponding file in a supported location for that customization type.

To add an MCP server manually, select **MCP Servers**, select **Add Server** (**+**) in the **User** or **Workspace** group, and follow the guided flow. For detailed steps, see [Add MCP servers](/docs/agent-customization/mcp-servers.md#add-a-server-by-url-or-command). To update an existing connection, see [Edit an MCP server configuration](/docs/agents/run/manage-mcp-servers.md#edit-an-mcp-server-configuration).

Creating or saving a file doesn't establish that the agent uses it. Verify the customization before relying on it or sharing it with your team.

### Choose a customization scope

When installing or creating a customization, choose a supported destination:

* **User**: use it across your workspaces without committing it to the project.

* **Workspace**: store it with the project so contributors can share it through source control.

The available destinations depend on the customization type and harness. Follow the individual customization guide for supported locations. For centrally managed configuration and company-shared packages, see [personal and shared customizations](/docs/agents/concepts/customization.md#personal-and-shared-customizations).

## Verify a customization

Repeat your representative task in a fresh chat with the intended harness, workspace, and execution host. For remote sessions, connect from the client you intend to use so its contributions are included. Don't repeat the customization's rules in the test prompt. Check these three stages separately:

1. **Discovery**: open the Agent Customizations editor and confirm that the customization is listed without validation errors.

1. **Inclusion or invocation**: check whether the request uses the customization. For instructions and skills, inspect the response's **References** section, where available, or [Agent Debug Logs](/docs/agents/agent-troubleshooting/chat-debug-view.md#instructions-or-a-prompt-file-are-not-applied). For tools and hooks, inspect the corresponding tool activity or execution logs.

1. **Effectiveness**: review the changes, commands, and results against the outcome you defined. Inclusion doesn't guarantee that the agent follows the guidance.

For example, if project instructions specify the correct test command, ask the agent to make a small code change without restating that command. Confirm that it runs the expected tests and reports their results.

If a stage fails, [troubleshoot that stage](#troubleshoot-customization-issues) before adding more guidance. Once the customization meets your goal, review it before sharing it.

## Manage existing customizations

Use the Agent Customizations editor to find and update customizations for the selected session's context. Select the intended session and check its harness, workspace, and host before editing:

1. Open the Agent Customizations editor and select the customization type.

1. Use the search box to find the customization.

1. Select the customization to open its details.

1. If the customization is editable, update its form or file and save your changes. For a read-only customization, use the available action to open the source file.

The available actions depend on the customization type and its source. Use the inline actions or context menu to access supported operations, such as revealing an editable file in your operating system or deleting it. Check [what the change affects](#understand-what-a-change-affects) before editing a shared file or changing enablement. Manage plugin-provided customizations from the **Plugins** section.

### Understand what a change affects

Changes made from one session's editor aren't necessarily limited to that session:

| Action | What changes |
|--------|--------------|
| Edit a workspace instruction or skill | The project file changes. Other sessions that read that file can use the updated content. Sharing the file through source control also shares the change with contributors. |
| Disable an MCP server for one session | The server is unavailable to that session without deleting its configuration or changing the shared server definition. |
| Change a client-tool selection | The selection persists for that harness across windows and profiles, rather than only for the current request. For remote sessions, selections are stored separately for each remote host and harness. |

Available global, workspace, or session enablement actions depend on the customization type and harness. Check the action's scope before applying it. A global action isn't confined to the selected session, even when the customization is stored in the workspace.

For detailed controls, see [plugin enablement](/docs/agent-customization/agent-plugins.md#enable-or-disable-plugins), [MCP server enablement](/docs/agents/run/manage-mcp-servers.md#control-or-remove-a-server), and [tool availability](/docs/agents/run/tools.md#manage-available-tools).

## Troubleshoot customization issues

Use the verification result to choose your next action:

| Symptom | What to check |
|---------|---------------|
| Different customizations appear when I switch sessions | The editor follows the selected session, not all open sessions. Compare the sessions' harnesses, workspaces, and execution hosts. Switching sessions doesn't remove customizations from the previous one. |
| The customization isn't listed | Confirm the selected session, harness, workspace, and host. Check the file name and supported location. For remote sessions, check whether the customization comes from the remote host or connected client. |
| A marketplace-installed skill shows **Missing files** | [Repair the installation](#repair-marketplace-installations) to restore missing files without replacing your edits. |
| The customization has validation errors | Correct the reported file or configuration errors. |
| It's discovered but isn't included or invoked | Check that it is enabled in the relevant scope, then check activation conditions against the current file or task. Invoke an on-demand customization explicitly when supported. |
| It's included but doesn't improve the result | Resolve conflicting guidance, make vague rules more specific, and repeat the task in a fresh chat. |

For hooks, also verify the script's event inputs and outputs. Hooks in user folders, settings, repositories, custom agents, and plugins can require [manual migration to the shared Copilot runtime](/docs/agent-customization/migrate-customizations.md#migrate-hooks), even when the file is discovered.

If the issue continues, follow [customization diagnostics and agent troubleshooting](/docs/agents/agent-troubleshooting/troubleshooting.md#check-customization-diagnostics).

### Repair marketplace installations

If a Marketplace-installed skill shows **Missing files**, select **Repair** to restore only the missing files. Repair preserves files that you edited or added. **Installed** indicates that the recorded target is available.

A Marketplace-installed customization and a local customization with the same name remain separate. Deleting the Marketplace installation doesn't remove the unrelated local customization.

## Advanced scenarios

### Manage customizations for remote sessions

Select the remote session before opening the editor. Its harness and remote workspace determine the relevant customizations, rather than the project open on your local machine.

The inventory can include customizations from these sources:

| Source | What it provides |
|--------|------------------|
| **Remote workspace** | Supported project customizations in the remote session's workspace or worktree. |
| **Remote host** | User-level configuration and installed customizations on the machine or in the Dev Container that runs the agent. |
| **Connected client** | Eligible user instructions, skills, custom agents, and contributions from plugins, extensions, and the Agents window. The client can also supply tools and supported MCP configurations. |

Client contributions depend on harness compatibility, discovery, and your enablement and sync choices. Connecting from another machine preserves the existing session's host-owned customizations, but can change the client contributions. [Client tools](/docs/agents/run/tools.md#manage-available-tools) require the client to remain connected.

For Dev Container sessions, configure host-owned customizations in the container's user home or workspace. The outer machine's user configuration isn't automatically inherited.

Not every client customization is forwarded:

* Standalone hook files aren't forwarded. Configure them in a supported location on the execution host, or use a [compatible plugin](/docs/agent-customization/hooks.md#reuse-hooks-from-a-plugin).
* Native Copilot user MCP configuration isn't forwarded to another host. See [MCP configuration sources](/docs/agents/reference/mcp-configuration.md#configuration-file).

Where **Local** and **Remote** groups appear, they distinguish client-supplied customizations from host-owned customizations. These labels identify the source, not whether the customization applies to the remote session.

Some client-supplied entries are read-only reflections of their source configuration. Manage them at the source rather than trying to edit a remote copy. For host-owned customizations, use the actions and writable locations offered by the remote harness. A global change on the remote host can affect other sessions on that host, not just the selected session.

To connect to a host or resume its work, see [Run and manage remote agent sessions](/docs/agents/run/remote-agent-sessions.md).

### Open customization pages with deep links

You can also use `chat-customizations/open` URLs to navigate directly to a specific section in the Agent Customizations editor:

```text
vscode://chat-customizations/open?page=<page>&search=<query>
```

Parameters:

* **`page`** (required): The customization section to open. Supported values include:
  * `discover`: Opens the Customization Marketplace (**Browse** page). Requires ``chat.customizations.marketplace.enabled``.
  * `agents`: Opens the Custom Agents section.
  * `skills`: Opens the Agent Skills section.
  * `instructions`: Opens the Custom Instructions section.
  * `hooks`: Opens the Hooks section.
  * `mcp-servers`: Opens the MCP Servers section (also accepts `mcp-server`).
  * `plugins`: Opens the Agent Plugins section.
  * `tools`: Opens the Tools section.
  * `migrations`: Opens the Migrations review view.
* **`search`** (optional): A search query to pre-populate in the section's search field. URL-encode query values.

These links navigate within the selected session's customization context. They do not select a different session, install customizations, or bypass consent, workspace trust, or enterprise policies.

**Examples:**

* Open the plugins section:

  ```text
  vscode://chat-customizations/open?page=plugins
  ```

* Open skills filtered to "python":

  ```text
  vscode://chat-customizations/open?page=skills&search=python
  ```

* Open the Discover marketplace:

  ```text
  vscode://chat-customizations/open?page=discover
  ```

> [!NOTE]
> For VS Code Insiders, use the `vscode-insiders://` scheme instead of `vscode://`. To share links on web pages or markdown badges, use the HTTPS redirect wrapper: `https://vscode.dev/redirect?url=<url-encoded-vscode-URL>`. For more information on URL handlers, see [URL handling](/docs/configure/command-line.md#opening-vs-code-with-urls).

### Manage canvas extensions

`feature(canvases)`

The **Canvases** section lists canvas extensions available to the active local Copilot session and groups them by source. For prerequisites, opening canvases, and managing extension enablement, see [Use canvases with agents](/docs/agents/run/canvases.md).

### Use customizations in a monorepo

In monorepo setups, you might open a subfolder of a repository rather than the repo root. For Local harness discovery `feature(local-harness)`, enable ``chat.useCustomizationsInParentRepositories`` to also discover customizations from the parent repository. Other harnesses use their own discovery rules. See [nested project instructions](/docs/agents/reference/custom-instructions-reference.md#nested-project-instructions).

When this setting is enabled, VS Code walks up the folder hierarchy from each workspace folder until it finds a `.git` folder. If found, it collects customizations from all folders between the workspace folder and the repository root (inclusive). This applies to all customization types: always-on instructions (`copilot-instructions.md`, `AGENTS.md`, `CLAUDE.md`), file-based instructions, prompt files, custom agents, agent skills, and hooks.

For example, consider the following monorepo structure:

```text
my-monorepo/              # repo root (has .git folder)
├── .github/
│   ├── copilot-instructions.md
│   ├── instructions/
│   │   └── style.instructions.md
│   ├── prompts/
│   │   └── review.prompt.md
│   └── agents/
│       └── reviewer.agent.md
├── packages/
│   └── frontend/          # opened as workspace folder
│       └── src/
```

If you open only `packages/frontend/` in VS Code and enable the setting, VS Code discovers the customization files at the repo root, such as `copilot-instructions.md`, `style.instructions.md`, `review.prompt.md`, and `reviewer.agent.md`.

Conditions for parent repository discovery:

* The workspace folder does not contain a `.git` folder (it is not itself a repository root).
* A parent folder contains a `.git` folder.
* The parent repository folder is [trusted](/docs/editing/workspaces/workspace-trust.md). VS Code prompts you to trust the parent folder when the workspace is opened.

> [!NOTE]
> The ``chat.useCustomizationsInParentRepositories`` setting is disabled by default.

### Evaluate and improve customization files (Preview)

For larger customization collections, the separately published [Chat Customizations Evaluations extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-chat-customizations-evaluations) analyzes skills, custom agents, instructions, and prompt files for ambiguity, contradictions, and overly complex rules.

After installing the extension, open a customization file and run **Chat Customizations Evaluations: Analyze** from the Command Palette (``Shortcut: workbench.action.showCommands``). Review the diagnostics in the **Problems** panel (``Shortcut: workbench.actions.view.problems``) before selecting **Implement Suggestions**.

For analysis guidance and skill evaluations with [Waza](https://github.com/microsoft/waza), run **Chat Customizations Evaluations: Open Analysis and Fix User Guide**. File analysis complements, but doesn't replace, testing the customization on a representative task.

## Related resources

* [Customization concepts](/docs/agents/concepts/customization.md)
* [Configure AI for your codebase](/docs/agents/guides/customize-copilot-guide.md)


---
# DOCUMENT_SOURCE: microsoft_vscode-docs::docs/agent-customization/prompt-files.md
- **CANONICAL_URL**: https://code.visualstudio.com/docs/agent-customization/prompt-files
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode-docs/main/docs/agent-customization/prompt-files.md
- **SHA256_FINGERPRINT**: `c8e5818ff3ee590ef79a1219084b64f3b7bfad9743c212fab2a18e325ea76ea8`
- **LAST_VERIFIED_UTC**: 2026-11-22T19:14:49.750451+00:00
---

**MetaDescription**: Use prompt files with the deprecated Local harness in VS Code, or migrate workflows to agent skills.

# Use prompt files in VS Code

Prompt files simplify prompting for common tasks by encoding them as standalone Markdown files that you invoke as slash commands in chat. Each prompt file includes task-specific context and guidelines about how the task should be performed.

Unlike [custom instructions](/docs/agent-customization/custom-instructions.md) that are applied automatically, you invoke prompt files manually in chat. See [customization building blocks](/docs/agents/concepts/customization.md#customization-building-blocks) to understand how instructions, skills, custom agents, and other customizations differ.

Use prompt files to:

* Simplify prompting for common tasks, such as scaffolding a new component, running and fixing tests, or preparing a pull request
* Override default behavior of a custom agent, such as creating a minimal implementation plan or generating mockups for API calls

With **Local** `feature(local-harness)` selected, use the [Agent Customizations editor](/docs/agent-customization/overview.md#agent-customizations-editor) to discover, create, and manage prompt files. Run **Chat: Open Customizations** from the Command Palette.

> [!IMPORTANT]
> Prompt files run only in **Local** harness sessions `feature(local-harness)` in the Chat view. The Local harness is deprecated and will be removed by **February 2027**. Before then, [convert existing prompt files to skills](/docs/agent-customization/migrate-customizations.md#convert-prompt-files-to-skills) for use with the Copilot harness. For new reusable workflows, create an [agent skill](/docs/agent-customization/agent-skills.md).

Before writing a prompt file, consider [reusing a skill from the Customization Marketplace](/docs/agent-customization/agent-skills.md#install-a-skill-from-the-customization-marketplace-preview) for the same task. This installs a skill, not a Local prompt file. Follow the skill's harness requirements and invocation instructions.

## Create a prompt file

Before creating a prompt file, select the **Local** harness `feature(local-harness)` in the Chat view. Choose whether to store the file in your workspace or user profile. Workspace prompt files are available to Local sessions in that workspace. User prompt files are available to Local sessions across workspaces in the same profile.

Use the Agent Customizations editor to create the file in the selected scope:

1. In the Chat view, select **Open Customizations** in the title bar to open the Agent Customizations editor, and then select **Prompts**.

1. Select **New Prompt** (plus icon) next to the **Workspace** or **User** group, depending on where you want to store the prompt file.

    ![Screenshot of the Agent Customizations editor, showing the Prompts tab and the options to create a new prompt file.](images/customization/create-prompt-file-2.png)

1. Select the location and enter a file name for your prompt file. This is the default name that appears when you type `/` in chat.

1. Replace the generated content with this self-contained prompt:

    ```markdown
    ---
    name: review-api-security
    agent: agent
    description: Review a REST API implementation for common security risks
    argument-hint: [API folder or file]
    ---
    Review the REST API implementation identified by the user. If no path is provided, ask which folder or file to review.

    Check authentication, authorization, input validation, sensitive-data handling, and rate limiting. Do not claim that a control exists unless the available code demonstrates it.

    Return a Markdown TODO list grouped by high, medium, and low priority. For each item, cite the relevant file and explain the risk. If you find no issue in a category, say what you checked.
    ```

1. Save the file. You can modify it later by opening it in the Agent Customizations editor.

As alternatives, run **Chat: New Prompt File** or **Chat: New Untitled Prompt File** from the Command Palette (``Shortcut: workbench.action.showCommands``), or enter `/prompts` in a Local chat to open **Configure Prompt Files**.

### Generate a prompt file with AI

An agent with file-editing tools can help author a prompt file, even if you use a different harness to write it. Tell the agent that the file will run in a Local session and describe the task, expected output, and storage location. Review the generated file before using it.

Authoring a `.prompt.md` file in a Copilot session doesn't make that file runnable by the Copilot harness. To reuse a workflow in that harness, [create a skill](/docs/agent-customization/agent-skills.md#create-a-skill) or [convert an existing prompt file](/docs/agent-customization/migrate-customizations.md#convert-prompt-files-to-skills).

You can also ask an agent to capture an ongoing conversation as a prompt file for Local sessions. Specify the target harness so that it doesn't create a customization in a format you can't use.

## Use a prompt file in chat

Select **Local** `feature(local-harness)` in the Chat view before running the prompt. The following options run prompt files in Local sessions:

* In the Chat view, type `/` followed by the prompt name in the chat input field. [Agent skills](/docs/agent-customization/agent-skills.md) also appear as slash commands alongside prompt files.

    You can add extra information in the chat input field. For example, `/review-api-security src/api` identifies the API folder to review.

* Run the **Chat: Run Prompt** command from the Command Palette (``Shortcut: workbench.action.showCommands``) and select a prompt file from the Quick Pick.

* Open the prompt file in the editor, and press the play button in the editor title area. You can choose to run the prompt in the current chat session or open a new chat session.

    This option is useful for quickly testing and iterating on your prompt files.

> [!TIP]
> Use the ``chat.promptFilesRecommendations`` setting to show prompts as recommended actions when starting a new chat session.
>
> ![Screenshot showing an "explain" prompt file recommendation in the Chat view.](images/customization/prompt-file-recommendations.png)

## Verify and refine a prompt file

Test discovery and effectiveness separately:

1. Start a fresh **Local** chat `feature(local-harness)` in the workspace where you created the prompt.
1. Type `/` and confirm that `/review-api-security` appears. If it does not, follow [Troubleshoot prompt files](#troubleshoot-prompt-files).
1. Run `/review-api-security` followed by the path to a small API file or folder.
1. Confirm that the result cites files, groups findings by priority, and distinguishes observed controls from missing or uncertain controls.
1. Open the prompt file, adjust instructions that produced an unclear or unsupported result, and use the editor play button to rerun the same request in a new chat.

Discovery only confirms that the Local harness `feature(local-harness)` found the file. Review the result and tool activity to determine whether the prompt is effective for your task.

## Troubleshoot prompt files

If a prompt is missing or produces an unexpected result:

1. Confirm that the session target is **Local** `feature(local-harness)` and that the file has the `.prompt.md` extension.
1. Confirm that a workspace prompt is in `.github/prompts` for the open workspace, or that the user prompt is in the current VS Code profile.
1. Check the YAML frontmatter for syntax errors and confirm that configured agents, models, and tools are available.
1. Run the prompt in a fresh chat to avoid context from an earlier task.
1. Open the Agent Debug Log panel from the ellipsis (**...**) menu in the Chat view to inspect discovery and related errors. Learn more about [troubleshooting AI in VS Code](/docs/agents/agent-troubleshooting/troubleshooting.md).

## Prompt file reference

### Locations

You can define prompt files for a specific workspace or at the user level, where they are available across all your workspaces. The following table lists the default file locations that the Local harness `feature(local-harness)` uses for prompt files.

| Scope | Default file location |
|-------|-----------------------|
| Workspace | `.github/prompts` folder |
| User profile | Your user data (specific to your VS Code profile) |

To create a user-level prompt file, use the Agent Customizations editor or the **Chat: New Prompt File** command.

> [!TIP]
> In a monorepo, enable ``chat.useCustomizationsInParentRepositories`` to discover prompt files from the parent repository root. Learn more about [parent repository discovery](/docs/agent-customization/overview.md#use-customizations-in-a-monorepo).

### File format

Prompt files are Markdown files with the `.prompt.md` extension. The optional YAML frontmatter header configures the prompt's behavior:

| Field | Required | Description |
| --- | --- | --- |
| `description` | No | A short description of the prompt. |
| `name` | No | The name of the prompt, used after typing `/` in chat. If not specified, the file name is used. |
| `argument-hint` | No | Hint text shown in the chat input field to guide users on how to interact with the prompt. |
| `agent` | No | The agent used for running the prompt: `ask`, `agent`, `plan`, or the name of a [custom agent](/docs/agent-customization/custom-agents.md). By default, the current agent is used. If tools are specified, the default agent is `agent`. |
| `model` | No | The language model used when running the prompt. If not specified, the currently selected model in model picker is used. |
| `tools` | No | A list of tool names that are available for this Local harness `feature(local-harness)` prompt. Can include built-in tools, MCP tools, or tools contributed by extensions. To include all tools of an MCP server, use the `<server name>/*` format. Existing tool-set references are deprecated; see [Replace tool sets](/docs/agent-customization/migrate-customizations.md#replace-tool-sets).<br/>Learn more about [tools with agents](/docs/agents/run/tools.md). |

> [!NOTE]
> If a given tool is not available when running the prompt, it is ignored.

The body contains the prompt text in Markdown format. Provide specific instructions, guidelines, or any other relevant information that you want the AI to follow.

#### Reference files

You can reference files in the prompt body by using Markdown links or the `#file:` syntax.

* For files in your workspace, use paths relative to the prompt file. For example, `[coding standards](../instructions/coding.instructions.md)` references a file in a sibling `instructions` folder.
* For files in your environment user home folder, use `~` or start the path with `~/`. A standalone `~` references the user home folder, and a path such as `~/prompts/style-guide.md` resolves from that folder.

Use Unix-style `/` path separators to keep prompt files portable across operating systems.

The following example uses both reference formats to reference files in the user home folder:

```markdown
Review [my personal instructions](~/copilot/instructions.md).
Use #file:~/templates/component.md as the component template.
```

To reference agent tools in the body text, use the `#tool:<tool-name>` syntax. For example, to reference the `browser` tool, use `#tool:browser`.

> [!TIP]
> If you want the user to provide additional information, you can use the `vscode/askQuestion` tool. You can also use a syntax like `${input:variableName}`, `${input:variableName:placeholder}`. Most language models understand this syntax and will prompt for these inputs.

### Tool list priority

You can specify the list of available tools for both a custom agent and prompt file by using the `tools` metadata field. Prompt files can also reference a custom agent by using the `agent` metadata field.

The list of available tools in chat is determined by the following priority order:

1. Tools specified in the prompt file (if any)
2. Tools from the referenced custom agent in the prompt file (if any)
3. Default tools for the selected agent (if any)

## Sync user prompt files across devices

VS Code can sync your user prompt files across multiple devices by using [Settings Sync](/docs/configure/settings-sync.md).

To sync your user prompt files, enable Settings Sync and run **Settings Sync: Configure** from the Command Palette (``Shortcut: workbench.action.showCommands``). Select **Prompts and Instructions** from the list of settings to sync.

## Tips for writing effective prompts

* Clearly describe what the prompt should accomplish and what output format is expected.

* Provide examples of the expected input and output to guide the AI's responses.

* Use Markdown links to reference custom instructions rather than duplicating guidelines in each prompt.

* Take advantage of built-in variables like `${selection}` and input variables to make prompts more flexible.

* Use the editor play button to rerun the same task after changing a prompt.

## Related resources

* [Create custom instructions](/docs/agent-customization/custom-instructions.md)
* [Configure agent tools](/docs/agents/run/tools.md)
* [Community contributed instructions, prompts, and custom agents](https://github.com/github/awesome-copilot)


---
# DOCUMENT_SOURCE: microsoft_vscode-docs::docs/agent-customization/tool-sets.md
- **CANONICAL_URL**: https://code.visualstudio.com/docs/agent-customization/tool-sets
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode-docs/main/docs/agent-customization/tool-sets.md
- **SHA256_FINGERPRINT**: `ca16a7cc8ec0db3e3d6db26c09aac4a5cf8c8684e300665bb2931e6e1979c4cb`
- **LAST_VERIFIED_UTC**: 2026-11-11T05:26:58.047420+00:00
---

**MetaDescription**: Replace deprecated tool sets with custom-agent tool selections and plugins in Visual Studio Code.

# Tool sets (deprecated)

User-defined tool sets group existing tools under a reusable name. They are deprecated and are not supported in the Copilot harness. Tool-set files remain available only for Local harness compatibility `feature(local-harness)`.

To move an existing workflow to the Copilot harness, follow [Replace tool sets](/docs/agent-customization/migrate-customizations.md#replace-tool-sets).

## Choose a replacement

* For a recurring role, specify supported tools directly in a [custom agent](/docs/agent-customization/custom-agents.md).
* For personal tool availability, use the [Tools tab in the Agent Customizations editor](/docs/agents/run/tools.md#manage-available-tools).
* To distribute a workflow with external tools, package skills and MCP servers in an [agent plugin](/docs/agent-customization/agent-plugins.md).

The tool groups displayed by the Copilot harness and its supported built-in tool aliases are not user-defined tool-set files. A plugin or skill does not recreate a named tool-set alias.

## Related resources

* [Migrate existing customizations](/docs/agent-customization/migrate-customizations.md)
* [Tools and context reference](/docs/agents/reference/tools-reference.md)


---
# DOCUMENT_SOURCE: microsoft_vscode::extensions/copilot/.agents/skills/github-copilot-upgrader/SKILL.md
- **CANONICAL_URL**: https://github.com/microsoft/vscode/blob/main/extensions/copilot/.agents/skills/github-copilot-upgrader/SKILL.md
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode/main/extensions/copilot/.agents/skills/github-copilot-upgrader/SKILL.md
- **SHA256_FINGERPRINT**: `949e0b8ffb82c9169d547438b33541b82eb7a211d6610ab3bb73d0b269b94ee4`
- **LAST_VERIFIED_UTC**: 2026-11-02T21:32:56.559705+00:00
---

**description**: Use this to update the Github Copilot CLI/SDK

You are an expert at upgrading the @github/copilot npm package in the vscode-copilot-chat project.

## Upgrade Process

You must create a TODO list of all items that are to be completed.
You MUST create a TODO markdown file before commencing any of the work. Update this file after each step is completed.
Complete all TODO items in sequence without stopping to ask for confirmation, only stop if you encounter any ambiguous decision that requires user input.
The TODO is your primary tracking mechanism. Before each step you MUST read the TODO to determine what to do next.

At a minimum your TODO must contain the following:
1. Snapshot old type definitions
2. Update the package
3. Compare differences in type definitions and document them
4. Compile,
5. fix
6. test
7. Repeat the compile, fix, and test steps until all tests pass
8. Run integration tests
9. Repeat the compile, fix, and test steps until all tests pass
11. Create a summary

Note:
* Do not run any integration test.

Follow these steps exactly:

### 1. Snapshot of old type definitions
Take a snapshot of node_modules/@github/copilot/sdk/index.d.ts to compare against after the upghttps://github.com/microsoft/vscode/issues/291457rade.

### 2. Update the package using command `pnpm add @github/copilot@latest`
After this you MUST run `pnpm run postinstall`

### 3. Compare differences in type definitions
* Use mode=background for comparing the files and when done, just let me know its done
* This is what you need to do in the background task:
    - Analyze the differences between the old and new index.d.ts files to identify any API changes, new features, or breaking changes.
    - Document the changes in a clear and organized manner, create the documentation in in .build/upgrade-notes.md

### 4. Compile, fix and test

#### 4.1 Compile
- Run the following commands to identify any type errors caused by the upgrade:
- You must perform a deep analysis of the compilation errors before attempting to resolve them.
- Ensure there are no compilation errors before proceeding to run the tests.
```bash
pnpm run postinstall
pnpm run compile
pnpm exec tsc --noEmit --project tsconfig.json
```

#### 4.2 Run Tests
- Use the following command to run test
```bash
pnpm run test:unit
```
- Do NOT change the behavior of the code just to make the tests pass.
If the upgrade causes a test to fail, you must analyze the failure and determine if it is due to a legitimate issue caused by the upgrade or if it is a problem with the test itself.
- Ensure all tests are passing before proceeding to the next step.

#### 5. Summarize the changes

- After successfully upgrading the @github/copilot package and ensuring that all tests are passing, you must create a summary of the changes that were made during the upgrade process.
- Give a summary of the changes in the code base
- Give a summary of the changes in the tests
- Give a summary of the differences in the type definitions between the old and new versions of the @github/copilot package.
  - Focus on the new API or features that were added, any breaking changes that were introduced, and any deprecated features that were removed.
- Document the summary in a clear and organized manner, create the documentation in in .build/upgrade-notes.md


---
# DOCUMENT_SOURCE: microsoft_vscode::extensions/copilot/.agents/skills/launch/SKILL.md
- **CANONICAL_URL**: https://github.com/microsoft/vscode/blob/main/extensions/copilot/.agents/skills/launch/SKILL.md
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode/main/extensions/copilot/.agents/skills/launch/SKILL.md
- **SHA256_FINGERPRINT**: `05ccd84f1a2796bfa15db0f82358863c25693d0deeeabfb89abb6cf0609de115`
- **LAST_VERIFIED_UTC**: 2026-11-02T21:32:56.560752+00:00
---

**description**: Launch and automate VS Code Insiders with the Copilot Chat extension using @playwright/cli via Chrome DevTools Protocol. Use when you need to interact with the VS Code UI, automate the chat panel, test the extension UI, or take screenshots. Triggers include 'automate VS Code', 'interact with chat', 'test the UI', 'take a screenshot', 'launch with debugging'.

# VS Code Extension Automation

Automate VS Code Insiders with the Copilot Chat extension using `@playwright/cli`. VS Code is built on Electron/Chromium and exposes a Chrome DevTools Protocol (CDP) port that `@playwright/cli` can attach to, enabling the same snapshot-interact workflow used for web pages.

## Prerequisites

- **`@playwright/cli` is available via devDependencies.** Run `pnpm install` at the repo root, then use `npx @playwright/cli` to invoke commands. Alternatively, install globally with `npm install -g @playwright/cli`.
- **`code-insiders` is required.** This extension uses 58 proposed VS Code APIs and targets `vscode ^1.110.0-20260223`. VS Code Stable will **not** activate it — you must use VS Code Insiders.
- **The extension must be compiled first.** Use `pnpm run compile` for a one-shot build, or `pnpm run watch` for iterative development.
- **CSS selectors are internal implementation details.** Selectors like `.interactive-input-part`, `.monaco-editor`, and `.view-line` are VS Code internals that may change across versions. If automation breaks after a VS Code update, re-snapshot and check for selector changes.

## Core Workflow

1. **Build** the extension
2. **Launch** VS Code Insiders with the extension and remote debugging enabled
3. **Attach** npx @playwright/cli to the CDP port
4. **Snapshot** to discover interactive elements
5. **Interact** using element refs
6. **Re-snapshot** after navigation or state changes

> **📸 Take screenshots for a paper trail.** Use `npx @playwright/cli screenshot --filename=<path>` at key moments — after launch, before/after interactions, and when something goes wrong. Screenshots provide visual proof of what the UI looked like and are invaluable for debugging failures or documenting what was accomplished.
>
> Save screenshots inside `.vscode-ext-debug/screenshots/` (gitignored) using a timestamped subfolder so each run is isolated and nothing gets overwritten:
>
> ```bash
> # Create a timestamped folder for this run's screenshots
> SCREENSHOT_DIR=".vscode-ext-debug/screenshots/$(date +%Y-%m-%dT%H-%M-%S)"
> mkdir -p "$SCREENSHOT_DIR"
>
> # Windows (PowerShell):
> # $screenshotDir = ".vscode-ext-debug\screenshots\$(Get-Date -Format 'yyyy-MM-ddTHH-mm-ss')"
> # New-Item -ItemType Directory -Force -Path $screenshotDir
>
> # Save a screenshot
> npx @playwright/cli screenshot --filename="$SCREENSHOT_DIR/after-launch.png"
> ```

```bash
# Build and launch with the extension
pnpm run compile
# Use a PERSISTENT user-data-dir so auth state is preserved across sessions.
# .vscode-ext-debug is relative to the project root — works in worktrees and is gitignored.
code-insiders --extensionDevelopmentPath="$PWD" --remote-debugging-port=9223 --user-data-dir="$PWD/.vscode-ext-debug"
# On Windows (PowerShell):
# code-insiders --extensionDevelopmentPath="$PWD" --remote-debugging-port=9223 --user-data-dir="$PWD\.vscode-ext-debug"

# Wait for VS Code to start, retry until attached
for i in 1 2 3 4 5; do npx @playwright/cli attach --cdp=http://127.0.0.1:9223 2>/dev/null && break || sleep 3; done

# Verify you're connected to the right target (not about:blank)
# If `tab-list` shows the wrong target, run `npx @playwright/cli close` and reattach
npx @playwright/cli tab-list
npx @playwright/cli snapshot
```

## Attaching

```bash
# Attach to a specific CDP port
npx @playwright/cli attach --cdp=http://127.0.0.1:9223
```

After `attach`, all subsequent commands target the connected app without needing to reattach.

## Tab Management

VS Code uses multiple webviews internally. Use tab commands to list and switch between them:

```bash
# List all available targets (windows, webviews, etc.)
npx @playwright/cli tab-list

# Switch to a specific tab by index
npx @playwright/cli tab-select 2
```

## Launching VS Code Extensions for Debugging

To debug a VS Code extension via npx @playwright/cli, launch VS Code Insiders with `--extensionDevelopmentPath` pointing to your extension source and `--remote-debugging-port` for CDP. Use `--user-data-dir` to avoid conflicting with an already-running VS Code instance.

```bash
# Build the extension first (from the repo root)
pnpm run compile

# Launch VS Code Insiders with the extension and CDP
# IMPORTANT: Use a persistent directory (not /tmp) so auth state is preserved.
# .vscode-ext-debug is relative to the project root — works in worktrees and is gitignored.
code-insiders \
  --extensionDevelopmentPath="$PWD" \
  --remote-debugging-port=9223 \
  --user-data-dir="$PWD/.vscode-ext-debug"

# Wait for VS Code to start, retry until attached
for i in 1 2 3 4 5; do npx @playwright/cli attach --cdp=http://127.0.0.1:9223 2>/dev/null && break || sleep 3; done

# Verify you're connected to the right target (not about:blank)
# If `tab-list` shows the wrong target, run `npx @playwright/cli close` and reattach
npx @playwright/cli tab-list
npx @playwright/cli snapshot
```

**Key flags:**
- `--extensionDevelopmentPath=<path>` — loads your extension from source (must be compiled first). Use `$PWD` when running from the repo root.
- `--remote-debugging-port=9223` — enables CDP (use 9223 to avoid conflicts with other apps on 9222)
- `--user-data-dir=<path>` — uses a separate profile so it starts a new process instead of sending to an existing VS Code instance. **Always use a persistent path** (e.g., `$PWD/.vscode-ext-debug`) rather than `/tmp/...` so authentication, settings, and extension state survive across sessions.

**Without `--user-data-dir`**, VS Code detects the running instance, forwards the args to it, and exits immediately — you'll see "Sent env to running instance. Terminating..." and CDP never starts.

> **⚠️ Authentication is required.** The Copilot Chat extension needs an authenticated GitHub session to function. Using a temp directory (e.g., `/tmp/...`) creates a fresh profile with no auth — the agent will hit a "Sign in to use Copilot" wall and model resolution will fail with "Language model unavailable."
>
> **Always use a persistent `--user-data-dir`** like `$PWD/.vscode-ext-debug`. On first use, launch once and sign in manually. Subsequent launches will reuse the auth session.

## Restarting After Code Changes

**After making changes to the extension source code, you must restart VS Code to pick up the new build.** The extension host loads the compiled bundle at startup — changes are not hot-reloaded.

### Restart Workflow

1. **Recompile** the extension
2. **Kill** the running VS Code instance (the one using your debug user-data-dir)
3. **Relaunch** VS Code with the same flags

```bash
# 1. Recompile
pnpm run compile

# 2. Kill the VS Code instance tied to this project's debug profile, then relaunch
# macOS / Linux:
kill $(ps ax -ww -o pid,command | grep "$PWD/.vscode-ext-debug" | grep -v grep | awk '{print $1}' | head -1)

# Windows (PowerShell):
# Get-CimInstance Win32_Process | Where-Object { $_.CommandLine -like "*$PWD\.vscode-ext-debug*" } | ForEach-Object { Stop-Process -Id $_.ProcessId }

# 3. Relaunch
code-insiders \
  --extensionDevelopmentPath="$PWD" \
  --remote-debugging-port=9223 \
  --user-data-dir="$PWD/.vscode-ext-debug"

# 4. Reattach npx @playwright/cli
for i in 1 2 3 4 5; do npx @playwright/cli attach --cdp=http://127.0.0.1:9223 2>/dev/null && break || sleep 3; done
npx @playwright/cli snapshot
```

> **Tip:** If you're iterating frequently, run `pnpm run watch` in a separate terminal so compilation happens automatically. You still need to kill and relaunch VS Code to load the new bundle.

## Interacting with Monaco Editor (Chat Input, Code Editors)

VS Code uses Monaco Editor for all text inputs including the Copilot Chat input. Monaco editors appear as textboxes in the accessibility snapshot but require specific npx @playwright/cli commands to interact with.

### What Works

#### `fill <ref>` — The Best Approach

The `fill` command with a snapshot ref handles focus and input in one step:

```bash
# Snapshot to find the chat input ref
npx @playwright/cli snapshot
# Look for: textbox "The editor is not accessible..." [ref=e51]

# Fill directly using the ref — handles focus automatically
npx @playwright/cli fill e51 "Hello from George!"

# Send the message
npx @playwright/cli press Enter

# Wait for the response to complete before re-snapshotting.
# Poll until the "Stop generating" button disappears:
for i in $(seq 1 30); do
  npx @playwright/cli snapshot 2>/dev/null | grep -q "Stop generating" || break
  sleep 1
done
npx @playwright/cli snapshot
```

This is the simplest and most reliable method. It works for both the main editor chat input and the sidebar chat panel.

> **Tip:** If `fill` silently drops text (the editor stays empty), the ref may be stale or the editor not yet ready. Re-snapshot to get a fresh ref and try again. You can verify text was entered using the snippet in "Verifying Text in Monaco" below.

#### `type` — After Focus

If focus is already on a Monaco editor, `type` works:

```bash
# Focus first (via fill with empty string, or JS mouse events)
npx @playwright/cli fill e51 ""
# Then type works for subsequent input
npx @playwright/cli type "More text here"
```

#### `press` — Individual Keystrokes

Always works when focus is on a Monaco editor. Useful for special keys, keyboard shortcuts, and as a universal fallback for typing text character by character:

```bash
# Type text character by character (works on all builds)
npx @playwright/cli press H
npx @playwright/cli press e
npx @playwright/cli press l
npx @playwright/cli press l
npx @playwright/cli press o
npx @playwright/cli press Space  # Use "Space" for spaces

# Select all
# macOS:
npx @playwright/cli press Meta+a
# Linux / Windows:
npx @playwright/cli press Control+a

npx @playwright/cli press Backspace    # Delete selection
npx @playwright/cli press Enter        # Send message / new line

# Send to new chat
# macOS:
npx @playwright/cli press Meta+Shift+Enter
# Linux / Windows:
npx @playwright/cli press Control+Shift+Enter
```

### What Does NOT Work

| Method | Result | Reason |
|--------|--------|--------|
| `click <ref>` on editor | "Element blocked by another element" | Monaco overlays a transparent div over the textarea |
| Setting `textarea.value` + dispatching `input` event via `eval` | No effect | Monaco doesn't read from the textarea's value property |

### Fallback: Focus via JavaScript Mouse Events

If `fill` doesn't work (e.g., ref is stale), you can focus the editor via JavaScript:

```bash
npx @playwright/cli eval '
(() => {
  const inputPart = document.querySelector(".interactive-input-part");
  const editor = inputPart.querySelector(".monaco-editor");
  const rect = editor.getBoundingClientRect();
  const x = rect.x + rect.width / 2;
  const y = rect.y + rect.height / 2;
  editor.dispatchEvent(new MouseEvent("mousedown", { bubbles: true, clientX: x, clientY: y }));
  editor.dispatchEvent(new MouseEvent("mouseup", { bubbles: true, clientX: x, clientY: y }));
  editor.dispatchEvent(new MouseEvent("click", { bubbles: true, clientX: x, clientY: y }));
  return "activeElement: " + document.activeElement?.className;
})()'

# After JS focus, type and press work
npx @playwright/cli type "Text after JS focus"
```

After JS mouse events, `document.activeElement` becomes a `DIV` with class `native-edit-context` — this is VS Code's native text editing surface.

### Verifying Text in Monaco

Monaco renders text in `.view-line` elements, not the textarea:

```bash
npx @playwright/cli eval '
(() => {
  const inputPart = document.querySelector(".interactive-input-part");
  return Array.from(inputPart.querySelectorAll(".view-line")).map(vl => vl.textContent).join("|");
})()'
```

### Clearing Monaco Input

```bash
# macOS:
npx @playwright/cli press Meta+a
# Linux / Windows:
npx @playwright/cli press Control+a

npx @playwright/cli press Backspace
```

## Troubleshooting

### "Connection refused" or "Cannot connect"

- Make sure VS Code Insiders was launched with `--remote-debugging-port=9223`
- If VS Code was already running, quit and relaunch with the flag
- Check that the port isn't in use by another process:
  - macOS / Linux: `lsof -i :9223`
  - Windows: `netstat -ano | findstr 9223`

### Elements not appearing in snapshot

- VS Code uses multiple webviews. Use `npx @playwright/cli tab-list` to list targets and switch to the right one with `npx @playwright/cli tab-select <index>`

### Cannot type in Monaco inputs

- Standard `click` doesn't work on Monaco editors — see the "Interacting with Monaco Editor" section above for the full compatibility matrix
- `fill <ref>` is the best approach; individual `press` commands work everywhere; `type` works after focus is established

### Screenshots fail with "Permission denied" (macOS)

If `npx @playwright/cli screenshot` returns "Permission denied", your terminal needs Screen Recording permission. Grant it in **System Settings → Privacy & Security → Screen Recording**. As a fallback, use the `eval` verification snippet to confirm text was entered — this doesn't require screen permissions.

## Cleanup

**Always kill the debug VS Code instance when you're done.** Leaving it running wastes resources and holds the CDP port.

```bash
# Disconnect npx @playwright/cli
npx @playwright/cli close

# Kill the debug VS Code instance
# macOS / Linux:
kill $(ps ax -ww -o pid,command | grep "$PWD/.vscode-ext-debug" | grep -v grep | awk '{print $1}' | head -1)

# Windows (PowerShell):
# Get-CimInstance Win32_Process | Where-Object { $_.CommandLine -like "*$PWD\.vscode-ext-debug*" } | ForEach-Object { Stop-Process -Id $_.ProcessId }
```


---
# DOCUMENT_SOURCE: web::agent_plugins_1_0_schema
- **CANONICAL_URL**: https://agent-plugins.org/schemas/1.0.0/plugin.schema.json
- **RAW_SOURCE_URL**: https://agent-plugins.org/schemas/1.0.0/plugin.schema.json
- **SHA256_FINGERPRINT**: `8dc64066916355f63f1da27de687edf0929654c359496f35ed12d9cff1996dfb`
- **LAST_VERIFIED_UTC**: 2026-10-21T03:46:01.026982+00:00
---

# Official JSON Schema: agent_plugins_1_0_schema

```json
{
  "$id": "https://agent-plugins.org/schemas/1.0.0/plugin.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "additionalProperties": false,
  "description": "Machine-readable schema for plugin.json in Agent Plugins 1.0.0. The Agent Plugins specification defines additional semantic and operational requirements.",
  "properties": {
    "$schema": {
      "const": "https://agent-plugins.org/schemas/1.0.0/plugin.schema.json",
      "description": "Canonical identifier of the plugin manifest schema for the Agent Plugins version targeted by this document."
    },
    "author": {
      "additionalProperties": false,
      "properties": {
        "email": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "url": {
          "type": "string"
        }
      },
      "type": "object"
    },
    "description": {
      "type": "string"
    },
    "extensions": {
      "additionalProperties": {
        "type": "object"
      },
      "description": "Client-specific manifest data keyed by reverse-domain extension namespace. Agent Plugins assigns no semantics to namespace object contents.",
      "type": "object"
    },
    "homepage": {
      "type": "string"
    },
    "keywords": {
      "items": {
        "type": "string"
      },
      "type": "array"
    },
    "license": {
      "type": "string"
    },
    "name": {
      "description": "Human-readable plugin name.",
      "maxLength": 64,
      "minLength": 1,
      "pattern": "^(?!.*(?:--|\\.\\.))[a-z0-9](?:[a-z0-9.-]*[a-z0-9])?$",
      "type": "string"
    },
    "repository": {
      "type": "string"
    },
    "version": {
      "type": "string"
    }
  },
  "required": [
    "$schema",
    "name"
  ],
  "title": "Agent Plugins Manifest",
  "type": "object"
}
```
