# COMPENDIO RAG NOTEBOOKLM: 01_Architecture_And_Agent_Harnesses
- **Generado (UTC)**: 2026-12-19T04:31:07.083639+00:00
- **Total Palabras**: 28,282 / 500,000 máx.
- **Instrucción de Citación para NotebookLM**: Al responder consultas técnicas, citar siempre el identificador `DOCUMENT_SOURCE` y la `CANONICAL_URL` declarados en el encabezado de cada sección.


---
# DOCUMENT_SOURCE: microsoft_vscode-docs::.github/skills/docs-product-alignment/SKILL.md
- **CANONICAL_URL**: https://github.com/microsoft/vscode-docs/blob/main/.github/skills/docs-product-alignment/SKILL.md
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode-docs/main/.github/skills/docs-product-alignment/SKILL.md
- **SHA256_FINGERPRINT**: `68d705aae780c9a794a641d3da115082eb00720e3bd90f6acc9d03066fec3f7d`
- **LAST_VERIFIED_UTC**: 2026-11-24T22:07:10.883340+00:00
---

**description**: Audit and update docs/agents/ documentation to accurately reflect current VS Code AI capabilities. Use when: competitive analysis reveals gaps, product launches new features, docs use outdated framing, or keyword coverage needs strengthening for discoverability by users and AI agents. Produces a gap analysis plus targeted edits across affected files.

# Documentation Product Alignment

Audit VS Code Copilot documentation against current product capabilities and produce targeted, style-compliant edits. Follow the [docs-writing style guide](../../instructions/docs-writing.instructions.md) for all writing rules.

## Guardrails

- **Factual only.** Every claim must map to something the product does today. No superlatives, no competitive comparisons, no invented terminology.
- **Content framing.** Establish each page's primary persona, reader intent, and article purpose by following the [content-framing guidance](../../instructions/docs-writing.instructions.md#content-framing). Ask the writer before editing when the framing is ambiguous and would change the audit or recommendations.
- **Two consumers.** The primary persona reads the prose; AI agents and search crawlers index Keywords, MetaDescriptions, and opening paragraphs. Both matter.
- **Minimal edits.** Change only what is inaccurate, outdated, or missing. One precise sentence beats a rewritten section.
- **Verifiable.** If you cannot point to a UI element, setting, or documented behavior, do not write it.

## Workflow

1. **Gather context and frame each page.** Read the latest [release notes](/release-notes/), check [github.com/features/copilot](https://github.com/features/copilot), and review any competitive claims or feature matrices the user provides. For each page, record its primary persona, reader intent, and article purpose before proposing edits.
2. **Audit high-traffic pages.** Read each page and compare against current product truth. Focus on MetaDescriptions, Keywords, opening paragraphs, and terminology.
3. **Gap analysis.** List what is inaccurate, outdated, or missing. Map each gap to a file and location. Include the page framing in the analysis, and prioritize by page traffic and impact on the primary persona's intent.
4. **Edit.** Apply targeted changes that support the recorded framing. Vary phrasing across pages to avoid repetition.
5. **Verify.** Search changed files for banned words, em-dashes, and MetaDescription length violations. Confirm that each changed page still serves its recorded primary persona and reader intent.

**High-traffic pages to always check:**
- [docs/agents/overview.md](/docs/agents/overview.md), [docs/agents/concepts/overview.md](/docs/agents/concepts/overview.md), [docs/agents/reference/ai-features-cheat-sheet.md](/docs/agents/reference/ai-features-cheat-sheet.md)
- [docs/agents/quickstart.md](/docs/agents/quickstart.md), [docs/agents/reference/workspace-context.md](/docs/agents/reference/workspace-context.md), [docs/agents/agent-troubleshooting/faq.md](/docs/agents/agent-troubleshooting/faq.md)

## Terminology

Use these terms consistently. The "Avoid" column lists terms that creep in but should not.

| Concept | Use | Avoid |
|---------|-----|-------|
| Autonomous coding sessions | agents | agent mode, agentic workflows |
| Running without user interaction | background agents | background agent mode |
| Code suggestions as you type | inline suggestions | code completions, autocomplete |
| Predicted next edit location | next edit suggestions (NES) | predictive edits |
| Understanding code across files | workspace context, cross-file reasoning | deep semantic understanding (overuse) |
| GitHub's search for code context | GitHub's code search | remote search |
| VS Code's type/symbol analysis | language intelligence (IntelliSense, LSP) | code intelligence |
| Multiple AI model options | multiple AI models | leading AI models |
| Plan then implement workflow | Plan agent, implementation agent | planning mode |

## Capability areas

When auditing, ensure docs accurately cover these areas:

- **Agents**: plan, implement, verify, parallel sessions, local/background/cloud, third-party support
- **Context**: semantic search, language intelligence (LSP), GitHub code search, cross-repo awareness
- **Multi-file editing**: coordinated changes, architecture-level refactoring, framework migrations
- **Enterprise**: organization policies, model access controls, content exclusions, trust boundaries
- **SDLC workflow**: Plan agent, implementation agent, Copilot code review, background/cloud handoff
- **Scale**: large codebases, monorepos, multi-root workspaces, remote indexing


---
# DOCUMENT_SOURCE: microsoft_vscode-docs::docs/agents/best-practices.md
- **CANONICAL_URL**: https://code.visualstudio.com/docs/agents/best-practices
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode-docs/main/docs/agents/best-practices.md
- **SHA256_FINGERPRINT**: `36428eb43d354d2b51a8584d7912c74eed9341a29a43be74c85fd2f6e2a30099`
- **LAST_VERIFIED_UTC**: 2026-12-19T04:31:02.646806+00:00
---

**MetaDescription**: Use AI effectively in VS Code by choosing the right workflow, writing focused prompts, and reviewing results.

# Best practices for using AI in VS Code

This article covers good practices for using AI in Visual Studio Code. Start with a bounded task, provide relevant context, and verify the result. The first sections cover that workflow. [Go further with configuration and optimization](#go-further-when-you-need-to) when you have a recurring need.

<div class="docs-action" data-show-in-doc="false" data-show-in-sidebar="true" title="How AI works in VS Code">
Learn about the agent loop, context window, tools, and other core concepts.

* [Read about core concepts](/docs/agents/concepts/agents.md)

</div>

## Pick the right tool for the task

AI in VS Code offers several interaction modes. Choosing the right one for the task at hand saves time and produces better results.

| Tool | Best for | Example |
|------|----------|---------|
| [Inline suggestions](/docs/editing/ai-powered-suggestions.md) | Staying in the flow while writing code | Inline suggestions, variable names, boilerplate |
| [Inline chat](/docs/chat/inline-chat.md) | Targeted, in-place edits without switching context | Refactoring a function, adding error handling |
| [Agents](/docs/agents/overview.md) | Single-file or multi-file tasks that benefit from tool calls, workspace search, terminal checks, or iteration | Implementing a feature, fixing a failing test, updating project configuration |
| [Plan](/docs/agents/run/planning.md) | Structured planning before implementation | Designing an architecture or migration strategy |
| [Smart actions](/docs/editing/copilot-smart-actions.md) | Built-in, specialized one-step tasks | Generating commit messages, fixing errors, renaming symbols |

### Know when to edit manually

An agent isn't always the fastest or safest choice. Switch to direct editing or inline tools when:

* **You already know the exact change in familiar code:** For a small edit in one file, typing the change yourself or using [inline chat](/docs/chat/inline-chat.md) is faster than running an agent loop and reviewing a diff.
* **You lack a reliable way to verify the change:** Avoid delegating high-risk edits, such as authentication, billing, or irreversible migrations, when you don't have tests or checks to confirm the behavior.
* **Two or three corrections haven't converged:** If steering the agent still misses your intent, stop prompting. [Restore a checkpoint](/docs/agents/guides/get-agent-back-on-track.md#recover-unwanted-changes) if needed, make the core edit yourself, or narrow the task in a fresh chat.

## Apply the workflow to your project

When you're ready to use an agent in your own project, start with one bounded task in a project you know:

1. Open a trusted project. Commit or stash unrelated work so that you can distinguish the agent's edits from your own changes.

1. Choose a small task and define an observable result. If the approach is unclear, ask questions in chat or use the [Plan role](/docs/agents/run/planning.md) before implementation.

1. Provide the relevant files, errors, constraints, and existing test commands. For example:

    ```prompt
    Add empty-state text to the results view. Limit changes to the existing
    view and its tests. Follow the current component patterns, run the
    existing tests for this area, and summarize the behavior you verified.
    ```

1. In the [Chat view](/docs/agents/run/chat-view.md), select **Copilot** from the **Session Target** UI control, select the **Agent** role, and keep **Manual permissions** for an interactive first task.

    Keep the other session defaults for your first task. When you need a different setup, change one option at a time so that you can identify its effect.

1. Review each approval request. When the agent finishes, inspect every changed file and run the relevant tests yourself.

1. Commit only the intended changes. If the result is wrong, [choose a recovery action](/docs/agents/guides/get-agent-back-on-track.md#choose-a-recovery-action), such as providing focused feedback or restoring a checkpoint.

Stopping a request doesn't undo completed actions. Checkpoints restore affected workspace files and chat history, but they don't reverse completed terminal commands, deployments, or changes to external services. Use Git and the external service's recovery controls for those effects.

For step-by-step guides in an existing project, [explore a codebase](/docs/agents/guides/explore-a-codebase.md), [add a feature](/docs/agents/guides/add-a-feature.md), or [refactor without changing behavior](/docs/agents/guides/refactor-safely.md).

## Write effective prompts

The quality of AI responses depends on the clarity and specificity of your prompt. Writing requests with a clear goal, constraints, and relevant context is often called *prompt engineering*. These techniques help you get better results.

* **Be specific about inputs, outputs, and constraints.** State the programming language, frameworks, and libraries you want to use. Describe expected behavior or include example input and output.

    ```prompt
    Write a TypeScript function that validates email addresses.
    Return true for valid addresses, false otherwise. Don't use regex.
    Example: validateEmail("user@example.com") returns true
    Example: validateEmail("invalid") returns false
    ```

* **Break down complex tasks.** Instead of asking for an entire feature at once, decompose it into smaller, well-scoped steps. This approach produces more reliable results and makes it easier to catch problems early.

* **Include expected output for verification.** Provide test cases, expected results, or acceptance criteria so the AI can verify its own work. This step is one of the highest-leverage things you can do.

    ```prompt
    Implement a rate limiter using the token bucket algorithm.
    Write unit tests that verify: 10 requests/second allowed,
    11th request rejected, bucket refills after 1 second.
    Run the tests after implementing.
    ```

* **Avoid vague prompts.** A prompt that omits the goal, target scope, or verification check forces the AI to guess. State what needs to change, where to look, and how to confirm the result.

    | Task | Vague prompt | Actionable prompt |
    |------|--------------|-------------------|
    | Edit the current file | "Fix this file." | "In `#auth.ts`, return `401` when the token is expired instead of throwing an unhandled error. Keep existing error messages unchanged and run the auth unit tests." |
    | Debug a failure | "Why is this broken?" | "Investigate this stack trace from `npm test` without editing files yet. Identify the root cause in `#checkout.ts`, then propose a fix." |
    | Update configuration or UI | "Improve the layout." | "In `#header.css`, prevent the navigation links from wrapping below 768px while keeping the search input aligned right. Verify at mobile and desktop widths." |
    | Explore the codebase | "How does this work?" | "Explain how background jobs are queued and retried in this repository. Cite the entry points and configuration files without editing code." |

* **Iterate with follow-up prompts.** Refine responses by adding constraints or corrections in follow-up messages rather than rewriting the entire prompt.

* **Course-correct early.** If the AI is heading in the wrong direction, [steer it](/docs/chat/chat-overview.md#send-messages-while-a-request-is-running) while the request is running by opening the **Send** dropdown and selecting **Steer with Message** or **Stop and Send**. If an agent stops responding, select **Stop** and check whether a terminal command or approval prompt is waiting for your input.

    For help deciding whether to steer, restore changes, or start fresh, see [Get an agent back on track](/docs/agents/guides/get-agent-back-on-track.md).

* **Tell the AI to ask clarifying questions.** If a task is ambiguous, instruct the AI to ask you questions before proceeding. This leads to more accurate results than guessing at requirements.

Adapt the [prompt examples](/docs/agents/guides/prompt-examples.md) for your task, including the multi-turn examples for refining a result. For a video introduction, watch [Core principles of prompt engineering with GitHub Copilot](https://www.youtube.com/watch?v=hh1nOX14TyY).

## Provide the right context

The AI responds more accurately when it has relevant context. Use these techniques to point the AI at the right information:

* The AI automatically performs code search to gather relevant context. When your prompt is ambiguous, you can guide the AI by referencing specific files, folders, or symbols in your prompt with `#<file>`, `#<folder>`, or `#<symbol>`.

* To pull information from web pages or GitHub repositories, use `#fetch` to provide the AI with up-to-date information beyond your codebase or use tools from MCP servers like GitHub MCP.

* Reference VS Code environment context such as source control changes, terminal output, or test failures to help the AI understand the current state of your project and provide more relevant responses.

* Add images or screenshots to let the AI analyze visual content.

* Use the [integrated browser](/docs/debugtest/integrated-browser.md) to preview your app and manually add page elements, screenshots, or console logs as context.

* Give agents [browser tools](/docs/agents/run/browser-tools.md) to exercise user flows, inspect the result, fix problems, and verify their changes autonomously.

For more information, see [adding context to chat prompts](/docs/chat/copilot-chat-context.md) and [configuring tools](/docs/agents/run/tools.md).

### Keep sessions focused

Reusing one long session across unrelated tasks fills the context window with stale files and earlier decisions, which degrades response quality and increases token usage.

Check the [context window control](/docs/agents/run/sessions/manage-sessions.md#keep-long-conversations-focused) in the chat input to see how much context the current conversation uses. Compaction summarizes older details, so verify that key constraints and decisions remain available.

* **Stay in the current session** while iterating on the same task, refining an implementation, or fixing follow-up test failures.
* **Run `/compact`** when you want to stay on the same task after long exploration, repeated command output, or superseded approaches. You can tell the agent what to retain, for example `/compact keep the API contract and test commands`.
* **Start a fresh chat** when switching to an unrelated task or after completing a milestone. Select **New Chat**, or enter `/clear` in the Chat view to archive the current chat and open a new one in a single step. In the Agents window, select **New Session** and mark finished sessions as **Done**.
* **Separate side investigations.** Use a [side chat](/docs/agents/run/sessions/manage-sessions.md#ask-side-questions) for a related question or [delegate a bounded investigation](/docs/agents/run/subagents.md#delegate-a-task) to a subagent. [Fork the conversation](/docs/agents/run/sessions/manage-sessions.md#fork-a-chat-session) to explore an alternative while preserving the original. A fork inherits history rather than clearing it.

None of these actions revert saved file edits. For detailed options including forks, side chats, and nested sessions, see [Manage agent sessions](/docs/agents/run/sessions/manage-sessions.md#start-a-new-or-related-conversation).

## Plan first, then implement

For complex changes that span multiple files, separate planning from implementation. This approach prevents the AI from solving the wrong problem and avoids spending [AI credits](/docs/agents/concepts/language-models.md#ai-credits-and-model-costs) on code that needs to be thrown away.

1. **Explore.** Use **Ask** to read the relevant code and understand how it works before making changes.
1. **Plan.** Enter `/plan` to use the [Plan agent](/docs/agents/run/planning.md) and create a structured implementation plan. Review and refine the plan before executing.
1. **Implement.** Use the plan's handoff action to start implementing in **Agent**, or switch to **Agent** manually. Include tests or expected outputs so the agent can verify its work.
1. **Review.** [Inspect the diff and validation results](/docs/agents/run/review-code-edits.md) before committing. If the result doesn't match the plan, request a focused revision.

## Review and verify AI output

AI-generated code can contain bugs, security issues, or subtle logic errors. Always treat AI output as a starting point that needs review.

* **Review before integrating.** Read through generated code before you commit or merge the changes. Pay attention to edge cases, error handling, and assumptions the AI might have made.

* **Run tests after AI changes.** Include test cases in your prompt so the AI can verify its own work. If the AI doesn't run tests automatically, run them yourself before moving on.

* **Use checkpoints to rewind file edits and chat.** If the agent goes off track, hover over an earlier request in chat and select **Restore Checkpoint** to restore affected workspace files and chat history. Learn more about [checkpoints](/docs/agents/run/review-code-edits.md#restore-a-checkpoint). Checkpoints don't reverse completed commands or changes to external services.

* **Recover from unresponsive turns.** If an agent stops responding, select **Stop** to cancel the turn, check whether a terminal command or approval prompt is waiting for input, and verify your sign-in if an authorization error appears.

* **Check for security issues.** Review AI-generated code for common vulnerabilities such as injection flaws, hardcoded secrets, or missing input validation. Avoid pasting credentials or sensitive data into prompts.

### Watch for almost-right changes

Generated code often compiles and looks plausible while hiding subtle defects. Before you commit, check the diff for these recurring issues:

* **Weakened or skipped tests:** Confirm that the agent didn't delete assertions, relax expectations, or add overly broad mocks just to make tests pass.
* **Unrequested scope changes:** Look for unrelated refactoring, renamed symbols, formatting churn, or edits outside the files you asked to change.
* **Outdated or invented APIs:** Verify newly introduced library calls, configuration keys, and package imports against the versions installed in your project.
* **Missing edge cases and error paths:** Check how the code handles empty inputs, timeouts, failed network calls, and unexpected states.
* **Logic you can't explain:** If a change looks right but you can't trace why it works, switch to **Ask** and have the agent walk through the control flow and assumptions before you commit.

For more information, see [GitHub Copilot security](/docs/agents/run/security.md) and the [GitHub Copilot Trust Center](https://copilot.github.trust.page/faq).

## Go further when you need to

You don't need these options to complete a first task. Use them when a specific problem or recurring workflow calls for more control:

| When you need to | Where to go |
|------------------|-------------|
| Balance quality, speed, and cost across models | Start with **Fusion Standard** when offered, or **Auto** if that's what your picker shows. Follow [Choose a model for your task](/docs/agents/guides/choose-a-model.md) for recommendations and guidance on when to compare alternatives. Adjust [thinking effort](/docs/agent-customization/language-models.md#configure-thinking-effort-and-context-size) only when a task needs deeper analysis. |
| Switch agent harnesses or execution environments | Keep the Copilot harness by default, or compare [agent harnesses](/docs/agents/run/agent-harnesses.md#requirements-and-setup). Use [remote sessions](/docs/agents/run/remote-agent-sessions.md) or [cloud sessions](/docs/agents/run/cloud-sandbox-sessions.md) `feature(cloud-sessions)` when tools shouldn't run locally. |
| Stop repeating project rules or team workflows | Open the [Agent Customizations editor](/docs/agent-customization/overview.md#agent-customizations-editor) (**Chat: Open Customizations**) and create one starter item, such as a workspace instruction for your test command or coding convention, or an agent skill for a repeatable task. Follow [Adapt agents to your project](/docs/agents/guides/customize-copilot-guide.md) to verify one change at a time. |
| Keep long or parallel conversations organized | Start a fresh chat when you switch tasks or when repeated corrections create conflicting context. [Compact context](/docs/agents/run/sessions/manage-sessions.md#compact-conversation-context) with `/compact` when you want to stay on the same task with a shorter history, [fork a session](/docs/agents/run/sessions/manage-sessions.md#fork-a-chat-session) to explore alternatives, delegate investigations to [subagents](/docs/agents/run/subagents.md#subagents-by-harness), or [work on tasks in parallel](/docs/agents/guides/parallel-agent-tasks.md). |
| Reduce unexpected AI credit consumption | Both Copilot Free and paid individual plans ([copilot.copilot_pro_short], [copilot.copilot_pro_plus_short], and [copilot.copilot_max_short]) have monthly allowances. Use **Fusion Standard** when offered, or **Auto**, and follow [Optimize AI credit usage](/docs/agents/guides/optimize-usage.md) to scope tasks, trim context, and compare model costs. Use the [Cache Explorer](/docs/agents/agent-troubleshooting/cache-explorer.md) if session metrics show low prompt-cache reuse. |

### Work with large codebases

Start with a bounded behavior or component instead of asking the agent to understand the entire repository. [Workspace context](/docs/agents/reference/workspace-context.md) explains how search and indexing help locate relevant code.

For monorepos or projects with multiple services, use [multi-root workspaces](/docs/editing/workspaces/multi-root-workspaces.md) to scope the workspace, and record non-obvious module boundaries in [project instructions](/docs/agent-customization/custom-instructions.md). [Exclude generated and noisy files from search](/docs/agents/reference/workspace-context.md#improve-agent-search-with-exclusion-settings) to keep searches focused.

To prepare your project and follow a bounded task workflow, see [Work with AI in a large codebase](/docs/agents/guides/work-with-large-codebases.md), illustrated with the VS Code repository.

## Next steps

* [Find a guide for your next project task](/docs/agents/guides/overview.md#work-on-a-project).
* [Choose a recovery action when an agent gets off track](/docs/agents/guides/get-agent-back-on-track.md#choose-a-recovery-action).


---
# DOCUMENT_SOURCE: microsoft_vscode-docs::docs/agents/concepts/agent-harnesses.md
- **CANONICAL_URL**: https://code.visualstudio.com/docs/agents/concepts/agent-harnesses
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode-docs/main/docs/agents/concepts/agent-harnesses.md
- **SHA256_FINGERPRINT**: `7dc7674c4f1713709b4adb116edc64870a957d22f27f1d3858b3993cc2d35a2d`
- **LAST_VERIFIED_UTC**: 2026-12-17T17:47:35.706914+00:00
---

**MetaDescription**: Understand agent harnesses, model access, execution environments, and code isolation in VS Code.

# Understand agent harnesses

An agent harness is the software layer that runs an agent session. It turns a language model into an agent by connecting the model to context and tools, coordinating the [agent loop](/docs/agents/concepts/agents.md#agent-loop), and maintaining session state as the work progresses.

VS Code supports multiple agent harnesses, including Copilot, [product.prodname_anthropic_claude], and [product.prodname_openai_codex]. The Copilot harness uses a shared runtime for core capabilities and more consistent behavior across VS Code, GitHub Copilot CLI, and the GitHub Copilot app.

The model provides the reasoning and decides what to say or which tool to request. The harness makes those decisions operate as a stateful workflow by preparing model requests, coordinating tool calls and approvals, returning results to the model, and tracking the conversation and changes.

This article explains what a harness does and why changing a harness is different from changing a model, an agent role, or an execution environment. To compare available harnesses and review their setup requirements, see [Choose an agent harness](/docs/agents/run/agent-harnesses.md).

![Diagram showing an agent harness coordinating the user interface, language model, tools, and conversation state. The model requests actions, while the harness prepares context, applies permissions, coordinates tools, and tracks state.](../images/concepts/agent-harness-relationships.svg)

The diagram shows responsibilities, not process or deployment boundaries. The model requests actions, and the harness applies the relevant permission rules and coordinates tool execution. The model and tools can run in different locations from the harness.

## Follow a turn through an agent harness

When you submit a prompt, the harness coordinates each step of the turn:

1. The harness receives your request and the current session state. It prepares the instructions, context, and available tool definitions for the language model.
1. The language model reasons over that information and returns either a response or a request to call a tool.
1. For a tool request, the harness applies the configured permission and approval rules, routes the call to the environment where the tool runs, and captures the result.
1. The harness returns the tool result to the model. The model decides whether to call another tool, ask for input, or finish the task.
1. The harness associates the messages, tool calls, results, and code changes with the session, and presents the current status in VS Code.

The model chooses the actions, while the harness coordinates the system that carries them out.

## How a harness differs from other agent concepts

Several choices determine how an agent works. They work together, but they are not interchangeable:

| Concept | What it determines | Relationship to the harness |
|---------|--------------------|-----------------------------|
| **Model access** | Which account, subscription, or credentials provide access to a model and how usage is billed. | Each harness supports particular models and access options. Changing the access source does not switch harnesses. |
| **Language model** | How the agent reasons and generates responses. | A harness can offer multiple models, and the same model might be available through more than one harness. The model can run in a different location from the harness. |
| **Agent role** | Which instructions, tools, and behavior apply to a task. Examples include Agent, Plan, Ask, and custom agents, where supported. | A role shapes the task behavior within a harness. Changing the role does not replace the harness. |
| **Execution environment** | Where workspace tools run and code changes are made, such as your machine, a connected host, a Dev Container, or cloud infrastructure. | The harness coordinates work in the selected environment. The environment is not the harness. |

### Model access

Model access and harness choice are separate. Each harness determines which models and credential options it supports, and signing in to one service doesn't enable every harness. For example, selecting a Claude-family model through Copilot doesn't switch to the Claude harness. Your account and organization policies also affect availability.

Learn about subscriptions, BYOK, and local model hosting in [model access, hosting, and BYOK](/docs/agents/concepts/language-models.md#model-access-hosting-and-byok), or [configure model access](/docs/agent-customization/language-models.md).

### Harness and host

The harness determines agent behavior. A host runs the harness and manages its sessions. The Chat view and Agents window are interfaces that display and control supported sessions, not harnesses themselves.

You don't need to understand host processes to choose a harness. For process boundaries, session lifetime, and client-dependent tools, see the optional [Agent Host architecture reference](/docs/agents/concepts/agent-host.md#process-architecture).

## Understand what the harness choice changes

The selected harness defines the agent implementation. Depending on the harness and your configuration, this choice affects:

* **Tools and capabilities**: which built-in, extension-provided, [MCP](/docs/agent-customization/mcp-servers.md), or provider-specific tool integrations the agent supports, and how the harness routes tool calls.
* **Model options**: which language models the harness offers and how it configures requests to them.
* **Agent workflows**: which provider-specific commands, customizations, and session features are available.
* **Permissions**: which approval modes and tool permission settings the harness supports.

The harness choice does not by itself determine where the language model runs or whether code changes go into a folder or worktree. Those choices depend on the models, execution environments, and isolation options that the harness supports.

## Map Session Target choices to harnesses

The **Session Target** UI control presents harnesses and the Cloud execution target together. Two names need special care:

* **Local** `feature(local-harness)` is a harness name, not the only way to run agents on your machine. Other harnesses can also work with local files.
* **Cloud** is an execution target, not a separate harness. It uses the Copilot harness in a managed environment, even when you select a model from another provider.

For the available choices and setup requirements, see [compare agent harnesses](/docs/agents/run/agent-harnesses.md#compare-agent-harnesses).

> [!NOTE]
> Claude and Codex harness integrations are disabled when [Copilot enterprise-managed settings apply](/docs/enterprise/manage-ai-settings.md#claude-and-codex-availability), unless your administrator explicitly permits them. Contact the IT team that deployed the settings to discuss access. Selecting a Claude or OpenAI model in the Copilot harness is a separate choice and does not switch harnesses.

## Relate execution environments and code isolation

The execution environment determines where the harness runs workspace tools and changes code. A Dev Container can run on your machine or on a connected host:

* **Your machine**: the harness works with a local folder or Git worktree and can access local context, such as test results and terminal output.
* **A connected host**: the harness runs next to the source code on an SSH, Tunnel, or WSL host. Learn more about [remote agent sessions](/docs/agents/run/remote-agent-sessions.md).
* **A Dev Container**: the agent runs workspace tools inside the project's container and uses its configured tools and dependencies. The container can be on your machine or on a supported SSH, Tunnel, or WSL host.
* **Cloud infrastructure**: the harness works in a managed environment rather than your local VS Code workspace. [Cloud sessions](/docs/agents/run/cloud-sandbox-sessions.md) `feature(cloud-sessions)` support interactive work and reconnection.

![Diagram showing session execution options grouped by your machine, a connected SSH, Tunnel, or WSL host, and provider-managed cloud infrastructure. Both your machine and a connected host can run sessions directly on the host or inside a Dev Container.](../images/concepts/session-execution-options.svg)

The diagram shows where sessions work on code, not where you connect from or where the language model runs. See [remote sessions and browser access](/docs/agents/run/remote-agent-sessions.md) for connection steps. Harness availability depends on the selected environment.

Selecting a Dev Container changes the execution environment, not the harness. For supported hosts, interfaces, and setup, see [Work with agents in Dev Containers](/docs/agents/run/dev-containers.md).

For sessions that offer folder and worktree options, code isolation controls which working directory receives changes. Folder isolation applies edits directly to your current workspace. Worktree isolation gives the session a separate working directory based on committed Git state. For the comparison, requirements, and setup in either interface, see [Work with agents in worktrees](/docs/agents/run/worktrees.md).

A worktree is a Git code-isolation boundary, not a security boundary. It does not restrict commands, network access, or access to files outside the worktree. Use [agent sandboxing](/docs/agents/run/agent-sandboxing.md) for operating system-level file system and network restrictions.

## Related resources

* [Choose an agent harness](/docs/agents/run/agent-harnesses.md)
* [Complete your first task with an agent](/docs/agents/quickstart.md)
* [Sessions and handoff](/docs/agents/concepts/sessions.md)


---
# DOCUMENT_SOURCE: microsoft_vscode-docs::docs/agents/concepts/agent-host.md
- **CANONICAL_URL**: https://code.visualstudio.com/docs/agents/concepts/agent-host
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode-docs/main/docs/agents/concepts/agent-host.md
- **SHA256_FINGERPRINT**: `5d56366d462812b9d6f14a048d04d16c49efe6c2df2b08e1e1a65eebc6d551d9`
- **LAST_VERIFIED_UTC**: 2026-12-17T17:47:35.712264+00:00
---

**MetaDescription**: Understand how the VS Code Agent Host manages sessions, execution environments, and connected clients.

# Agent Host architecture

The Agent Host is a dedicated process that runs agent harnesses and manages their sessions. Separating session execution from an individual window lets you work with the same session across interfaces and run agents close to your code and development tools.

This article explains the process boundaries, execution environments, session lifetime, and client dependencies for integrations that use the Agent Host. You don't need this architecture background to use agents. To identify the harness a session uses or compare Local and Copilot, see [Choose an agent harness](/docs/agents/run/agent-harnesses.md). For session-management tasks, see [Manage sessions](/docs/agents/run/sessions/manage-sessions.md).

## What this architecture enables

Separating the agent from the window that displays it provides these capabilities:

* **Shared sessions**: multiple clients can observe and control the same session, staying in sync.
* **Remote execution**: the host can run next to the workspace on another machine while clients connect from elsewhere.
* **Independent execution**: an agent session can continue without a connected editor while the host and its execution environment remain running. Tools provided by a client still require that client.
* **Multiple agent implementations**: different agent runtimes plug into one host-facing interface and present common session concepts to clients.
* **Dedicated process**: agents run in their own process, where they won't be blocked by busy extensions.

> [!NOTE]
> Claude and Codex harnesses are disabled when [Copilot enterprise-managed settings apply](/docs/enterprise/manage-ai-settings.md#claude-and-codex-availability), unless your administrator explicitly permits them. Contact the IT team that deployed the settings to discuss access.

## Process architecture

The components have different responsibilities:

* **Client**: the Chat view, Agents window, or browser interface that displays a session and sends your requests.
* **Agent harness**: the implementation that coordinates the model, tools, and agent workflow.
* **Agent Host**: the process that runs supported harnesses and owns their sessions, independently of the clients displaying them.

The extension host remains responsible for extensions. Extensions can contribute tools, MCP servers, and custom agents without running the agent harness itself. Tools from extensions are available only in chats in an editor window where the extension is running.

![Diagram showing VS Code communicating with extension-host customizations and the Agent Host, which contains adapters for Copilot, Claude, and Codex.](../images/concepts/agent-host-transition.svg)

The Agent Host can run as a local utility process or as a standalone server on a remote machine. VS Code uses a message port for local IPC and AHP JSON-RPC over WebSocket for remote connections.

Agent adapters run inside the Agent Host process. An adapter translates between its agent runtime and the common [Agent Host Protocol (AHP)](#agent-host-protocol) session model.

## Where sessions run

Like [VS Code Remote Development](/docs/remote/remote-overview.md), the Agent Host runs next to the workspace so file operations and commands execute close to your source code and development tools, while the user interface stays on the connected client. Where the Agent Host runs doesn't determine where the language model processes requests.

The following diagram illustrates how desktop and browser clients connect to Agent Host processes running on a local machine, inside a Dev Container, or on a remote host via a dev tunnel.

![Diagram showing desktop and browser clients connecting to Agent Hosts. The desktop client can use a host workspace or a Dev Container, while the browser connects to a development machine through a dev tunnel.](../images/concepts/agent-host-deployment.svg)

Clients display and control sessions. The Agent Host owns them. Desktop and browser clients can connect to the same tunnel host or registered [[copilot.github_environment]](/docs/agents/run/remote-agent-sessions.md#github-environments). Inside a Dev Container, the Agent Host process runs inside the container itself and uses the container's tools and dependencies. In [cloud sessions](/docs/agents/run/cloud-sandbox-sessions.md) `feature(cloud-sessions)`, the service provisions and manages the remote runtime environment.

To compare execution environments and code isolation, see [Relate execution environments and code isolation](/docs/agents/concepts/agent-harnesses.md#relate-execution-environments-and-code-isolation). To compare remote connection and continuity options, see [Remote and synced sessions](/docs/agents/concepts/sessions.md#remote-and-synced-sessions).

## Session lifetime and client dependencies

The Agent Host includes the baseline capabilities needed to manage sessions and work with the workspace without a connected client. A client can disconnect and reconnect to the same session.

An active turn can continue after its project window closes while the Agent Host remains running. For sessions managed by desktop VS Code on your machine, keep the application running. Closing a project folder is different from quitting the application.

For sessions on your own remote machines, keep the machine and the process serving the session running. Reconnecting to a session does not mean that active work continued while its host process was stopped or its machine was shut down.

Cloud session execution doesn't depend on keeping your local application open. The service manages the environment's availability and lifetime. A stored conversation doesn't guarantee that its cloud environment is still available. See [continue an existing cloud session](/docs/agents/run/cloud-sandbox-sessions.md#continue-an-existing-cloud-session).

Connected clients can contribute tools, such as browser tools or tools from installed extensions. The Agent Host adds those definitions to the session and routes each tool call back to the contributing client. These tools require that client to remain connected. Learn how to [manage tool availability](/docs/agents/run/tools.md#manage-available-tools).

## Agent Host Protocol

[Agent Host Protocol](https://microsoft.github.io/agent-host-protocol/) is an open, agent-agnostic protocol between a host and its clients. It uses JSON-RPC for communication and immutable state with pure reducers for synchronized session data.

The host is the source of truth. Each client subscribes to URI-addressed channels for resources such as sessions, chats, terminals, and changesets. The client receives an initial state snapshot followed by ordered actions. If the connection drops, the client reconnects and receives missed actions or a fresh snapshot.

For protocol definitions and implementation details, see the [Agent Host Protocol source repository](https://github.com/microsoft/agent-host-protocol).

## Run a standalone host

To run your own standalone Agent Host, use `code agent host`. By default, the command starts a server on localhost and protects it with a connection token. Use the `--tunnel` option to expose it through a dev tunnel.

By default, a standalone Agent Host server shuts down about five minutes after the last client disconnects. To keep it running without connected clients while scheduled automations remain, enable ``chat.automations.runInBackground`` (Experimental). See [Keep an Agent Host server running](/docs/agents/run/automations.md#keep-an-agent-host-server-running-experimental).

## Local and existing extension-host sessions

Not every agent session uses the Agent Host. Sessions use the extension host in these cases:

* You select the **Local** harness `feature(local-harness)` when you create a session.
* You continue a session that was created with the earlier extension-host architecture, before Agent Host-backed sessions were available.

Extension-host sessions are closely integrated with the current editor window and its extensions. This integration comes with a tradeoff: the window owns the session, so closing the window stops ongoing work, and you can't continue the session from another interface.

Agent Host sessions are owned by a dedicated process instead of an individual editor window. They can continue after you close the window and can be reopened from supported interfaces while the host remains running. Running agents in a separate process also prevents a busy extension host from blocking them. However, tools contributed by an editor window, such as tools from installed extensions, remain available only while that window is connected.

The process boundary also affects how you review edits, configure the agent, and continue sessions. For task-specific differences, see the following guides:

| Task | Guidance |
|------|----------|
| Review saved edits | [Local harness-specific behavior](/docs/agents/run/review-code-edits.md#local-harness-specific-behavior) `feature(local-harness)`. |
| Configure instructions and custom agents | [Choose customization scope and locations](/docs/agent-customization/overview.md#choose-a-customization-scope) or [move existing customizations](/docs/agent-customization/migrate-customizations.md). |
| Configure hooks | [Choose the hook implementation for your session](/docs/agent-customization/hooks.md#choose-the-hook-implementation-for-your-session). Sharing a host does not give harnesses a shared hook schema. |
| Set permissions and Autopilot behavior | [Manage approvals and permissions](/docs/agents/run/approvals.md#permission-levels). |
| Continue sessions across interfaces | [Sessions across surfaces](/docs/agents/concepts/sessions.md#sessions-across-surfaces). |
| Configure tools and MCP servers | [Manage available tools](/docs/agents/run/tools.md#manage-available-tools) and [MCP configuration formats](/docs/agents/reference/mcp-configuration.md#configuration-file). |

## Related resources

* [Remote agent sessions](/docs/agents/run/remote-agent-sessions.md)
* [Agent harness concepts](/docs/agents/concepts/agent-harnesses.md)
* [VS Code Remote Development architecture](/docs/remote/remote-overview.md)


---
# DOCUMENT_SOURCE: microsoft_vscode-docs::docs/agents/concepts/agents.md
- **CANONICAL_URL**: https://code.visualstudio.com/docs/agents/concepts/agents
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode-docs/main/docs/agents/concepts/agents.md
- **SHA256_FINGERPRINT**: `f7ad1d935da70856b0364554728ab369e27ef5ef4fa87a511f08fe2736e3066d`
- **LAST_VERIFIED_UTC**: 2026-12-17T17:47:35.715000+00:00
---

**MetaDescription**: Understand how agents in VS Code use models, context, and tools to complete coding tasks.

# Understand AI agents

An agent is an AI system that uses a language model and [tools](/docs/agents/concepts/tools.md) to complete a goal on your behalf. A language model generates responses based on the information in a prompt. An agent goes further by gathering context, taking actions in your development environment, evaluating the results, and repeating these steps as needed.

You choose the goal, control which actions require approval, and review the resulting changes. This article explains how the agent loop works and introduces the sessions, planning, subagents, memory, and customizations that support agentic work.

For an overview of AI workflows in VS Code and where to work with agents, see [Build with AI in VS Code](/docs/agents/overview.md).

Complete a short quickstart to create and validate an app with an agent in VS Code.

* [Start the agents quickstart](/docs/agents/quickstart.md)

## Start with the essentials

You don't need to configure every agent option before your first task. Read this article to understand the agent loop, then explore these concepts in order:

1. [Agent harnesses](/docs/agents/concepts/agent-harnesses.md): how the runtime coordinates models, tools, permissions, and execution environments.
1. [Language models](/docs/agents/concepts/language-models.md): what a model can do, its limitations, and how tokens and context limits affect your work.
1. [Context](/docs/agents/concepts/context.md): what information the agent uses and what it remembers across conversations.
1. [Tools](/docs/agents/concepts/tools.md): how an agent reads code, makes changes, and checks results.
1. [Sessions and chats](/docs/agents/concepts/sessions.md): how to organize conversations and keep code changes separate.
1. [Trust and safety](/docs/agents/concepts/trust-and-safety.md): how to control actions, review results, and understand data handling.

When you have recurring team workflows, explore [agent customization](/docs/agents/concepts/customization.md) and [agent automations](/docs/agents/concepts/automations.md). For deeper runtime internals, see [Agent Host architecture](/docs/agents/concepts/agent-host.md). These are optional next steps, not prerequisites for the [agents quickstart](/docs/agents/quickstart.md).

## Beyond inline suggestions

Not every AI feature in VS Code runs an agent loop. Editor assistance features such as [inline suggestions](/docs/editing/ai-powered-suggestions.md), [copilot.next_edit_suggestions_caps], and [Smart Actions](/docs/editing/copilot-smart-actions.md) make fast, single-pass predictions around your cursor or recent edits without calling tools or running commands. Inline suggestions also continue to use the GitHub Copilot service even when you configure your own API key (BYOK) for chat.

Use an agent when a task benefits from gathering workspace context, editing multiple files, running tests, and iterating on the results. See [Choose how you work](/docs/agents/overview.md#choose-how-you-work) to compare editor and agent interfaces.

## How the concepts fit together

The core concepts work together each time you send a request:

1. **Request:** You describe a goal and provide any requirements or constraints.
1. **Context and reasoning:** VS Code assembles relevant [context](/docs/agents/concepts/context.md), such as files and conversation history. A [language model](/docs/agents/concepts/language-models.md) reasons over that information and determines the next action.
1. **Tool action:** The agent uses [tools](/docs/agents/concepts/tools.md) to gather more information or act on your environment, such as reading a file, editing code, or running a command.
1. **Validation:** The result of the tool call returns to the model as context. The agent evaluates its progress and decides whether to take another action.
1. **Review:** When the task is complete, you review the response, code changes, and validation results.

The repeated reasoning, action, and validation steps form the **agent loop**. A [session](/docs/agents/concepts/sessions.md) keeps the conversation and task state together. An [agent harness](/docs/agents/concepts/agent-harnesses.md) coordinates the loop, while the execution environment determines where tools run and code changes are made.

## Agent loop

The agent loop enables an agent to work through a task instead of producing a single response. At each step, the agent evaluates its progress and chooses the next action. The output of that action informs the next decision.

![Screenshot showing a diagram of the agentic loop from the user prompt through reasoning, tool calls, updates, and final review.](../images/concepts/agent-loop.png)

For example, when you ask an agent to add validation to a form, the loop typically includes these stages:

1. **Understand:** The agent finds the form, reads related code and tests, and identifies the project's existing validation patterns.
1. **Act:** The agent updates the form and adds or modifies tests.
1. **Validate:** The agent runs the relevant tests and checks for errors. If validation fails, it diagnoses the result, makes another change, and validates again.

Simple questions might require only a few file reads. Larger implementation tasks might repeat the loop many times as the agent edits code, runs tests, and fixes problems.

## Choose what the agent should do

An agent doesn't need to change code to be useful. Start by deciding what outcome you want:

| Intent | Example request | What to review |
|--------|-----------------|----------------|
| **Understand** | 'Explain how this form validates an email address.' | The explanation and the source code it references. |
| **Plan** | 'Propose how to add server-side validation. Identify decisions before implementation.' | The approach, assumptions, and verification steps before approving implementation. |
| **Implement** | 'Add server-side validation and tests for invalid email addresses.' | The code changes, test results, and behavior of the app. |

Supported harnesses offer built-in agents such as **Ask**, **Plan**, and **Agent** for these intentions. See [choose a built-in agent](/docs/agents/run/agent-harnesses.md#choose-a-built-in-agent) and [plan work with agents](/docs/agents/run/planning.md) for the available workflows.

Describe your goal, constraints, and how to verify success. A request to 'explain without making changes' guides the model, but doesn't change its available tools or permissions. Use the appropriate agent and [permission controls](/docs/agents/concepts/trust-and-safety.md) when you need to restrict actions.

## Stay in control

An agent can take actions, but you remain responsible for directing the task and deciding which changes to keep. During a session, you can:

* Choose which tools are available and which tool calls require approval.
* Review an approval request before an action runs.
* Send another message to add context or redirect the work.
* Stop the agent if it is taking the wrong approach.
* Review changed files and validation results before you keep the changes.

Learn more about [trust and safety controls](/docs/agents/concepts/trust-and-safety.md).

## Sessions

A session is the unit of work with an agent. It brings together the workspace, code changes, and execution state for a task. Depending on the harness, a session can contain multiple chats, each with its own conversation history.

Sessions can run in parallel. Both the [Chat view](/docs/agents/run/chat-view.md) and the [Agents window](/docs/agents/run/agents-window.md) support agents, but the harness determines whether you can continue the same session in both interfaces. For example, Local harness sessions `feature(local-harness)` are editor-only. Sessions can use the same folder or separate worktrees, so separate conversations don't necessarily isolate code changes. Learn about [session compatibility, execution environments, and handoff](/docs/agents/concepts/sessions.md).

## Agent harnesses and execution environments

An agent harness is the runtime that coordinates the agent loop, connecting the language model to tools and managing session state. Different harnesses offer different tools, permissions, and workflows even when they use the same model. See [choose an agent harness](/docs/agents/run/agent-harnesses.md) for available options and organization restrictions.

Where you interact with an agent (**client**), where workspace tools edit files and run commands (**execution environment**), and where the language model processes prompts (**model hosting**) are separate choices. For example, an agent can edit files on your machine or on a remote host while sending model requests to a hosted provider.

The diagram shows how these parts connect in Agent Host-backed sessions across local, Dev Container, remote, and managed cloud environments.

![Diagram of a client connected to an Agent Host, with a harness coordinating context, model requests, permissions, and workspace tools. Deployment examples distinguish execution on your machine, in a Dev Container, on another machine, and in managed cloud compute.](../images/concepts/agent-execution-2026112601.svg)

Learn more about [agent harnesses and execution environments](/docs/agents/concepts/agent-harnesses.md#relate-execution-environments-and-code-isolation) and [continuing sessions across devices](/docs/agents/concepts/sessions.md#remote-and-synced-sessions).

## Capabilities that extend agent work

Agents can use additional capabilities for complex tasks and recurring workflows. These capabilities are not required for every request.

### Planning

For complex tasks, use the built-in Plan agent to research the codebase, clarify requirements, and propose an implementation plan before code changes begin. Separating research and review from implementation reduces rework. Learn more about [planning with agents](/docs/agents/run/planning.md).

### Subagents

A main agent can delegate bounded subtasks, such as independent code research or parallel reviews, to subagents that run in isolated contexts and return focused results. Isolating intermediate output keeps the main [context window](/docs/agents/concepts/language-models.md#context-window) clean, though subagents still make their own model requests and add to [AI credit usage](/docs/agents/concepts/language-models.md#ai-credits-and-model-costs). Learn more about [using subagents](/docs/agents/run/subagents.md).

### Memory

Memory retains selected preferences and codebase knowledge separately from conversation history so an agent can reuse project facts across conversations. Saved facts are not a full transcript and must still be retrieved to inform a response. Compare [context, instructions, and memory](/docs/agents/concepts/context.md#context-knowledge-and-memory) or learn how to [use agent memory](/docs/agents/run/memory.md).

### Automations

Automations run a saved prompt and session configuration on demand, on a recurring schedule, or on supported repository events. Run them locally when a task needs your development environment, or in [product.prodname_github]'s cloud `feature(cloud-automations)` for unattended repository work. Learn about [agent automation concepts](/docs/agents/concepts/automations.md).

### Canvases

`feature(canvases)`

Canvases are interactive visual surfaces, such as boards or diagrams, that you and an agent update together alongside chat. Each canvas is contributed by a canvas extension in supported Copilot sessions. Learn how to [use canvases with agents](/docs/agents/run/canvases.md).

### Customization

Tailor the agent loop for recurring project needs with [custom instructions](/docs/agent-customization/custom-instructions.md), [agent skills](/docs/agent-customization/agent-skills.md), [custom agents](/docs/agent-customization/custom-agents.md), [hooks](/docs/agent-customization/hooks.md), and external tool integrations. Learn how these pieces fit together in [agent customization concepts](/docs/agents/concepts/customization.md).

## Related resources

* [Tools](/docs/agents/concepts/tools.md)
* [Agent harnesses and execution environments](/docs/agents/concepts/agent-harnesses.md)
* [Trust and safety](/docs/agents/concepts/trust-and-safety.md)


---
# DOCUMENT_SOURCE: microsoft_vscode-docs::docs/agents/concepts/automations.md
- **CANONICAL_URL**: https://code.visualstudio.com/docs/agents/concepts/automations
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode-docs/main/docs/agents/concepts/automations.md
- **SHA256_FINGERPRINT**: `3c91cafb18c7d08cfc36d09aaf75e5b967d49d278b0fb65c6a53f1d259d31eb9`
- **LAST_VERIFIED_UTC**: 2026-12-17T17:47:35.720536+00:00
---

**MetaDescription**: Understand local and cloud agent automations, triggers, ownership, and safety boundaries in VS Code.

# Understand agent automations

An automation runs an agent task from a saved prompt and session configuration without requiring you to start each session manually. Use automations for repeatable tasks such as summarizing recent commits, checking for stale documentation, or triaging repository activity.

This article explains how automations differ from interactive sessions, Autopilot mode, and hooks, how local and cloud automations compare, and what ownership and safety boundaries apply to unattended runs. For setup steps, see [Create and manage agent automations](/docs/agents/run/automations.md).

Save a repeatable prompt as a local or cloud automation and review a manual run before enabling a schedule.

* [Create and manage agent automations](/docs/agents/run/automations.md)

## How automations differ from related features

Several features in VS Code reduce manual effort, but they work at different points in the agent lifecycle:

| Feature | What starts it | Where it runs | Typical use |
|---------|----------------|---------------|-------------|
| **[Interactive session](/docs/agents/concepts/sessions.md)** | You send prompts directly. | Local, remote host, Dev Container, or cloud. | Exploratory coding, feature work, and interactive reviews. |
| **[Autopilot mode](/docs/agents/concepts/trust-and-safety.md#permission-levels-and-autopilot-mode)** | Your prompt in an active session. | Within that ongoing session across multiple turns. | Letting an interactive agent finish a multi-step task without prompting after every turn. |
| **Automation** | A manual trigger, a recurring schedule, or a supported repository event. | Starts a new run locally or on [product.prodname_github] cloud. | Routine summaries, periodic checks, and event-driven repository triage. |
| **[Hook](/docs/agents/concepts/customization.md#model-driven-vs-deterministic-behavior)** | A harness lifecycle event inside an active turn, such as after a file edit. | Deterministic command or script configured for the harness. | Enforcing formatting, linting, or checks whenever an agent takes an action. |

An automation starts new agent runs on a trigger. By contrast, a hook executes deterministic code during an existing turn, and Autopilot keeps an interactive session moving across turns.

For a one-time delayed request in a new session or an existing chat, use [Send Later](/docs/agents/run/automations.md#send-a-request-later) `feature(agents-window-send-later)` rather than creating a recurring automation.

## Local and cloud automations

You can run an automation locally on a development machine or in [product.prodname_github]'s cloud, depending on what the task needs:

| Aspect | Local automation | Cloud automation `feature(cloud-automations)` |
|--------|------------------|----------------------------------------------|
| **Where it runs** | Your machine (or a connected [[copilot.github_environment]](/docs/agents/run/remote-agent-sessions.md#github-environments) host). | Managed [product.prodname_github] cloud infrastructure. |
| **Workspace access** | Uses your local workspace, tools, dependencies, and optional Git worktree. | Runs against an eligible private GitHub.com repository without your local working tree or uncommitted changes. |
| **Triggers** | Manual or recurring schedule. | Manual, recurring schedule, or supported repository issue and pull request events. |
| **Host availability** | Requires the machine to stay awake and the Agent Host to remain running. | Continues on schedule or on events even when VS Code and your computer are off. |

A cloud automation is also different from an interactive [cloud session](/docs/agents/run/cloud-sandbox-sessions.md) `feature(cloud-sessions)`. Creating a cloud session starts an interactive workspace you reconnect to manually. It doesn't create a schedule or event trigger.

## Ownership and visibility

Cloud automations `feature(cloud-automations)` distinguish who owns the definition from who can inspect its runs:

* **Personal (`Only me`)**: only you can view and edit the automation definition, and its runs act as your account.

* **Repository-owned**: the definition belongs to the private repository and runs as Copilot. Anyone with read access can view the definition, and anyone with write access can edit and run it.

You can't change the owner after creating a cloud automation. Even when a definition is set to **Only me**, its run sessions and logs can remain visible to people who have repository access. Never place secrets or sensitive data in an automation prompt.

## Safety boundaries for unattended work

Unattended runs operate without you watching every step, so configure scope and permissions before turning on a schedule or event trigger:

* **Validate manually first.** Run the automation manually and check its output, tool calls, and side effects before enabling recurring or event-driven runs.

* **Grant minimal tools and permissions.** Cloud automations select no tools by default so you can allow only what the task requires. Local automations follow the configured agent and [permission level](/docs/agents/concepts/trust-and-safety.md#permission-levels-and-autopilot-mode) without bypassing organization policies.

* **Separate local and cloud controls.** Local approval rules and [agent sandboxing](/docs/agents/concepts/trust-and-safety.md#agent-sandboxing) settings don't configure [product.prodname_github]'s cloud execution environment.

* **Disable triggers and stop runs separately.** Closing VS Code doesn't disable cloud triggers. Disable an automation to prevent future runs, and stop an active run separately if it is already in progress. Stopping doesn't undo completed actions.

Scheduled and event-triggered runs consume usage under the applicable local model plan or [product.prodname_github] automation service terms. Scope triggers and schedules deliberately so noisy repository activity doesn't generate unexpected runs.

## Related resources

* [Create and manage agent automations](/docs/agents/run/automations.md)
* [Trust and safety](/docs/agents/concepts/trust-and-safety.md)
* [Sessions and chats](/docs/agents/concepts/sessions.md)


---
# DOCUMENT_SOURCE: microsoft_vscode-docs::docs/agents/concepts/context.md
- **CANONICAL_URL**: https://code.visualstudio.com/docs/agents/concepts/context
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode-docs/main/docs/agents/concepts/context.md
- **SHA256_FINGERPRINT**: `05381b6a7feda837d37bde6399429a4dffd6399d4c52088d241fd70b1ec72644`
- **LAST_VERIFIED_UTC**: 2026-12-17T17:47:35.718089+00:00
---

**MetaDescription**: Understand AI context, conversation history, instructions, and memory in VS Code.

# Understand context in AI agents

Context is the information available to an AI agent and its language model while they work on your request. It can include conversation history, files from your workspace, tool outputs, custom instructions, and references you add to your prompt.

The language model reasons over this information to decide what to say or do next. The agent can use [tools](/docs/agents/concepts/tools.md) to gather more context, take actions, and evaluate the results. This article explains how VS Code assembles and discovers context, and how to work within context window limits.

## Why context matters

A prompt with relevant files, clear instructions, and focused history produces better results than a vague prompt with no context. The language model can only reason over information included in its current context.

You don't need to identify every relevant file before you start. During the [agent loop](/docs/agents/concepts/agents.md#agent-loop), the agent can search your workspace, read files, run commands, and add the results to the context for its next step. Explicit references are useful when you already know which information the agent should consider.

Conversation history is scoped to a chat and isn't automatically shared with other chats or sessions. Context can be passed explicitly, such as in a delegated task or a [handoff](/docs/agents/concepts/sessions.md#hand-off-a-session). Persistent sources, such as [custom instructions](/docs/agent-customization/custom-instructions.md) or [agent memory](/docs/agents/concepts/agents.md#memory), can also provide information across conversations.

## Context, knowledge, and memory

Several sources help an agent respond, but they have different lifetimes:

| Source | What it provides | What persists |
|--------|------------------|---------------|
| **Model training** | General capabilities and knowledge learned before your request. | The model's trained knowledge is separate from your chat. It doesn't automatically include your project. |
| **Current context** | Information included in a particular model request, such as your message, files, and tool results. | Later requests need to include that information again, or retrieve it when needed. |
| **Conversation history** | The discussion and tool activity in the current chat. | Saved history can outlast a request, but the model only sees the portion included in its context, which can be summarized. Other chats don't automatically inherit it. |
| **Custom instructions** | Reusable guidance, such as project conventions and test commands. | Instructions remain in their configured source and apply when the harness discovers and includes them. |
| **Memory** | Selected preferences or project facts stored separately from the conversation. | Retention and sharing depend on the memory system. A saved fact must be retrieved to inform a response. |

Adding context is not the same as training a model. Correcting an answer can guide later responses while that correction remains in context, but doesn't by itself update the trained model or establish memory in other chats. Separate provider policies govern data retention and use for training. See [where information goes](/docs/agents/concepts/trust-and-safety.md#where-information-goes).

For example, put a required project test command in [custom instructions](/docs/agent-customization/custom-instructions.md) rather than relying on an earlier chat. Use [memory](/docs/agents/run/memory.md) for supported preferences and reusable facts, and review saved information for accuracy.

### How memory differs from custom instructions

[[copilot.copilot_memory]](/docs/agents/run/memory.md#copilot-memory) stores facts in two scopes with different audiences:

* **User memory**: personal coding and workflow preferences that follow your account across repositories.
* **Repository memory**: codebase conventions backed by code citations and shared with collaborators who have access to the repository.

Saved memories are validated against the codebase over time, and unused memories are deleted automatically after 28 days. Keep personal preferences and emerging observations in memory, and promote stable, team-reviewed standards into source-controlled [custom instructions](/docs/agent-customization/custom-instructions.md) so they stay versioned with the code.

## How VS Code assembles context

Each time the agent sends a request to the language model, VS Code assembles a prompt from multiple sources:

![Diagram showing the context window as a container with seven layers: system instructions, customizations, user message, conversation history, implicit context, explicit references, and tool outputs, with an arrow sending the assembled prompt to the language model.](../images/concepts/context-assembly.png)

* **System instructions**: built-in guidelines that define the agent's behavior.
* **Customizations**: AI customizations you set up, including custom agents, skills, and custom instructions.
* **User message**: the current request or follow-up message you send to the agent. This is one part of the full prompt sent to the model.
* **Conversation history**: the messages exchanged so far in the current chat.
* **Implicit context**: editor information, such as the active file or selection, when the interface, harness, and context settings include it.
* **Explicit references**: files, editor context, web content, and other sources you reference with `#`-mentions.
* **Tool outputs**: results from file reads, terminal commands, codebase search results, and other tool calls during agent sessions.

The context changes as the agent works. For example, the output of a code search can lead the agent to read a file, and that file can then inform the next model request. Information that isn't included in a request is unavailable to the model, but the agent can use tools to discover and add more information.

The agent can also retrieve context from external services through [Copilot connectors](/docs/agent-customization/copilot-connectors.md) `feature(copilot-connectors)` or other MCP tools. Connecting a service doesn't automatically load its data into the context. Results become tool output when an agent retrieves them.

The order of these layers also affects [prompt caching](/docs/agents/concepts/language-models.md#prompt-caching). Stable early layers, such as system instructions, customizations, and enabled tool definitions, form a reusable prefix across turns in a session, whereas changing them mid-conversation can force the model provider to reprocess more input tokens.

## Workspace indexing

VS Code uses a semantic index to find code by meaning rather than only by exact keywords. The index helps the agent locate relevant snippets quickly, especially in a large codebase. It doesn't add your entire workspace to every model request.

VS Code builds and maintains the index automatically. If a semantic index isn't available yet, the agent can still find context by using text search, file search, and language intelligence.

Learn more about [workspace indexing](/docs/agents/reference/workspace-context.md).

## Implicit context

VS Code can use your editor activity to provide context to a request or suggest an attachment. This behavior depends on the interface, harness, and context settings:

* In the Chat view, the active file, notebook, or selected text can provide editor context.
* Agent Host sessions, such as Copilot, can receive active editor context automatically in the Chat view.
* In the Agents window, implicit editor context is off by default. Add the files or project context that the request needs.
* In deprecated Local harness sessions `feature(local-harness)` with default context settings, **Ask** includes active editor context, while **Agent** suggests the active file as an attachment and includes selected text.

A suggested attachment isn't the same as an explicitly attached file. When a source is important, [add it to the request](/docs/chat/copilot-chat-context.md#add-files-and-folders-as-context) instead of assuming that an open editor supplies the full file. The agent can also gather more context through its tools.

## Explicit context

Add explicit context when you want to ensure that the agent considers a specific file, folder, symbol, image, web page, or other source. Type `#` in the chat input to choose a context item, or select **Add Context** (`+` icon) in the chat input field.

Explicit context guides the agent toward relevant information but still counts toward the context window. Add only the sources that help the agent complete the current task. Learn more about [adding context to chat](/docs/chat/copilot-chat-context.md).

> [!TIP]
> Providing focused context up front might reduce the searches and file reads the agent needs, which can lower AI credit use. Avoid adding unrelated or large sources because they also consume context window tokens. Learn more about [optimizing AI credit usage](/docs/agents/guides/optimize-usage.md).

## Context window and compaction

The context window is the maximum amount of information a language model can process in one request. The user message, conversation history, instructions, referenced files, and tool outputs all use space in this window.

When a conversation approaches the limit, VS Code automatically compacts older parts of the conversation into a summary. Compaction makes room for new information, but details from earlier messages might be summarized or omitted. You can also enter `/compact` in the chat input to compact the conversation manually.

To start with fresh conversation history while keeping the same workspace and code changes, [create another chat in the session](/docs/agents/run/sessions/manage-sessions.md#run-multiple-chats-in-a-session), where supported. Start a new session for an unrelated task or a different project. Neither action removes saved files, applicable custom instructions, or persistent memory. If an instruction should apply across conversations, store it in [custom instructions](/docs/agent-customization/custom-instructions.md). Learn more about [managing conversation context](/docs/agents/run/sessions/manage-sessions.md#compact-conversation-context).

## Context isolation with subagents

An agent can delegate a focused task to a [subagent](/docs/agents/concepts/agents.md#subagents) that works in its own context and returns a result. This keeps intermediate work separate from the main conversation. Compaction, by contrast, summarizes content already in that conversation.

Context isolation is not code isolation. It doesn't by itself create a separate worktree or sandbox. An agent's access to files and tools depends on the [execution environment](/docs/agents/concepts/agent-harnesses.md#relate-execution-environments-and-code-isolation) and [permission controls](/docs/agents/concepts/trust-and-safety.md).

Learn how to [delegate work to subagents](/docs/agents/run/subagents.md).

## Working effectively with context

* **Describe the goal and constraints.** Explain the outcome you want and any requirements the agent should follow.
* **Let the agent discover context.** The agent can search your workspace and read related files as it works. You don't need to attach the entire codebase.
* **Reference important sources.** Explicitly add files, symbols, errors, or documentation that the agent must consider.
* **Keep each conversation focused.** Use a new chat for related work that doesn't need the current history, or a separate session for an unrelated task.

### How context improves a response

Consider asking an agent to explain how authentication works in your project.

With an ambiguous request:

```prompt
How does authentication work?
```

An agent with workspace search tools can look for authentication code, but this request doesn't identify the part of the system or the outcome you care about. It might search broadly or ask you to clarify.

After attaching `src/auth.ts` to the request as context:

```prompt
Explain the authentication flow and identify where tokens are validated.
```

The referenced file gives the agent a starting point, and the request identifies what to explain. The agent can then search for related code and ground its answer in specific functions and configuration values. Attaching the file focuses discovery; it isn't a prerequisite for the agent to search your workspace.

## Related resources

* [Language models](/docs/agents/concepts/language-models.md)
* [Prompt examples](/docs/agents/guides/prompt-examples.md)
* [Context engineering guide](/docs/agents/guides/context-engineering-guide.md)


---
# DOCUMENT_SOURCE: microsoft_vscode-docs::docs/agents/concepts/customization.md
- **CANONICAL_URL**: https://code.visualstudio.com/docs/agents/concepts/customization
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode-docs/main/docs/agents/concepts/customization.md
- **SHA256_FINGERPRINT**: `65ea73cac2e11a06e117a1781e01e5aef3364b71af7cafd90ad592a0bf394dd9`
- **LAST_VERIFIED_UTC**: 2026-12-17T17:47:35.722223+00:00
---

**MetaDescription**: Compare agent customization types and understand their scope and behavior in VS Code.

# Understand agent customization

AI models have broad knowledge, but that knowledge isn't a substitute for your project's current requirements or your organization's internal practices. Agent customization adapts an agent to your environment by adding persistent context, repeatable workflows, specialized roles, external tools, and deterministic controls.

Focused customizations reduce repeated prompting and corrective work, which can help reduce [AI credit usage](/docs/agents/guides/optimize-usage.md). Keep guidance relevant because loaded content also consumes space in the model's context window.

This article explains how customization types differ, when they apply, and what they can and can't control. Use it to choose the right building blocks for your workflow. To install, create, and verify a customization, see [Customize agents for your workflow](/docs/agent-customization/overview.md).

Follow a hands-on tutorial to discover the customization options and configure them for your project.

* [Customize AI for your project](/docs/agents/guides/customize-copilot-guide.md)

## Customization building blocks

Each customization type contributes something different to the agent's work:

| Type | What it contributes |
|------|---------------------|
| [Instructions](/docs/agent-customization/custom-instructions.md) | Standing guidance, such as coding conventions, supplied in files like `AGENTS.md`. Instructions can apply broadly or to particular files or tasks. |
| [Skills](/docs/agent-customization/agent-skills.md) | Task-specific workflows with instructions, scripts, and supporting resources. |
| [Custom agents](/docs/agent-customization/custom-agents.md) | Specialized roles with their own instructions and tool configuration. An agent can use skills as part of its work. |
| [Tools and integrations](/docs/agents/run/tools.md) | Capabilities to query systems or take actions. Connect external services through [MCP servers](/docs/agent-customization/mcp-servers.md) or managed [Copilot connectors](/docs/agent-customization/copilot-connectors.md) `feature(copilot-connectors)`. |
| [Hooks](/docs/agent-customization/hooks.md) | Code that the harness runs at configured events, without relying on the model to request it. |
| [Canvases](/docs/agents/run/canvases.md) `feature(canvases)` | Interactive visual surfaces provided by canvas extensions that let you and an agent inspect and edit structured views alongside chat. |
| [Plugins](/docs/agent-customization/agent-plugins.md) | Bundles of related customizations, including skills, agents, hooks, MCP servers, or canvas extensions, for installation and sharing. [Marketplaces](#marketplaces-and-reusable-customizations) help you discover them. |

Skills can come from project or personal files, marketplaces and plugins, extensions, or MCP servers `feature(mcp-skills)`. Their source doesn't change their role as task-specific guidance. See [Where skills come from](/docs/agent-customization/agent-skills.md#where-skills-come-from) for source and harness requirements.

For saved prompts that you invoke explicitly, [prompt files](/docs/agent-customization/prompt-files.md) are available in Local harness sessions `feature(local-harness)` only.

You don't need a customization for a one-time requirement. Add it to the current request instead. When a problem repeats, [choose the smallest useful customization](/docs/agent-customization/overview.md#choose-how-to-customize).

## How customizations combine

Multiple customizations can contribute to the same task. For example, when you ask the agent to add a checkout button:

* **Project instructions** specify which design-system components and TypeScript conventions to use.
* A **component-building skill** provides the workflow and templates for creating the component and its tests.
* A configured **post-edit hook** runs the project's formatter after file edits.

The instructions guide the implementation within the skill's workflow. The hook handles formatting without relying on the agent to remember that step.

Instructions, skills, and custom agents can all contain guidance. Keep shared project conventions in instructions, task-specific steps in skills, and role-specific guidance in custom agents. Avoid repeating the same rules across them, which makes updates harder and can introduce contradictions.

Use custom instructions for reviewed, source-controlled requirements that every contributor should follow, rather than relying on [agent memory](/docs/agents/concepts/context.md#how-memory-differs-from-custom-instructions) for team standards.

## Model-driven vs. deterministic behavior

**Model-driven behavior** depends on the model interpreting and following guidance. Even when guidance is loaded into context, the model can misunderstand, partially follow, or ignore it. Instructions are not enforcement.

**Deterministic behavior** is triggered or enforced by harness code, rather than relying on the model to comply. The distinction depends on which part of a customization you use:

| Customization | How behavior is controlled |
|---------------|----------------------------|
| **Instructions and skills** | Model-driven guidance. Loading instructions or invoking a skill doesn't guarantee that the model follows every rule, completes every step, or runs a bundled script. |
| **Custom agents** | Mixed. Role instructions are model-driven. Supported tool restrictions are applied by the harness, subject to [harness compatibility](/docs/agents/reference/custom-agent-file-reference.md#harness-compatibility). |
| **Tools and integrations** | Model-driven invocation. The model chooses whether to call a tool and supplies its arguments. If permitted, the tool executes its implementation. |
| **Hooks** | Deterministic triggering. The harness runs the hook when its configured event occurs and its execution conditions are met, without the model requesting it. |
| **Plugins** | Each bundled component keeps its own behavior. Packaging guidance in a plugin doesn't make it enforced. |

For example, an instruction to 'run the formatter after editing' can be ignored. A configured post-edit hook triggers the formatter without relying on the model to remember that instruction.

Deterministic triggering doesn't guarantee success or identical results. Hook execution still depends on discovery, enablement, trust, filters, timeouts, and error handling. Review actual tool and hook activity rather than relying only on the model's response.

Neither instructions nor hooks alone establish a security boundary. Hooks also differ from [agent automations](/docs/agents/concepts/automations.md): a hook runs deterministic code at a lifecycle event inside an active turn, whereas an automation starts a new agent run on demand, on a schedule, or on a repository event.

## Customization scope

Customization scope describes where a customization is defined or installed and how it is shared. A session can combine personal preferences, project-specific guidance, and organization-wide workflows. Scope alone doesn't determine whether a customization reaches the session or is used for a particular request.

### Personal and shared customizations

The same customization type can exist at different scopes, depending on harness support:

* **User**: defined in a user's configuration and available across workspaces that use it.

* **Workspace or repository**: stored with the project and shared with contributors through source control.

* **Organization**: managed centrally and made available across repositories, where supported.

Applicable customizations are additive: personal, project, and organization guidance can apply together. They can also conflict, for example if they require different test frameworks. There is no universal override order across harnesses and customization types.

Repository customizations can be shared and versioned with the project. Personal customizations are stored separately from that project.

Company-shared plugins and file-based skills still need to be installed or placed in a supported location for the selected harness.

Through managed policies, an organization can enforce limits on tools, MCP servers, and approvals. Customizations can't override those limits. See [enterprise AI controls](/docs/enterprise/manage-ai-settings.md).

### Which customizations reach a session

The harness determines which customization types, formats, and locations it supports. The workspace supplies project customizations, while personal configuration can differ across harnesses and machines. A customization available in one session isn't necessarily available in another.

Start with the [Agent Customizations editor](/docs/agent-customization/overview.md#agent-customizations-editor) for the **selected session**. It shows discovered customizations, including disabled items. Switching sessions can change what appears. See [reuse customizations across harnesses](/docs/agent-customization/overview.md#reuse-customizations-across-harnesses) before adapting an existing setup.

For remote and multi-device workflows, the machine running the harness supplies its native configuration, and a connected client can contribute additional supported customizations. Reconnecting from another device doesn't replace the host's configuration, but client contributions can differ.

The diagram shows how user, workspace, organization-shared, and client-supplied customizations contribute to a session.

![Diagram of two workspaces with user, workspace, and organization-shared customizations, plus instructions and tools supplied by a connected laptop to the selected frontend session.](../images/concepts/customization-sources.svg)

For setup, see [manage customizations for remote sessions](/docs/agent-customization/overview.md#manage-customizations-for-remote-sessions).

### When available customizations are used

Enablement controls whether a customization is turned on globally, for a workspace, for a harness, or for a session, where those choices are supported. It doesn't change where the customization is stored.

Even when enabled, a customization isn't necessarily used for every request. Always-on instructions are included in each request, while conditional instructions depend on matching files or tasks. A skill is loaded when invoked or selected, and a tool is called when needed.

Editing a shared definition can affect other sessions that read it, even when the edit starts from one session's customization editor. See [what a change affects](/docs/agent-customization/overview.md#understand-what-a-change-affects).

## Marketplaces and reusable customizations

You don't need to author every customization yourself. Marketplaces help you discover existing workflows and integrations from community publishers or your organization.

Plugin marketplaces are catalogs of plugins. Adding a marketplace makes its plugins available to browse. Installing a plugin makes its supported customizations available to your harness.

A marketplace is a discovery and distribution mechanism, not another customization type. Installed components keep their own activation rules. Review the publisher, included files, and setup requirements before installation, then test the result in your workflow.

The Agent Customizations editor provides a unified marketplace experience (Preview). Available sources depend on the harness and organization policy. See [discover and install existing customizations](/docs/agent-customization/overview.md#discover-and-install-existing-customizations-preview).

## Related resources

* [Customize agents for your workflow](/docs/agent-customization/overview.md)
* [Configure AI for your codebase](/docs/agents/guides/customize-copilot-guide.md)


---
# DOCUMENT_SOURCE: microsoft_vscode-docs::docs/agents/concepts/language-models.md
- **CANONICAL_URL**: https://code.visualstudio.com/docs/agents/concepts/language-models
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode-docs/main/docs/agents/concepts/language-models.md
- **SHA256_FINGERPRINT**: `8a76948bf4a9f04dfdc2b5509cf45a4d968418600890b006065f9ed9bdc53a97`
- **LAST_VERIFIED_UTC**: 2026-12-19T04:31:02.702893+00:00
---

**MetaDescription**: Understand language models, tokens, context limits, and model choices for AI tasks in VS Code.

# Understand language models

Visual Studio Code uses large language models (LLMs) to power its AI features. A model interprets the information provided to it and generates a response, such as an explanation, code, or a request to use a tool.

This article explains what models can and can't do, how tokens and context limits affect your work, and how to balance quality, speed, and cost when choosing a model. For setup steps, see [choose and configure language models](/docs/agent-customization/language-models.md).

## How language models work

A language model generates a response based on patterns learned during training and the information in its current input, or **prompt**. In VS Code, the full prompt includes more than the message you type: it can contain conversation history, file contents, tool outputs, and custom instructions. Some models also accept images and other input formats.

Language models don't execute code or access files directly. Instead, they generate text that the [agent loop](/docs/agents/concepts/agents.md#agent-loop) interprets as actions. When a model requests a tool call, VS Code executes the tool and feeds the result back to the model for the next iteration.

Some key characteristics of language models include:

* **Nondeterministic**: the same prompt can produce different results. A successful response once doesn't guarantee the same result on another attempt.
* **Context-dependent**: the quality of the response depends on the quality and relevance of the [context](/docs/agents/concepts/context.md) provided in the prompt.
* **Limited training knowledge**: training doesn't automatically include your current codebase or the latest API changes. Tools can retrieve current information for the model to use.
* **Fallible**: a model can produce a confident but incorrect answer, sometimes called a hallucination, even about familiar topics or code it has read. Tool results help ground an answer in evidence, but don't guarantee correctness.

Review explanations against their sources and validate generated code. A convincing response or a detailed reasoning summary is not a substitute for checking the result.

Many language models accept images alongside text as input. In Copilot sessions, generating or editing images uses a separate dedicated image-generation model with its own configuration and AI credit usage. Learn how to [generate and edit images](/docs/chat/chat-overview.md#generate-and-edit-images).

## Tokens

Models process text in units called **tokens**. A token can represent a word, part of a word, punctuation, or another piece of text. Token counts are not the same as word or character counts and vary by model.

Input tokens represent information sent to the model. Output tokens represent what it generates. Tokens help measure both the model's [context limits](#context-window) and the [cost of requests](#ai-credits-and-model-costs).

One user request can trigger many model requests as the agent reads files, calls tools, and checks results. Each step can process additional tokens.

## Context window

The context window is the amount of information a model can process in a single request, measured in tokens. Instructions, conversation history, file contents, tool outputs, and your message consume that budget, and room is also needed for the response. The available input and output limits depend on the model.

A larger window can accommodate more information, but doesn't automatically include your whole repository or guarantee that the model uses every detail correctly. Focused, relevant context still matters.

As a conversation approaches its limit, supported harnesses compact older content into a summary to make room. Learn more about [how VS Code assembles and compacts context](/docs/agents/concepts/context.md#context-window-and-compaction).

## Prompt caching

Some model providers can reuse an unchanged prefix from an earlier request in the same session instead of processing all those input tokens again. Prompt caching is provider and model dependent, and when it hits it can reduce both latency and input token cost.

Because caching matches from the beginning of the assembled prompt, changes to earlier components reduce how much of the prefix stays reusable. Switching models, editing shared instructions, or adding and removing MCP tools mid-session can trigger a cache miss on the next turn. Choose session options and required tools up front when practical, while still prioritizing response quality and task correctness over cache hit rate.

To inspect cache reuse, token counts, and request duration, use the [Cache Explorer](/docs/agents/agent-troubleshooting/cache-explorer.md), [Agent Debug Logs](/docs/agents/agent-troubleshooting/chat-debug-view.md), or [OpenTelemetry monitoring](/docs/agents/guides/monitoring-agents.md).

## Thinking and reasoning

Some models use additional computation, often called **thinking** or **reasoning**, before producing a response. This can help with tasks that require comparing approaches or working through several dependent steps.

Reasoning can be useful for multi-step debugging, architectural planning, and complex refactoring. For a small edit or straightforward question, extra reasoning might add time and cost without improving the result. It does not remove the need for review.

### Thinking effort

Thinking effort controls how much reasoning a supported model can apply to a request. Higher effort can help with complex problems, but is not a guarantee of higher quality. Lower effort can reduce latency and token usage.

The available effort levels and their default values vary by model and provider. Some models also support *adaptive thinking*, where the model dynamically decides whether and how much to reason based on the complexity of each request, rather than always using a fixed thinking budget.

VS Code sets default effort levels based on evaluations and online performance data, and has adaptive reasoning enabled where supported. For most use cases, the defaults work well without changes.

### Thinking tokens

Models that use thinking tokens spend part of their generation on reasoning rather than the final answer. A visible thinking summary isn't necessarily the full reasoning output. How these tokens affect context limits and billing varies by model and provider.

Learn how to [configure the thinking effort level](/docs/agent-customization/language-models.md#configure-thinking-effort-and-context-size) in VS Code.

## Choose the right model

Get a starting recommendation based on your task, time, and usage budget.

* [Choose a model for your task](/docs/agents/guides/choose-a-model.md)

Each model balances speed, reasoning depth, context size, and cost differently. As a general guideline:

* **Fast models** fit quick code edits, boilerplate generation, and straightforward questions.
* **Reasoning models** excel at complex refactoring, architectural decisions, multi-step debugging, and tasks that require analyzing trade-offs.
* **Large context models** accommodate more source material or conversation history. The agent still needs to find and include the relevant information.

You can select an individual model, let [Copilot Fusion](#copilot-fusion) or [Auto](#auto-model-selection) choose models, or define a [model router](#model-routers) with your own preferences.

For a starting recommendation, task-specific model recommendations, and guidance on when to switch, see [Choose a model for your task](/docs/agents/guides/choose-a-model.md). For setup steps, see [Change and configure models](/docs/agent-customization/language-models.md#options-for-choosing-a-model).

### Auto model selection

Auto model selection in GitHub Copilot routes each request to a single model based on task complexity and availability. It respects your organization's [model access settings](https://docs.github.com/en/copilot/how-tos/use-ai-models/configure-access-to-ai-models) and avoids models excluded by administrator or data-residency policies.

In [Copilot harness sessions](/docs/agents/run/agent-harnesses.md#copilot), **Copilot Fusion** replaces **Auto** when offered to your account. Learn how to [use auto model selection](/docs/agent-customization/automatic-model-selection.md#use-auto-model-selection) or read [About Copilot auto model selection](https://docs.github.com/en/copilot/concepts/models/auto-model-selection) in the [product.prodname_github] documentation.

### Copilot Fusion

Copilot Fusion is a model routing and orchestration system rather than an individual model. Standard selects one model for a task. High and Max can coordinate multiple models across passes, such as drafting, critiquing, and revising, and return one final response. Each pass processes tokens, so these additional calls can take longer and consume more [AI credits](#ai-credits-and-model-costs).

Learn how to [use Copilot Fusion](/docs/agent-customization/automatic-model-selection.md#use-copilot-fusion) or read [GitHub Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion) in the GitHub documentation.

### Model routers

`feature(model-routers)`

A model router selects from routes you define for recurring work. Each route describes the requests it should handle and the model to use, with optional thinking effort, context size, and guidance for the agent. Unlike Auto or Fusion, which choose models for you, a router uses your own model choices and routing criteria.

Use a router when you already have model preferences for different tasks and want to reuse them. For example, choose a reasoning model for multi-file changes and a faster model for small edits. Routing and guidance are model-driven, not guarantees about the result or its cost.

Model routers are available for Copilot harness sessions on desktop and are off by default. Learn how to [create and use a model router](/docs/agent-customization/automatic-model-selection.md#use-model-routers).

### AI credits and model costs

GitHub Copilot plans use [AI credits](https://docs.github.com/en/copilot/concepts/billing/usage-based-billing-for-individuals) to measure usage. Consumption depends on the model's rates and the tokens processed, not only the number of messages you send. Check your plan for its allowance and usage limits.

Copilot Fusion High and Max can use multiple model passes for a task, such as drafting, critique, and revision. Each pass contributes to AI credit consumption, so an orchestrated workflow can take longer and use more credits than a single-model request.

Long context, reasoning, and repeated tool-and-model steps can increase usage. Prompt caching can reduce the cost of processing input reused from an earlier request. A lower-cost model isn't always cheaper for the whole task if it needs more retries or corrective work. For practical guidance, see [optimize AI credit usage](/docs/agents/guides/optimize-usage.md).

## Model access, hosting, and BYOK

Model access determines which account or credentials provide a model and how usage is billed. Model hosting determines where the model processes requests. Neither is the same as the [agent harness](/docs/agents/concepts/agent-harnesses.md#model-access) or where the agent edits your code.

* **Subscription and harness accounts:** Access models through a GitHub Copilot plan or another provider account supported by your harness. Selecting a Claude-family model through Copilot does not switch to the Claude harness.
* **Bring your own key (BYOK):** Connect a built-in provider, marketplace extension, or custom API endpoint with your own credentials. That provider's billing, limits, tool-calling capabilities, and data-handling terms apply. BYOK applies to chat and utility tasks and doesn't replace the GitHub Copilot service for inline suggestions or semantic search.
* **Local and on-device models:** Process model requests on your own machine through a local BYOK provider (such as Ollama) or a Copilot-managed [on-device model](/docs/agent-customization/model-providers.md#use-on-device-models) `feature(on-device-models)`. Local model execution doesn't guarantee an offline workflow, because other tools and services can still use the network. See [where information goes](/docs/agents/concepts/trust-and-safety.md#where-information-goes).

For setup steps and supported providers, see [Add model providers and local models](/docs/agent-customization/model-providers.md).

## Related resources

* [Choose and configure language models](/docs/agent-customization/language-models.md)
* [Add model providers and local models](/docs/agent-customization/model-providers.md)
* [Context](/docs/agents/concepts/context.md)


---
# DOCUMENT_SOURCE: microsoft_vscode-docs::docs/agents/concepts/sessions.md
- **CANONICAL_URL**: https://code.visualstudio.com/docs/agents/concepts/sessions
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode-docs/main/docs/agents/concepts/sessions.md
- **SHA256_FINGERPRINT**: `8c68eb80d6922fcfa0a64452ced1df2e6f7f705424740d09703a01e5ed183ea9`
- **LAST_VERIFIED_UTC**: 2026-12-17T17:47:35.724332+00:00
---

**MetaDescription**: Understand sessions and chats in VS Code, and choose when to start a chat, fork, or create a session.

# Understand sessions and chats

A session is the unit of work with an agent in Visual Studio Code. It brings together the workspace, code changes, and execution state for a task. A chat is a conversation within that session, and a session can contain multiple chats when the harness supports them.

This article explains how conversations relate to the workspace and helps you choose between continuing a chat, forking a conversation, and starting a new session. It also distinguishes continuing live work from accessing saved history.

To create and organize sessions, see [Manage agent sessions](/docs/agents/run/sessions/manage-sessions.md).

## What is a session?

A session contains one or more chats. Each chat records your prompts, the agent's responses, the tool calls it makes, and the [context](/docs/agents/concepts/context.md) it accumulates along the way. Its conversation history contributes to the language model's [context window](/docs/agents/concepts/language-models.md#context-window) and isn't automatically shared with other chats or sessions.

Use a session to organize related conversations, follow their progress, and review their combined results.

The session's [execution environment](/docs/agents/concepts/agent-harnesses.md#relate-execution-environments-and-code-isolation) determines where it works on code. Depending on the harness, a session can use a workspace on your machine or a connected host. It can also work inside a Dev Container in either location. A container changes the development environment, not how the session organizes the conversation and task.

## Chats within a session

The session starts with a **main chat**. Where supported, additional conversations appear beneath that session:

| Conversation | Who directs it | Relationship to the other chats |
|--------------|----------------|---------------------------------|
| **Main chat** | You send requests to the agent. | The starting conversation for the session. |
| **Nested session** (additional chat) | You prompt another conversation independently. | An additional chat grouped under the parent session, starting without the other chats' conversation history. |
| **Subagent chat** | An agent delegates a focused task. | The subagent works in its own context and reports a result to the delegating agent. |

Grouping conversations together doesn't automatically share what the agents know. Each chat has its own history. Nested sessions use the parent session's folder or worktree by default, so they can work on the same saved files without sharing the discussion.

Supported nested sessions can use a different folder or worktree, and some harnesses support different agent configurations for each chat. For compatibility and setup, see [run multiple chats in a session](/docs/agents/run/sessions/manage-sessions.md#run-multiple-chats-in-a-session). To delegate work rather than direct another conversation yourself, see [subagents](/docs/agents/run/subagents.md).

For example, you're adding a sign-in form. Use one chat to build the form and another chat in the same session to write tests. The test-writing chat can read the implementation files once they're saved, but it doesn't inherit the first chat's conversation. Include requirements such as rejecting an empty email address in the second chat's prompt, rather than relying on your earlier discussion.

Both chats can edit the same files if they use the same folder or worktree. When you need separate working directories, choose **New Worktree** for a nested session, where supported, or use separate top-level sessions with [worktree isolation](/docs/agents/run/worktrees.md#choose-folder-or-worktree-isolation).

## Choose a new chat, a fork, or a new session

Continue in the same chat when you're working on the same task and its conversation history is still relevant. When you need a separate conversation, choose based on whether you want to retain that history and share the same workspace.

| Choose | When to use it | Conversation history | Workspace and code changes |
|--------|----------------|----------------------|----------------------------|
| [Nested session](/docs/agents/run/sessions/manage-sessions.md#run-multiple-chats-in-a-session) | Work on a related task with a fresh conversation, such as writing tests for the feature another chat is implementing. | Starts without the other chats' history. | Uses the parent session's folder or worktree by default. Supported nested sessions can use another folder or a separate worktree. |
| [Fork a conversation](/docs/agents/run/sessions/manage-sessions.md#fork-a-chat-session) | Explore an alternative approach while retaining the requirements and discussion so far. | Inherits the source conversation up to the fork point. The original conversation remains available. | Can share the original session and worktree. Forking doesn't guarantee separate code changes. |
| [New session](/docs/agents/run/sessions/manage-sessions.md#start-an-agent-session) | Start an unrelated task, work in another project, or choose a separate execution environment or worktree. | Starts without the previous chat's history. | Uses the folder or worktree selected for the new session. |

A fork can open as another chat in the same session or as a new session, depending on the harness. Forking a conversation isn't the same as creating a Git branch or a separate worktree. For example, a fork of a Copilot worktree session continues to use the original worktree.

> [!IMPORTANT]
> Separate conversations don't guarantee separate files. If two chats or sessions use the same folder or worktree, their edits affect the same files. Choose separate worktrees for nested or top-level sessions, where supported, when changes must stay separate. Learn how to [choose where an agent makes changes](/docs/agents/run/worktrees.md#choose-folder-or-worktree-isolation).

Sessions can run in parallel and keep running when you switch between them.

## Change review and recovery

Agents save file edits directly to the session folder or worktree so that builds, tests, and running apps use the updated files immediately. Where supported, working-set **Keep** and **Undo** controls manage pending review of supported file-edit tool changes. They aren't Git staging, and they don't track files modified by terminal commands, scripts, or external tools.

Different recovery controls affect conversation history, workspace files, and external side effects differently:

| Control | Conversation history | Workspace files | Terminal or external actions |
|---------|----------------------|-----------------|------------------------------|
| [**Steer**, **Queue**, or **Stop and Send**](/docs/chat/chat-overview.md#send-messages-while-a-request-is-running) | Redirects, queues, or cancels the active turn. | Keeps edits that already completed. | Doesn't reverse completed commands or external requests. |
| [**Undo** (working set)](/docs/agents/run/review-code-edits.md#review-pending-edits-with-the-working-set) | Unchanged. | Reverts tracked pending edits. | Doesn't reverse terminal or external actions. |
| [**Restore Checkpoint**](/docs/agents/run/review-code-edits.md#restore-a-checkpoint) | Rewinds to the selected earlier turn. | Restores affected workspace files to that point. | Doesn't reverse terminal commands or changes to external services. |
| [**Fork**](/docs/agents/run/sessions/manage-sessions.md#fork-a-chat-session) | Copies conversation history up to the fork point into a new branch of discussion. | Leaves files unchanged and can share the original folder or worktree. | Doesn't affect completed actions. |

Learn more in [Review and revert agent changes](/docs/agents/run/review-code-edits.md) and [Get an agent back on track](/docs/agents/guides/get-agent-back-on-track.md).

## Sessions across surfaces

You can access and continue the same live **Copilot**, **Claude**, or [Agent Host **Codex**](/docs/agents/run/agent-harnesses.md#codex) session in the [Chat view](/docs/agents/run/chat-view.md) and the [Agents window](/docs/agents/run/agents-window.md). Switching between these interfaces doesn't create a session, fork the conversation, or change its harness, workspace, or worktree.

Availability depends on the [harness requirements and organization policies](/docs/agents/run/agent-harnesses.md#requirements-and-setup). Navigation and management controls differ between interfaces.

> [!NOTE]
> **For Local harness sessions:** `feature(local-harness)` Use the Chat view in an editor window. These sessions aren't available in the Agents window. Sessions from the OpenAI Codex extension are also editor-only.

Some sessions created in other applications can also be discovered and continued in VS Code. See [view sessions from other applications](/docs/agents/run/sessions/manage-sessions.md#view-sessions-from-other-applications) for supported integrations.

## Hand off a session

Handoff continues ongoing work with a different agent configuration and carries the full conversation history and context with it. A handoff can change the [harness](/docs/agents/concepts/agent-harnesses.md), execution environment, or agent role. Use handoff when another configuration is a better fit for the next part of the task.

For example, use the [Plan agent](/docs/agents/run/planning.md) to produce a reviewed plan, then hand off to an implementation agent. To work in a [cloud session](/docs/agents/run/cloud-sandbox-sessions.md), start a separate session because cloud sessions don't receive local-session handoffs.

Learn how to [hand off an ongoing session](/docs/agents/run/agent-harnesses.md#continue-with-a-different-harness), including transitioning from Local harness sessions `feature(local-harness)`.

## Remote and synced sessions

A session doesn't have to run on your local machine, and it doesn't have to stay on one device. Choose an option based on where code should execute and whether you need live continuation or read-only history:

| Option | Where code and tools run | Live continuation | Host requirement |
|--------|--------------------------|-------------------|------------------|
| **Local on your machine** | Your computer (folder, worktree, or local Dev Container). | Yes, in VS Code on that machine. | Your computer and owning app must stay running. |
| [**[copilot.github_environments_caps]**](/docs/agents/run/remote-agent-sessions.md#github-environments) | Your registered host machine. | Yes, across supported Copilot clients (desktop, web, CLI, mobile). | The registered host and Agent Host must stay online. |
| [**SSH or dev tunnels**](/docs/agents/run/remote-agent-sessions.md#choose-how-to-connect) | The remote SSH or tunnel host (or its Dev Container). | Yes, from VS Code (dev tunnels also support the browser-based Agents window). | The remote host must stay online and reachable. |
| [**Cloud sessions**](/docs/agents/run/cloud-sandbox-sessions.md) `feature(cloud-sessions)` | Managed cloud infrastructure. | Yes, by reopening the existing cloud session. Doesn't migrate an existing local chat. | Managed by the service. Your local machine can be offline. |
| [**Session sync**](/docs/agents/run/sessions/session-history.md) `feature(session-sync)` | Runs locally and uploads history to [product.prodname_github]. | Read-only history and search across devices. Combine with [copilot.github_environments] on the same machine for live continuation without duplicates. | None for viewing past history. |

Saved history and live execution are different. Access to a conversation doesn't mean its agent is still running or its workspace is available. For work on your own machine, the host must remain running. For cloud sessions, the service manages the environment's lifetime. See [session lifetime and client dependencies](/docs/agents/concepts/agent-host.md#session-lifetime-and-client-dependencies) for the architecture details.

## Close a chat or finish work

Closing a tab only hides the chat from view, archiving or marking a session done moves completed work out of the active list while keeping its history, and deleting permanently removes the conversation. These actions organize conversation history and are not substitutes for reviewing code or stopping active work.

For exact steps and worktree or container cleanup behavior, see [Finish and restore sessions](/docs/agents/run/sessions/manage-sessions.md#finish-and-restore-sessions).

## Related resources

* [Manage agent sessions](/docs/agents/run/sessions/manage-sessions.md)
* [Agent harnesses](/docs/agents/concepts/agent-harnesses.md)
* [Agents](/docs/agents/concepts/agents.md)


---
# DOCUMENT_SOURCE: microsoft_vscode-docs::docs/agents/concepts/tools.md
- **CANONICAL_URL**: https://code.visualstudio.com/docs/agents/concepts/tools
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode-docs/main/docs/agents/concepts/tools.md
- **SHA256_FINGERPRINT**: `512b235630c3900aa82df8ec78c940a8f76bc32963ba2b4925f54cfee8fdb057`
- **LAST_VERIFIED_UTC**: 2026-12-17T17:47:35.781032+00:00
---

**MetaDescription**: Understand how tools let AI agents act in VS Code, including built-in, MCP, and extension tools.

# Understand tools in AI agents

A tool is a capability that lets an [agent](/docs/agents/concepts/agents.md) gather information or take an action. Without tools, a [language model](/docs/agents/concepts/language-models.md) can only generate text. With tools, an agent can read files, edit code, run terminal commands, search your codebase, and connect to external services.

When the agent uses a tool, it makes a **tool call** with the inputs that the tool needs. The tool runs and returns **tool output**, which becomes part of the [context](/docs/agents/concepts/context.md) for the next step in the [agent loop](/docs/agents/concepts/agents.md#agent-loop).

This article explains how tools fit into the agent loop, the origins and capability classes of tools in VS Code, where tools run, and how you control their use.

## Tools in the agent loop

For example, when you ask an agent to fix a failing test, it might:

1. Call search and file-reading tools to find the test and related code.
1. Use the returned file contents to decide what to change.
1. Call an editing tool to apply the change.
1. Call the terminal tool to run the test.
1. Use the test output to decide whether the task is complete or another change is needed.

Each call gives the agent new information or changes the development environment. Depending on your [permission level](/docs/agents/run/approvals.md#permission-levels), VS Code might ask you to approve a tool call before it runs.

## Types of tools

VS Code supports three types of tools:

* **Built-in tools**: tools supplied for common development tasks, like reading and writing files, running terminal commands, and searching your codebase. Which tools are available depends on the harness and interface.
* **MCP tools**: tools provided by [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) servers, an open standard for connecting AI models to external tools and data sources. MCP tools can come from servers you [configure directly](/docs/agent-customization/mcp-servers.md), managed [Copilot connectors](/docs/agent-customization/copilot-connectors.md) `feature(copilot-connectors)`, or servers bundled in [agent plugins](/docs/agent-customization/agent-plugins.md). MCP servers can run locally on your machine or be hosted remotely. Use MCP tools to connect to databases, APIs, and other external services.
* **Extension tools**: tools contributed by VS Code extensions through the Language Model Tools API. Extension tools integrate deeply with the editor and are available when you install the extension.

An MCP server can also supply [skills](/docs/agent-customization/agent-skills.md#use-skills-from-an-mcp-server) `feature(mcp-skills)` in Copilot harness sessions: tools provide actions the agent can take, while skills provide workflow instructions.

### Connect external services

[Copilot connectors](/docs/agent-customization/copilot-connectors.md) `feature(copilot-connectors)` are [product.prodname_github]-managed connections that add MCP tools to your agent. For example, connect Microsoft Learn Docs so the agent can retrieve official documentation while working on a task.

Use a connector for a supported service when you want a managed connection, an [MCP server](/docs/agent-customization/mcp-servers.md) for a custom integration, or an [agent plugin](/docs/agent-customization/agent-plugins.md) when the integration is part of a packaged workflow. Connectors require a Copilot harness session. Follow the [connector guide](/docs/agent-customization/copilot-connectors.md) for availability and setup.

## What tools enable

Beyond where a tool comes from, different capability classes change how an agent verifies work and what it can affect:

* **Workspace inspection and execution**: read and search files, apply code edits, and run terminal commands to build, lint, and test changes in the session's environment.
* **Browser feedback loops**: built-in [browser tools](/docs/agents/run/browser-tools.md) let an agent open a web app, interact with elements, read console errors, and inspect screenshots to verify behavior directly. Agent-opened pages use isolated ephemeral sessions, while pages you explicitly share expose your existing cookies and sign-in state.
* **Desktop [copilot.computer_use]**: `feature(computer-use)` lets an agent inspect and interact with desktop applications outside the editor when workspace or browser tools aren't enough. It can run on supported local platforms or inside an isolated [cloud session sandbox](/docs/agents/run/cloud-sandbox-sessions.md#use-computer-use-and-preview-the-desktop-preview).
* **Multi-step execution and orchestration**: experimental [programmatic tool calling](/docs/agents/run/tools.md#chain-tool-calls-with-programmatic-tool-calling-experimental) lets an agent chain dependent tool calls and filter large outputs locally before returning a concise result to the model, reducing round trips and context noise. Supported Agent Host sessions can also [coordinate work across nested or separate sessions](/docs/agents/run/tools.md#coordinate-work-across-sessions).

## Where tools run

In Agent Host sessions, tools fall into two runtime locations:

* **Host-owned tools** run next to the workspace in the session's execution environment, such as on your machine, on a remote host, in a Dev Container, or in the cloud. These tools continue working even if you close an editor window while the host remains running.

* **Client-contributed tools** run in a connected client window, such as tools from installed VS Code extensions or the integrated browser. The Agent Host routes calls back to that window, so these tools require the contributing client to remain connected.

Learn more about [session lifetime and client dependencies](/docs/agents/concepts/agent-host.md#session-lifetime-and-client-dependencies).

## How agents choose tools

By default, the agent chooses from the enabled tools based on your request and the current context. You can give the agent a high-level goal without naming each tool that it should use.

To direct the agent to a specific tool or group of tools, add a `#` reference to your prompt. Learn how to [use tools in a request](/docs/agents/run/tools.md#use-tools-in-a-request).

## Control which tools are available

An available tool comes from VS Code, an installed extension, or an MCP server. To add MCP tools, configure a server, connect a Copilot connector, or install an agent plugin that bundles a server. An enabled tool is one that the agent is permitted to choose for a request.

Limit enabled tools to the capabilities that are relevant to your task. Every enabled tool adds its definition to the prompt, and large tool results consume space in the [context window](/docs/agents/concepts/language-models.md#context-window). A focused set helps the agent choose appropriate tools, reduces the chance of unnecessary actions, and keeps prompt definitions stable for [prompt caching](/docs/agents/concepts/language-models.md#prompt-caching).

Tool selection and how long it persists depend on the harness. Tools can also be configured for a reusable [custom agent](/docs/agent-customization/custom-agents.md). Learn how to [manage available tools](/docs/agents/run/tools.md#manage-available-tools).

An enabled tool isn't automatically approved to run. The agent can request it, but the applicable permission checks still determine whether the call proceeds.

## Tool approval and trust

Tools can edit files, modify your environment, or access external services. VS Code provides controls for reviewing and limiting these actions:

* **Approval prompts**: based on your permission level, a tool call can require confirmation before it runs.
* **URL approval**: controls whether a tool can contact a website. In Copilot sessions, web fetch approves contacting the destination. In deprecated Local harness sessions `feature(local-harness)`, separate prompts verify the request and the returned response content.
* **Permission levels**: the [permissions picker](/docs/agents/run/approvals.md#permission-levels) controls which actions require confirmation (**Manual permissions**, **[copilot.assisted_permissions_caps]**, or **Allow all**). This is separate from [Autopilot mode](/docs/agents/run/approvals.md#autopilot-mode), which controls whether the agent continues across turns without waiting for another prompt.

Review the tool name and inputs before you approve a call. Learn more about [trust and safety](/docs/agents/concepts/trust-and-safety.md).

## Related resources

* [Use tools with agents](/docs/agents/run/tools.md)
* [Manage approvals and permissions](/docs/agents/run/approvals.md)
* [Add MCP servers](/docs/agent-customization/mcp-servers.md)


---
# DOCUMENT_SOURCE: microsoft_vscode-docs::docs/agents/concepts/trust-and-safety.md
- **CANONICAL_URL**: https://code.visualstudio.com/docs/agents/concepts/trust-and-safety
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode-docs/main/docs/agents/concepts/trust-and-safety.md
- **SHA256_FINGERPRINT**: `db86190d4b8202c317bcc240b32dc4f558b015e40d0a7e665b37097a76c9f402`
- **LAST_VERIFIED_UTC**: 2026-12-17T17:47:35.825498+00:00
---

**MetaDescription**: Understand AI limitations, data handling, approvals, and isolation in VS Code.

# Understand trust and safety for AI agents

Agents can change files and act on external systems, so using them requires more than checking the final answer. Visual Studio Code provides controls for limiting actions and reviewing results.

This article explains AI limitations, where information goes, and how approvals, trust, and isolation work together. Use it to understand the protections you need before following the [security setup guidance](/docs/agents/run/security.md).

Understand the control mechanisms and safety considerations for using AI in VS Code.

* [Learn about AI safety](/docs/agents/run/security.md)

## AI limitations to watch for

**Incorrect output.** A model can generate a convincing explanation or code that looks correct but contains bugs, uses deprecated APIs, or misses edge cases. Verify explanations against their sources and test generated code. The agent's report that a task is complete is not proof that it meets your requirements.

**Misunderstood intent.** An agent can choose an unwanted approach or take actions beyond what you intended. Define the scope and success criteria, review plans for complex changes, and redirect the work when needed. Instructions guide behavior, but [aren't enforcement](/docs/agents/concepts/customization.md#model-driven-vs-deterministic-behavior).

**Prompt injection.** Files, tool outputs, and web pages can contain instructions that attempt to redirect an agent. For example, a retrieved document might tell the agent to disregard your request and follow a different workflow. Content retrieved for a task is not automatically a trustworthy instruction, even when it comes from a service you authorized.

Treat AI-generated output as a draft that requires your judgment. For nondeterminism, training knowledge, and context limits, see [language models](/docs/agents/concepts/language-models.md).

## Stay in control

Agents can read files, edit code, run terminal commands, and call external services. VS Code's trust model layers five independent controls so you remain in charge of what reaches your codebase:

1. **Organization policies** set outer limits on harnesses, models, tools, permission levels, and sandboxing on managed devices.
1. **Trust boundaries** require explicit trust for workspaces, extension publishers, MCP servers, and network destinations before code or services run.
1. **Permissions and approvals** determine which tool calls require confirmation before execution.
1. **Agent sandboxing** restricts which file paths and network destinations covered shell and server processes can access at the operating-system level.
1. **Review before integrating** lets you inspect saved diffs and validation results before committing, merging, or creating a pull request.

For approval rules, sensitive-file protection, sandboxing setup, and organization policies, see [AI security in VS Code](/docs/agents/run/security.md).

Always review AI-generated code before committing. Verify that it handles edge cases, follows your project's conventions, and doesn't introduce security issues. Stopping a request or restoring [checkpoints](/docs/agents/run/review-code-edits.md#restore-a-checkpoint) doesn't reverse completed terminal commands, network requests, deployments, or changes to external services.

## Permissions, approvals, and autonomy

Making a tool available, letting it run without asking, and letting an agent continue across turns are separate decisions.

### Permission levels and Autopilot mode

In Copilot sessions, the permission level controls when tool calls pause for your confirmation:

| Permission level | How actions are reviewed |
|------------------|--------------------------|
| **Manual permissions** (default) | You review actions that aren't already permitted by runtime decisions, terminal rules, or saved approvals. Manual doesn't mean every action prompts. |
| **[copilot.assisted_permissions_caps]** | A model evaluates proposed actions against safety guidance and any custom approval instructions you provide, asking you about actions that need review. The reviewer can make mistakes. |
| **Allow all** | Skips ordinary tool confirmations, including for destructive actions. Doesn't override organization policy or expand sandbox restrictions. |

**Autopilot** is a continuation mode, not a permission level. It lets the agent keep working across multiple turns until it determines the task is complete, while still following the session's selected permission level and sandbox restrictions.

Other harnesses have their own approval models rather than sharing Copilot permission levels. [product.prodname_anthropic_claude_short] provides permission modes (from **Ask Before Edits** to **Auto Mode** and **Bypass Permissions**), and [product.prodname_openai_codex_short] provides approval presets (**Default Permissions**, **Auto-Review**, **Full Access**) that combine review behavior with sandbox access. See [approval behavior by harness](/docs/agents/run/approvals.md#how-approvals-work).

### Approval scopes

When you approve a tool call in a Copilot session, you choose how broadly that approval persists:

* **Allow Once** permits only the current call without saving a rule.
* **In this Session** applies to matching requests while you continue or resume the current session.
* **Always Allow** saves the approval for future sessions on the same Agent Host, including after a restart.

[Sensitive-file approval](/docs/agents/run/review-code-edits.md#require-approval-before-sensitive-edits) adds review for supported edits to sensitive files, though it isn't a filesystem restriction and auto-approval modes can bypass it.

### Organization policies

On enterprise-managed devices and plans, administrators can restrict available harnesses, models, tools, permission levels, session sync, and sandboxing through [enterprise AI policies](/docs/enterprise/manage-ai-settings.md). User settings, saved approvals, and customizations can't override organization policies.

### Unattended and external actions

Some capabilities run unattended or reach beyond your project folder and need extra care:

* **[Agent automations](/docs/agents/concepts/automations.md)** run saved prompts on a schedule or repository event without interactive prompting. Validate a manual run first, grant only required tools, and note that local approval and sandbox settings don't configure cloud automations `feature(cloud-automations)`.
* **Desktop [copilot.computer_use]** `feature(computer-use)` can inspect and interact with applications outside your workspace. Review application-access requests and avoid exposing sensitive windows.
* **Shared browser tabs** give an agent access to the tab's existing cookies and sign-in state, unlike isolated agent-opened tabs. Revoke sharing when the task finishes.

## Trust boundaries

VS Code's security model uses trust boundaries to limit the potential impact of untrusted code. Trust must be granted before a boundary is considered trusted. A single trust decision can cover related boundaries, such as a workspace and its MCP server configuration.

* **Workspace**: controls whether VS Code enables features like tasks, debugging, and workspace settings that can execute code from the project. An untrusted workspace runs in [restricted mode](/docs/editing/workspaces/workspace-trust.md), which also disables agents.
* **Extension publisher**: controls whether extensions from a given publisher can be installed and run. VS Code prompts you to [trust the publisher](/docs/configure/extensions/extension-runtime-security.md) before activating their extensions.
* **MCP server**: controls whether an MCP server can start and provide tools. Servers configured in `.vscode/mcp.json` or workspace-root `.mcp.json` inherit Workspace Trust. Servers from other sources can require a [separate MCP server trust decision](/docs/agents/run/manage-mcp-servers.md#mcp-server-trust) and prompt again after configuration changes.
* **Network destination**: [URL approval](/docs/agents/run/approvals.md#url-approval) controls requests to a site. Some editor-managed tools, including Local harness web fetch `feature(local-harness)`, use the [Trusted Domains](/docs/editing/editingevolved.md#outgoing-link-protection) list. Don't assume every harness uses that list or asks you to review the returned content. URL approval and [sandbox network restrictions](/docs/agents/run/agent-sandboxing.md#configure-network-access) are different controls.

Trust permits access or execution; it doesn't certify that every result or action is safe. For configuring and reviewing these decisions, see [AI security in VS Code](/docs/agents/run/security.md).

Authorizing a [Copilot connector](/docs/agent-customization/copilot-connectors.md) `feature(copilot-connectors)` grants access to the connected service. This is separate from approval of individual tool calls. The session's permission and approval settings still determine whether a tool action requires confirmation.

## Where information goes

Working on local files doesn't necessarily mean AI processing stays on your machine. Consider three separate flows:

* **Model requests** include the context supplied to the selected model, such as messages, code snippets, instructions, and tool results. The model can be hosted by a provider even when the agent edits files locally.
* **External tools** communicate with the services they connect to. Tool inputs can send information to a service, and returned content can become context for a later model request.
* **Stored history and memory** can persist beyond the current request. Where they are stored and who can access them depend on the harness, service, and configuration. See [session history](/docs/agents/run/sessions/session-history.md) and [agent memory](/docs/agents/run/memory.md).

Local model execution doesn't by itself make a workflow offline. Connected tools, indexing, and other services can still use the network. A sandbox also isn't a guarantee that no data leaves your machine: permitted network access and tools outside the sandbox have separate controls.

Before sharing work code or sensitive information, review your organization's requirements and the applicable provider's data-handling policies. For GitHub Copilot, see the [GitHub Copilot Trust Center](https://resources.github.com/copilot-trust-center/). Models accessed through other credentials or your own API key follow the applicable provider's terms. VS Code telemetry settings are separate from AI-provider data handling.

## Agent sandboxing

Agent sandboxing uses operating system-level isolation to restrict what terminal commands can access on the machine where they run. Instead of relying solely on approval prompts before each action, sandboxing enforces configured file system and network boundaries.

In Copilot sessions that use the default tools, sandboxing covers shell execution and child processes. It can also cover MCP and language servers started or managed for the session when configured. Built-in and other non-process tools remain outside this process sandbox and use separate permission checks.

Sandboxing and approval answer different questions:

| Control | Question it answers |
|---------|---------------------|
| **Approval** | Can this action run without asking for confirmation? |
| **Sandboxing** | Which resources can this covered process access when it runs? |

Turning on sandboxing doesn't block outbound network access by default. Configure network access separately. For prerequisites, default behavior, and harness differences, see [configure agent sandboxing](/docs/agents/run/agent-sandboxing.md).

### Why sandboxing matters

Approval checks can pause a tool call for review, while runtime decisions and saved approvals can let other calls run automatically. Relying on approval decisions alone has practical limits:

* **Approval fatigue.** Repeatedly approving commands can cause you to pay less attention to what you're approving, especially during long agent sessions.

* **Parsing limitations.** Auto-approval rules use best-effort command parsing. A command matching a rule isn't proof that its effects are safe.

* **Prompt injection.** Malicious content in files, tool outputs, or web pages can attempt to trick the agent into running harmful commands. If you approve without careful review, it might result in unintended actions and security risks.

* **Unintended actions on external services.** Even without malicious intent, an agent with network access can perform actions on your behalf that are difficult to reverse. For example, the agent might provision cloud resources, modify infrastructure settings, push code to a remote repository, or call an API that triggers a deployment or a financial transaction. Blocking outbound connections, or limiting them to required domains where domain filtering is supported, reduces this risk for sandboxed commands.

Sandbox restrictions apply to covered processes even when their actions are auto-approved. If an action needs access outside the sandbox, review that request rather than treating broader access as a routine way to make the task succeed.

### How sandboxing works

Sandboxing enforces two types of isolation on covered processes:

* **File system isolation** limits read and write access to configured paths, protecting sensitive locations such as SSH keys and shell configuration across child processes.
* **Network isolation** blocks outbound connections or, where supported, restricts them to configured domains.

Supported protections and platform prerequisites depend on the operating system and harness. See [Configure agent sandboxing](/docs/agents/run/agent-sandboxing.md#check-platform-availability) for platform details and setup.

### What sandboxing does not cover

Agent sandboxing adds an isolation layer for covered shell and server processes, not a virtual machine, user-account boundary, or replacement for endpoint security. Built-in file tools stay outside the process sandbox and use VS Code's permission system, [review flow](/docs/agents/run/review-code-edits.md), and [sensitive file protection](/docs/agents/run/review-code-edits.md#require-approval-before-sensitive-edits).

Other forms of isolation serve different purposes:

* A [Git worktree](/docs/agents/concepts/agent-harnesses.md#relate-execution-environments-and-code-isolation) separates code changes, not command or network access.
* A [Dev Container](/docs/agents/run/dev-containers.md) provides a containerized development environment whose host and network access depend on its container configuration.

Neither replaces permission controls or your review of the result. For detailed exclusions and caveats, see [Configure agent sandboxing](/docs/agents/run/agent-sandboxing.md).

## Related resources

* [AI security considerations](/docs/agents/run/security.md)
* [Terminal sandbox configuration](/docs/agents/run/agent-sandboxing.md)
* [Reviewing code edits](/docs/agents/run/review-code-edits.md)


---
# DOCUMENT_SOURCE: microsoft_vscode-docs::docs/agents/overview.md
- **CANONICAL_URL**: https://code.visualstudio.com/docs/agents/overview
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode-docs/main/docs/agents/overview.md
- **SHA256_FINGERPRINT**: `ce6e1a79b17c2c3283afe014ed9af695fc2bfb7a377e82647037eb7d9f61daed`
- **LAST_VERIFIED_UTC**: 2026-12-19T04:31:02.813313+00:00
---

**MetaDescription**: Choose AI workflows, models, and agents in VS Code, from inline suggestions to remote sessions.

# Build with AI in VS Code

Use as much or as little AI as your task needs in Visual Studio Code. Get suggestions as you type, collaborate with an agent beside your code, tests, and debugger, or coordinate concurrent and multi-day tasks in the Agents window. Combine these approaches as your work changes.

Choose models from multiple providers and work with the Copilot, [product.prodname_anthropic_claude_short], or [product.prodname_openai_codex_short] agent harness, using a supported account or your own API key. A harness provides the tools and workflow around a model. Customizations and plugins help you tailor agents to your work.

Continuity lets you pick up agent work across supported interfaces without starting over. Connect to sessions on your own machine through [copilot.github_environments], or use a cloud session without keeping a local host online.

## Choose where to start

<div class="card-grid">
    <a class="card" href="/docs/agents/quickstart">
        <i class="codicon codicon-hubot" aria-hidden="true"></i>
        <div>
            <p><strong>Complete your first AI task</strong></p>
            <p>New to AI coding? Build and validate a small app with recommended defaults, then review the changes.</p>
        </div>
    </a>
    <a class="card" href="/docs/agents/guides/overview#experienced-agent-fast-track">
        <i class="codicon codicon-tools" aria-hidden="true"></i>
        <div>
            <p><strong>Bring your AI workflow to VS Code</strong></p>
            <p>Already use AI coding tools? Connect your account or model, choose an agent harness, and work in your own repository.</p>
        </div>
    </a>
</div>

* **Need to connect an account first:** [Set up GitHub Copilot](/docs/setup/copilot.md) or review [other AI access options](/docs/setup/copilot.md#other-ai-access-options).
* **Want help as you type without starting a chat:** Try [inline suggestions](/docs/editing/ai-powered-suggestions.md) for code completions and next-edit suggestions directly in the editor.
* **Prefer to start with your own code:** [Explore a codebase without changing files](/docs/agents/guides/explore-a-codebase.md), then verify the explanation against your code.
* **Have a specific coding task:** [Find a step-by-step guide](/docs/agents/guides/overview.md) for bugs, features, testing, refactoring, or customization.
* **Not sure which AI feature to use:** Check the [AI features cheat sheet](/docs/agents/reference/ai-features-cheat-sheet.md#choose-a-feature) to match a task to its feature and first action.
* **New to VS Code:** First [install the editor and open a workspace](/docs/getstarted/overview.md).

<video src="images/agents-overview/build-with-ai-overview-2026112501.mp4" title="Video showing code suggestions, agent edits reviewed alongside code, parallel reviews, and a destination filter checked in the integrated browser." autoplay loop controls muted></video>

## Choose how you work

Switch between different experiences depending on your task, and [continue agent sessions across interfaces](#continue-across-interfaces-and-machines) to pick up where you left off.

<div class="card-grid">
    <a class="card" href="/docs/editing/ai-powered-suggestions">
        <i class="codicon codicon-edit" aria-hidden="true"></i>
        <div>
            <p><strong>Write code with assistance</strong></p>
            <p>Get inline suggestions as you type, including suggestions for your next edit.</p>
        </div>
    </a>
    <a id="work-alongside-your-code" class="card" href="/docs/agents/run/chat-view">
        <i class="codicon codicon-comment-discussion" aria-hidden="true"></i>
        <div>
            <p><strong>Collaborate alongside your code</strong></p>
            <p>Work with an agent in the Chat view, focused on the current workspace alongside your editor, terminal, tests, and debugger.</p>
        </div>
    </a>
    <a id="delegate-and-manage-tasks" class="card" href="/docs/agents/run/agents-window">
        <i class="codicon codicon-hubot" aria-hidden="true"></i>
        <div>
            <p><strong>Delegate and coordinate work</strong></p>
            <p>Juggle concurrent tasks and track multi-day agent sessions within one repository or across projects in the Agents window.</p>
        </div>
    </a>
</div>

An [agent](/docs/agents/concepts/agents.md) uses a model and tools to find relevant code, make changes, and run checks. Both the Chat view and the Agents window run agents. You set the goal, guide the work, and review the results.

| Interface | Best for | Workspace scope | Parallel tasks |
|-----------|----------|-----------------|----------------|
| [Inline suggestions](/docs/editing/ai-powered-suggestions.md) | Staying in flow while typing completions and next edits. | Active editor file. | Single edit at cursor. |
| [Inline chat](/docs/chat/inline-chat.md) | Focused edits or terminal commands without leaving your code. | Selected code or active terminal. | One focused prompt at a time. |
| [Chat view](/docs/agents/run/chat-view.md) | Collaborating with an agent beside your editor, debugger, tests, and terminal on focused workspace tasks. | Current workspace. | Supports multiple chats and background sessions. |
| [Agents window](/docs/agents/run/agents-window.md) | Switching between concurrent tasks, tracking ongoing multi-day sessions, and coordinating work across repositories. | One repository, multiple projects, worktrees, or remote hosts. | Designed for parallel sessions, Inbox triage, worktrees, and PR review. |

For routine work, save a prompt as an [automation](/docs/agents/run/automations.md). Run it locally on a schedule, or use cloud automations `feature(cloud-automations)` for scheduled or event-triggered repository work that continues while your computer is off. Review a manual run before enabling recurring work.

To compare features for a specific task, use the [AI features cheat sheet](/docs/agents/reference/ai-features-cheat-sheet.md#choose-a-feature).

## Choose your models, agents, and tools

For a first agent task, [use the quickstart](/docs/agents/quickstart.md) without configuring every option. You can adapt the choices below as your needs change.

| Choice | Options |
|--------|---------|
| **Models** | Start with [Choose a model for your task](/docs/agents/guides/choose-a-model.md) for a recommendation. Then [change or configure models](/docs/agent-customization/language-models.md) available through GitHub Copilot, or add your own [API key (BYOK)](/docs/agent-customization/model-providers.md#bring-your-own-language-model-key) or a supported local model. |
| **Agent harnesses** | Choose between Copilot, [product.prodname_anthropic_claude_short], or [product.prodname_openai_codex_short] based on its [tools and workflows](/docs/agents/run/agent-harnesses.md#compare-agent-harnesses). |
| **Access and billing** | Use your existing GitHub Copilot plan, a supported provider account, or an API key. Check [requirements for your harness](/docs/agents/run/agent-harnesses.md#requirements-and-setup). |
| **Customization** | Tailor agents with [plugins](/docs/agent-customization/agent-plugins.md), [project instructions](/docs/agents/guides/customize-copilot-guide.md), and [skills](/docs/agent-customization/agent-skills.md). Connect external tools through [Model Context Protocol (MCP) servers](/docs/agent-customization/mcp-servers.md). |

## Continue across interfaces and machines

You don't need remote or cloud setup to start working with agents locally. When you're ready to pick up agent work across supported interfaces and machines without starting over, choose where you interact with an agent while its workspace and execution stay on the host. Session support and requirements differ by harness and destination.

| Where you want to work | Start here |
|------------------------|------------|
| **Across Copilot apps and devices** | Use [[copilot.github_environments]](/docs/agents/run/remote-agent-sessions.md#github-environments) to register your development machine and continue its agent sessions from VS Code, the GitHub Copilot app, Copilot CLI, GitHub.com, or GitHub Mobile. Available actions vary by client. |
| **On managed cloud compute** | Use [cloud sessions](/docs/agents/run/cloud-sandbox-sessions.md) `feature(cloud-sessions)` for interactive agent work without keeping your own machine online. Reopen the existing cloud session to continue the conversation. Execution stays in the cloud environment, whose availability and lifetime are managed by the service. |
| **Editor or Agents window** | Use the GitHub Copilot, [product.prodname_anthropic_claude_short], or [product.prodname_openai_codex_short] agent harness in VS Code and [continue your session across interfaces](/docs/agents/run/sessions/manage-sessions.md#continue-between-the-chat-view-and-agents-window). |
| **VS Code on another machine** | Use VS Code-specific remote connections through [SSH](/docs/agents/run/remote-agent-sessions.md#connect-via-ssh) or a [dev tunnel](/docs/agents/run/remote-agent-sessions.md#connect-via-dev-tunnel). Dev tunnels also support the [browser-based Agents window](/docs/agents/run/remote-agent-sessions.md#use-the-agents-window-in-the-browser). |

For sessions that run on your own machine, keep the host running and reachable. Cloud sessions use managed compute instead. Start a cloud session for work in the cloud, then reopen that session to continue.

Use your own private repository to [start a cloud agent task in VS Code and continue it in Copilot CLI](/docs/agents/cloud-continuity-tutorial.md) (Experimental).

Where tools run and where the model is hosted are separate choices. An agent can edit files on your machine while sending model requests to a hosted provider.

## Stay in control

AI can produce incorrect code or misunderstand your intent. You remain responsible for deciding which changes reach your codebase.

* **Review before integrating.** Agents can save edits directly to the session folder or worktree. [Review the diff and validate the result](/docs/agents/run/review-code-edits.md) before you commit or merge changes.
* **Control actions and redirect work.** Use [permissions and approvals](/docs/agents/run/approvals.md) to decide which actions require confirmation. You can [steer or stop a request](/docs/chat/chat-overview.md#send-messages-while-a-request-is-running), but stopping doesn't undo completed actions or changes to external services.
* **Understand isolation.** A Git worktree keeps code changes separate, but isn't a security boundary. For file system and network restrictions on agent-run terminal commands, review the [platform-specific sandboxing options](/docs/agents/run/agent-sandboxing.md).

Before using agents on an existing project, review the [recommended security baseline](/docs/agents/run/security.md#recommended-security-baseline). On a managed device, your organization might restrict available agents, models, and tools through [enterprise AI policies](/docs/enterprise/manage-ai-settings.md). If agents don't appear in chat, review the [availability troubleshooting steps](/docs/agents/agent-troubleshooting/faq.md#agents-are-not-available-in-chat).

For keyboard, screen reader, and low-vision workflows, learn how to use the [Accessible View and other accessibility features](/docs/configure/accessibility/accessibility.md#accessible-view).

## Next steps

* [Apply agent best practices to your project](/docs/agents/best-practices.md).
* [Compare quality, reliability, and AI credit usage](/docs/agents/guides/optimize-usage.md).


---
# DOCUMENT_SOURCE: microsoft_vscode-docs::docs/agents/run/agent-harnesses.md
- **CANONICAL_URL**: https://code.visualstudio.com/docs/agents/run/agent-harnesses
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode-docs/main/docs/agents/run/agent-harnesses.md
- **SHA256_FINGERPRINT**: `1c1450f5f3cfec3cb88fa92c6b259c26c133834ac77b3fb4ee3d3f047b80326a`
- **LAST_VERIFIED_UTC**: 2026-12-16T05:43:54.140301+00:00
---

**MetaDescription**: Compare agent harnesses and built-in agents in Visual Studio Code, select one for a session, and review provider requirements.

# Choose an agent harness

VS Code supports multiple agent harnesses, each with its own tools, customizations, and workflows. An agent harness coordinates the language model, context, and tools that an agent uses to complete your task.

Use this guide to compare the available options, identify which harness your session uses, select a harness or the Cloud execution target, and review its setup requirements.

For a deeper explanation of how harnesses work and differ from models and hosts, [learn about agent harness concepts](/docs/agents/concepts/agent-harnesses.md).

> [!IMPORTANT]
> The Local harness is deprecated and will be removed by **February 2027**. Move your workflows to the Copilot harness before then. Follow [Move from the Local to the Copilot harness](/docs/agents/run/move-to-copilot.md) to review customization compatibility, continue existing conversations, and verify organization controls.

## Compare agent harnesses

Start with the Copilot harness for day-to-day coding and agent tasks. Choose another harness or the Cloud target when you need different tools, customizations, or execution workflows.

| Harness | What runs | What this means for your work |
|----------------|-----------|-------------------------------|
| **Copilot** | Run tasks using the [copilot.copilot_sdk_short], which provides the shared agent experience across GitHub Copilot products. The agent works in the [Agent Host](/docs/agents/concepts/agent-host.md#session-lifetime-and-client-dependencies). | Sessions run independently of the editor window and can continue in the background after you close it, while the Agent Host stays running. You can also continue sessions across supported interfaces. See [Copilot requirements and limitations](#copilot). |
| **Local** `feature(local-harness)` | Run tasks within VS Code's built-in agent harness. The agent works in VS Code's [extension host](/docs/agents/concepts/agent-host.md#local-and-existing-extension-host-sessions). | Available only while you migrate to the Copilot harness, until removal in February 2027. The session is tied to the editor window: closing that window stops the agent's ongoing work. See [Local requirements](#local). |
| **Claude** | The [product.prodname_anthropic_claude] Agent SDK is integrated into VS Code. | Sessions use Claude project configuration and provider workflows in your current workspace or an isolated worktree. See [Claude requirements](#claude). |
| **Codex** | [product.prodname_openai_codex] runs through the built-in Agent Host integration by default, or through the [product.prodname_openai_codex] extension. | Sessions support interactive or background coding. The built-in integration works in both the Chat view and the Agents window. See [Codex requirements](#codex). |
| **Cloud** | The Copilot harness runs in a managed cloud environment. Cloud is an execution target, not a separate harness. | Use an interactive [cloud session](/docs/agents/run/cloud-sandbox-sessions.md) `feature(cloud-sessions)` and reconnect to continue work without keeping your own machine online. Cloud work uses a separate workspace rather than your local editor state. See [Cloud target requirements](#cloud-target). |

For Agent Host sessions managed by desktop VS Code on your machine, keep the application running. Closing an editor window is different from quitting the application. Tools provided by a window also require that window to stay connected.

Changing the model or agent role does not change the harness. For example, selecting a Claude model in a Copilot harness session still uses the Copilot harness. Opening the same session in another supported interface also keeps its harness.

A session can group chats that use different harnesses with [mixed-harness chats](/docs/agents/run/sessions/manage-sessions.md#use-different-harnesses-in-a-session) `feature(mixed-harness-chats)`. This starts a separate conversation on the chosen harness rather than handing off an existing conversation.

**Local** `feature(local-harness)` is a harness name, not a synonym for running on your machine. The Copilot, Claude, and Codex harnesses can also run on your machine.

Available models depend on the harness and how you [access models](/docs/agent-customization/language-models.md#choose-how-to-access-models), such as through a GitHub Copilot subscription, another supported account, or your own API key. Harness-specific customizations, including [hooks](/docs/agent-customization/hooks.md#choose-the-hook-implementation-for-your-session), follow the selected harness.

> [!NOTE]
> Claude and Codex harnesses are disabled when [Copilot enterprise-managed settings apply](/docs/enterprise/manage-ai-settings.md#claude-and-codex-availability), including managed permission or sandbox settings, unless your administrator explicitly permits them. Contact the IT team that deployed the settings to discuss access. If you don't know the owner, ask your IT help desk to find the responsible administrator.

## Select a harness

Select a harness before you submit the first prompt for a session:

1. [Open the Chat view](/docs/agents/run/chat-view.md) or [open the Agents window](/docs/agents/run/agents-window.md).

1. Select **New Chat** (`+`) in the Chat view, or select **New** in the Agents window.

1. In the Agents window, select the folder or GitHub repository for the session.

1. Open the **Session Target** UI control and select an available harness or the Cloud target.

    ![Screenshot showing the Session Target UI control in the Agents window.](../images/agent-harnesses/agents-window-session-target-2.png)

The control only lists targets whose [requirements](#requirements-and-setup) are met in the current window.

### Choose a built-in agent

After selecting a harness, choose an available built-in agent from the agent picker. The available built-in agents depend on the harness:

| Harness | Built-in agents |
|---------|----------------|
| **Copilot** | <ul><li>**Ask** answers questions and researches your codebase without making changes. It only uses read-only tools and can't edit files or run state-changing commands.</li><li>**Agent** implements changes and validates the result.</li><li>**[Plan](/docs/agents/run/planning.md)** researches a task and creates an implementation plan for you to review. Invoke it with `/plan`.</li></ul> |
| **Local** `feature(local-harness)` | <ul><li>**Ask** answers questions without changing your code.</li><li>**Agent** implements changes and validates the result.</li><li>**Plan** researches a task and creates an implementation plan for you to review.</li></ul> |

Switching agents doesn't change the harness. You can also select [custom agents](/docs/agent-customization/custom-agents.md) from the same picker. In the Copilot harness, [Autopilot](/docs/agents/run/approvals.md#autopilot-mode) is a mode with its own workflow, not an additional built-in agent.

Your harness choice is separate from where the session changes code. For supported sessions in either interface, [choose between a folder and a worktree](/docs/agents/run/worktrees.md#choose-folder-or-worktree-isolation). In the Agents window, you can also [run a session in a Dev Container](/docs/agents/run/dev-containers.md).

### Identify your current harness

To identify the current harness for a chat session, use one of the following methods:

* In the editor window, the active harness is shown as a prefix in the chat title.

* In the Agents window, the chat input box shows the active harness as the watermark.

* In the Agents window, hover over the session entry in the sessions list to see a tooltip showing the harness.

For a nested chat that uses a different harness from its parent session, hover over its chat tab or its entry in the sessions list to see the chat's harness.

## Requirements and setup

Check the accounts, extensions, and settings needed for your chosen harness or the Cloud target. If a choice does not appear in the **Session Target** UI control, start with its requirements below.

Your harness and model access are separate choices. Using a provider's model through Copilot is different from using that provider's own credentials. The access option you select determines which account's usage limits and billing apply.

If you're starting with an existing account or key:

* **GitHub Copilot access**: Start with the [Copilot harness](#copilot). The [[product.prodname_anthropic_claude]](#claude) and [[product.prodname_openai_codex]](#codex) integrations also offer Copilot-routed models, subject to their requirements.
* **[product.prodname_anthropic_claude] credentials**: Follow the [authentication options](#claude).
* **ChatGPT account**: Follow the [Codex setup](#codex) for your chosen integration.
* **Another model API key or local model**: [Configure a model provider](/docs/agent-customization/model-providers.md#bring-your-own-language-model-key) for Local sessions or supported Experimental Copilot harness workflows.

For access through a provider's own credentials, that provider's usage limits, billing, and data-handling terms apply. Organization policies can restrict the available routes, even when you have separate credentials.

### Copilot

To use models through GitHub Copilot, follow the [Copilot setup guide](/docs/setup/copilot.md). Copilot harness sessions use the same GitHub authentication context as chat in VS Code, including your GitHub Enterprise account when configured.

To use supported models through your own credentials, follow the [Experimental Agent Host BYOK setup](/docs/agent-customization/model-providers.md#bring-your-own-language-model-key). This is separate from configuring provider-native authentication for the [product.prodname_anthropic_claude] or [product.prodname_openai_codex] harness.

For managed user accounts on GHE.com, complete the setup in [Using GitHub Copilot with an account on GHE.com](https://docs.github.com/en/copilot/managing-copilot/configure-personal-settings/using-github-copilot-with-an-account-on-ghecom).

Before reusing a Local harness `feature(local-harness)` session's configuration, check [tool availability](/docs/agents/run/tools.md#manage-available-tools) and [MCP configuration compatibility](/docs/agents/reference/mcp-configuration.md#configuration-file). Copilot harness sessions don't have access to every built-in or extension-provided tool. The shared SDK runtime also does not imply identical tools, models, permissions, or customizations across products, or that all sessions and personal settings synchronize.

For enterprise SDK Policy Hooks requirements, see [enterprise hook configuration](/docs/enterprise/manage-ai-settings.md#enable-or-disable-hooks).

To let a local Copilot session interact with desktop applications on macOS or Windows, see [[copilot.computer_use]](/docs/agents/run/tools.md#control-desktop-applications) `feature(computer-use)`.

### Claude

Claude support is enabled by default unless [enterprise-managed settings disable the harness](/docs/enterprise/manage-ai-settings.md#claude-and-codex-availability). When organization policy permits it, turn support on or off with ``chat.agentHost.claudeAgent.enabled``.

To use Claude, configure one of these authentication and billing options:

* **GitHub Copilot subscription**: sign in to GitHub to use Copilot-routed models. Usage is billed through your Copilot subscription.
* **Bring your own key (BYOK)**: use a Claude API key or another supported Claude BYOK option. Usage is billed by your configured provider.

When both options are available, the model picker groups models by **Anthropic** and **Copilot**. The model you select determines the provider and billing method for the next turn. You can switch between BYOK-backed and Copilot-routed models in an existing Claude harness session.

<a id="use-claude-without-github-sign-in" name="use-claude-without-github-sign-in"></a>

To use Claude without signing in to GitHub _(Experimental)_, configure a Claude API key or another supported Claude BYOK option. For an Anthropic API key, set `ANTHROPIC_API_KEY` in your environment or in the `env` object in `~/.claude/settings.json`. Learn more about [Claude Code authentication](https://code.claude.com/docs/en/authentication).

With your BYOK credentials configured, open the Agents window while signed out of [product.prodname_github]. The model picker only shows models from your [product.prodname_anthropic_claude_short] BYOK configuration until you sign in. After you sign in to [product.prodname_github], Copilot-routed models are also available.

See [Claude permission modes](/docs/agents/run/approvals.md#claude-permission-modes) for approval behavior and related cautions.

### Codex

The built-in Agent Host integration for [product.prodname_openai_codex] is enabled by default in both the Agents window and the Chat view, unless [enterprise-managed settings disable the harness](/docs/enterprise/manage-ai-settings.md#claude-and-codex-availability). You don't need to install the [product.prodname_openai_codex] extension to use it.

> [!NOTE]
> The Codex Agent Host integration is disabled when [enterprise-managed settings apply](/docs/enterprise/manage-ai-settings.md#claude-and-codex-availability), unless your administrator explicitly permits it. A ChatGPT account or the integration's user setting set to `true` doesn't override that restriction. Contact the IT team that deployed the settings to discuss access.

#### Agent Host integration

When organization policy permits it, control availability with these settings (both enabled by default):

* ``chat.agentHost.codexAgent.enabled``: Enable or disable the built-in [product.prodname_openai_codex_short] provider in the Agent Host.
* ``chat.editor.codex.preferAgentHost``: Route [product.prodname_openai_codex_short] sessions in the Chat view through the Agent Host instead of the OpenAI extension. Changing this setting prompts you to restart VS Code. Only one Codex implementation appears in each window.

Choose one of these access options for the Agent Host integration:

* **GitHub Copilot subscription**: sign in to GitHub to use Copilot-backed models. This option requires [copilot.copilot_pro_plus_short].
* **ChatGPT account**: open the account menu and select **Sign in to ChatGPT**. A free ChatGPT account is sufficient.

When both accounts are signed in, the model picker groups models by **Copilot** and **ChatGPT**. Your selection determines which account provides model access, and VS Code saves that provider with the session.

To use [product.prodname_openai_codex_short] without signing in to [product.prodname_github] _(Experimental)_, sign in to ChatGPT as described above. The Agents window then shows ChatGPT-backed models while signed out of [product.prodname_github]. Copilot-backed models prompt you to sign in to [product.prodname_github], and the browser-based Agents window still requires [product.prodname_github] sign-in.

See [Codex approval presets](/docs/agents/run/approvals.md#codex-approval-presets) for approval behavior and related cautions.

#### Extension-based integration

To use the [OpenAI Codex extension](https://marketplace.visualstudio.com/items?itemName=openai.chatgpt) in the Chat view instead of the built-in Agent Host integration, install and enable the extension, disable ``chat.editor.codex.preferAgentHost``, and restart VS Code when prompted. Follow the extension's documentation for authentication and permissions.

### Local

`feature(local-harness)`

The Local harness will be removed in February 2027. Use the Copilot harness for new workflows and [move existing workflows to Copilot](/docs/agents/run/move-to-copilot.md) before then.

Local harness sessions use the models configured in VS Code. [Set up GitHub Copilot](/docs/setup/copilot.md) to use Copilot-provided models, or [configure your own model credentials](/docs/agent-customization/model-providers.md#bring-your-own-language-model-key) for a supported model.

Select **Local** `feature(local-harness)` in the Chat view and keep the editor window open while the agent works. Local harness sessions use different [customization settings](/docs/agent-customization/custom-instructions.md) from Copilot harness sessions.

SDK Policy Hooks are not loaded in Local harness `feature(local-harness)` sessions. Check [hook compatibility](/docs/agent-customization/hooks.md#migrate-hooks-between-harnesses) before reusing hooks from another harness.

### Cloud target

Use a cloud session to work interactively with an agent on managed compute and return to the same session later, without keeping your own machine online. Cloud is an execution target, separate from your choice of language model.

#### Cloud sessions

`feature(cloud-sessions)`

New **Cloud** sessions use a managed environment running the Copilot runtime. In the Agents window, this replaces the Copilot cloud agent workflow on [product.prodname_github] Actions for new **Cloud** sessions. You can send follow-ups and reconnect to the session without keeping your own machine online. Connections require ``chat.remoteAgentHostsEnabled`` and service access for your account.

The cloud environment has its own workspace and tools. Choosing another model doesn't change the harness. Enabling cloud sessions doesn't move a local conversation or local files into the cloud.

To get started, follow [Run cloud sessions](/docs/agents/run/cloud-sandbox-sessions.md) for creation, continuation, and lifecycle guidance. The **Cloud** creation experience depends on your settings and account availability.

## Continue with a different harness

A handoff continues an ongoing task with a different harness or execution environment and carries the conversation history and context with it. The tools, permissions, and models might change because the new configuration provides different capabilities.

### Hand off from a Local harness session

`feature(local-harness)`

From a Local harness session, you can select another supported harness after work starts. Sessions that use the Copilot, Claude, or [Codex](#codex) Agent Host harness can receive these handoffs but can't hand off to another harness or to a cloud session.

To hand off a Local harness session:

1. Open the session.

1. In the chat input, open the **Session Target** dropdown.

1. Select Copilot, Claude, or Codex to continue the work.

VS Code carries the conversation history and context to the destination session. To implement a plan or continue it with another supported session, see [planning with agents](/docs/agents/run/planning.md).

> [!NOTE]
> When [runtime policy requires the Copilot harness](/docs/enterprise/manage-ai-settings.md#runtime-policies-and-harness-selection), opening an unarchived Local harness conversation can move it automatically. Where the host supports conversation import, this preserves history and unsent input without submitting a prompt and archives the original as read-only. If import isn't available, **Continue in Copilot** attaches the transcript as context to a new conversation and keeps the original available. This differs from a user-initiated handoff. See [transition and history guidance](/docs/agents/run/move-to-copilot.md#continue-an-existing-local-conversation).

Changing a harness is different from starting another conversation or opening the same session in another interface. Learn more about [sessions, forks, and handoffs](/docs/agents/concepts/sessions.md).

## Use canvases with the Copilot harness

`feature(canvases)`

Canvases are interactive visual surfaces shared by you and the agent in supported Copilot sessions, including remote Agent Host sessions in the Agents window. For prerequisites and steps to find, open, and manage canvases, see [Use canvases with agents](/docs/agents/run/canvases.md).

## Frequently asked questions

### What is the difference between Local and Copilot?

Both harnesses can run on your machine. **Local** `feature(local-harness)` uses VS Code's built-in proprietary agent harness and works in VS Code's extension host. **Copilot** uses the [copilot.copilot_sdk], which is the agent experience shared consistently across GitHub Copilot products.

Both harnesses support tools, model selection, and agent customizations, but the available capabilities and configuration differ.

The Copilot harness provides these benefits:

* **A shared runtime across Copilot products**: core capabilities and behavior are more consistent across VS Code, GitHub Copilot CLI, and the GitHub Copilot app.

* **Continuity between interfaces and machines**: you can continue the same live session in the Chat view, the Agents window, and other GitHub Copilot interfaces. You can also [connect remotely from another machine](/docs/agents/run/remote-agent-sessions.md) while the session continues to run on its host. Local sessions are available only in the editor's Chat view.

* **Work independent of an editor window**: ongoing work can continue after you close the editor window, while the Agent Host remains running. Closing a Local harness session's editor window stops its ongoing work.

### Which harness should I choose?

Start with **Copilot** for day-to-day coding and agent tasks, especially when you want to continue work between the Chat view and Agents window, or keep work running after closing an editor window.

If your workflow depends on specific tools or customizations that aren't supported by the Copilot harness, please [let us know](https://github.com/microsoft/vscode/issues). Before moving an existing workflow, check [tool availability](/docs/agents/run/tools.md#manage-available-tools), [MCP configuration compatibility](/docs/agents/reference/mcp-configuration.md#configuration-file), and [hook compatibility](/docs/agent-customization/hooks.md#migrate-hooks-between-harnesses).

### Can I keep the Local harness available while migrating?

Yes, when organization controls permit it, until its removal in February 2027. Use the Local harness only while you adapt integrations that depend on it. Start a new session in the editor's Chat view and select **Local** `feature(local-harness)` from **Session Target**. The Local harness is not available in the Agents window.

For an unmanaged editor, the following experimental settings make Local visible and turn off automatic Copilot preference:

```json
{
    "chat.editor.localAgent.enabled": true,
    "chat.defaultToCopilotHarness": false,
    "chat.editor.preferCopilotHarness": false
}
```

An organization policy can override user settings. Starting with version 1.142, administrators can set `vscode.temporaryDefaultToLocalHarness` to `true` in [enterprise-managed settings](/docs/enterprise/manage-ai-settings.md#keep-local-harness-as-default). This temporary control keeps the Local harness available and suppresses automatic Copilot routing, including routing triggered by managed sandbox and permission settings. It preserves explicit, remembered, and current harness choices. Starting with version 1.143, `vscode.temporaryAllowLocalHarness: false` prohibits Local, Claude, and Codex and overrides that temporary default.

> [!WARNING]
> Local does not enforce runtime-only sandbox and permission rules. Administrators must review the security impact before using the temporary Local default. Copilot harness sessions continue to enforce those rules.

For customization-specific blockers and next steps, see the [migration FAQ](/docs/agent-customization/migrate-customizations.md#frequently-asked-questions).

### Does running locally mean the language model runs on my machine?

No. The harness coordinates the session and its tools, but the language model can run elsewhere. A session that edits files and runs commands on your machine can still send model requests to a hosted service. The **Local** harness name `feature(local-harness)` does not mean that the model runs locally or that the session works offline. Learn how [harnesses differ from models and execution environments](/docs/agents/concepts/agent-harnesses.md#how-a-harness-differs-from-other-agent-concepts).

### Does selecting a different model change the harness?

No. Selecting a model changes the model used within the current harness. For example, selecting a Claude model in a Copilot session does not switch to the Claude harness. Changing the agent role, such as Ask or Agent, also does not change the harness. To check which harness you are using, see [Identify your current harness](#identify-your-current-harness).

### Can I continue an existing Local session with Copilot?

Yes. In the Local session's chat input, open the **Session Target** dropdown and select **Copilot**. The handoff carries the conversation history and context to the destination session, but the available tools, permissions, and models might change. See [Hand off from a Local harness session](#hand-off-from-a-local-harness-session).

## Related resources

* [Manage agent sessions](/docs/agents/run/sessions/manage-sessions.md), including [continuing in the terminal](/docs/agents/run/sessions/manage-sessions.md#use-copilot-cli-from-the-terminal).
* [Remote agent access through [copilot.github_environments], SSH, or dev tunnels](/docs/agents/run/remote-agent-sessions.md#choose-how-to-connect)
* [Approvals and permissions](/docs/agents/run/approvals.md)


---
# DOCUMENT_SOURCE: microsoft_vscode-docs::docs/setup/copilot.md
- **CANONICAL_URL**: https://code.visualstudio.com/docs/setup/copilot
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode-docs/main/docs/setup/copilot.md
- **SHA256_FINGERPRINT**: `680cb8c73ef6a9f38fba4fe1b09198b421e7d1103c586ef3e0acb7265ea716e8`
- **LAST_VERIFIED_UTC**: 2026-12-16T05:43:54.323371+00:00
---

**MetaDescription**: Set up GitHub Copilot in VS Code, understand billing and data use, and manage your account.

# Set up GitHub Copilot in VS Code

Use this guide to sign in to GitHub Copilot in Visual Studio Code and manage your account. If you already have Copilot access, sign in with that [product.prodname_github] account.

To use another provider's account or your own API key, see [other AI access options](#other-ai-access-options).

<div class="docs-action" data-show-in-doc="false" data-show-in-sidebar="true" title="Choose your first AI task">
Start with your own code or a guided sample project.

* [Explore your code without changing files](/docs/agents/guides/explore-a-codebase.md)
* [Build a sample app](/docs/agents/quickstart.md)

</div>

## Before you start

Review these account, workspace, usage, and data-handling details before you send project content to an AI model:

* **Workspace Trust**: trust your project folder when prompted. [Restricted Mode](/docs/editing/workspaces/workspace-trust.md) blocks Copilot setup and prevents agents from running tools or editing files.
* **Account access**: the recommended setup uses a [product.prodname_github] account with a Copilot plan. If your employer provides Copilot, use the account and policies for your organization. Without a plan, signing in enrolls an eligible account in Copilot Free.
* **Usage and billing**: models accessed through Copilot consume AI credits from your Copilot plan. Both Copilot Free and paid individual plans such as [copilot.copilot_pro_short], [copilot.copilot_pro_plus_short], and [copilot.copilot_max_short] include a monthly AI credits allowance. Learn about [AI credits and model costs](/docs/agents/concepts/language-models.md#ai-credits-and-model-costs).
* **Monitor usage**: open the Copilot status dashboard from the VS Code Status Bar to view the percentage of your monthly allowance that you used. Keep **Auto** model selection active to balance quality and credit usage, or learn [how to monitor usage and what happens when you reach a limit](/docs/agents/agent-troubleshooting/faq.md#how-can-i-monitor-my-copilot-usage).
* **Data handling**: review the [GitHub Copilot Trust Center](https://resources.github.com/copilot-trust-center/) and your organization's policies before you send work code. VS Code [telemetry settings](/docs/configure/telemetry.md) are separate from AI-provider data handling.

## Set up GitHub Copilot

Follow these steps to get started with Copilot in VS Code:

1. Start sign-in using one of these entry points:

    * Select **Sign In** in the VS Code title bar.
    * Select the **Accounts** menu in the Activity Bar, and then select **Sign in to use GitHub Copilot**.
    * Select the Copilot icon in the Status Bar.
    * Alternatively, open the Chat view with **Toggle Chat** and select **Sign In** in the signed-out notification.

1. If you have an untrusted project folder open and VS Code prompts you to trust the workspace, trust the folder so setup and agent tools can run.

1. Choose a sign-in method in the dialog (**[product.prodname_github]**, **Google**, **Apple**, or **GHE.com**) and follow the prompts in your browser.

    * If you already have a Copilot subscription for your account, VS Code uses that subscription.

    * If you don't have a Copilot subscription yet, you sign up for the [Copilot Free plan](https://github.com/github-copilot/signup) and get a monthly allowance of inline suggestions and AI credits. Learn more about the different [GitHub Copilot plans](https://docs.github.com/en/copilot/get-started/plans).

After signing in, confirm that the Copilot icon in the Status Bar shows your active status. If sign-in fails or your organization restricts access, review the [AI troubleshooting guide](/docs/agents/agent-troubleshooting/troubleshooting.md) or contact your organization administrator. If you arrived here from a quickstart or guide, return to it now, or pick a starting path from [Next steps](#next-steps).

> [!IMPORTANT]
> When you sign up for Copilot Free, code suggestions that match public code (including code references in VS Code and on [github.com](https://github.com/copilot)) and product-improvement data use are enabled by default. You can change these preferences anytime in [Copilot Settings](https://github.com/settings/copilot). Separately, to opt out of VS Code and Microsoft extension telemetry, set ``telemetry.telemetryLevel`` to `off`.

## Use Copilot with a GHE account

If your Copilot subscription is associated with a [product.prodname_github] Enterprise (GHE) account, you can sign in to Copilot in VS Code with your GHE credentials.

1. Start sign-in using any entry point from [Set up GitHub Copilot](#set-up-github-copilot), such as selecting **Sign In** in the title bar or **Sign in to use GitHub Copilot** from the **Accounts** menu.

1. In the sign-in dialog, choose **Continue with GHE.com**, enter your GHE.com instance name or HTTPS URL, and sign in with your enterprise credentials.

If enterprise sign-in or authorization fails:

* Verify your GHE.com instance URL and confirm that you are signed in to the account assigned a Copilot seat.
* Confirm with your organization administrator that GitHub Copilot and editor policies are enabled for your enterprise account.
* Review [Using GitHub Copilot with an account on GHE.com](https://docs.github.com/en/copilot/managing-copilot/configure-personal-settings/using-github-copilot-with-an-account-on-ghecom) and [collect network diagnostics](/docs/agents/agent-troubleshooting/troubleshooting.md#collect-network-diagnostics) if you work behind a corporate proxy or firewall.

If you need to switch between a [product.prodname_github].com account and a GHE account, see [Use a different [product.prodname_github] account per workspace or profile](#use-a-different-github-account-per-workspace-or-profile) for instructions.

## Other AI access options

To use another provider's account, follow the [[product.prodname_anthropic_claude] setup](/docs/agents/run/agent-harnesses.md#claude) or [[product.prodname_openai_codex] setup](/docs/agents/run/agent-harnesses.md#codex). To connect a model with your own API key, follow the [bring your own key (BYOK) setup](/docs/agent-customization/model-providers.md#bring-your-own-language-model-key) and run the [BYOK verification checks](/docs/agent-customization/model-providers.md#verify-your-byok-setup) after adding a model. These routes have their own requirements. Some agent workflows without [product.prodname_github] sign-in are experimental.

Access through another provider's credentials follows that provider's usage, billing, and data-handling terms. Compare [harness authentication and billing options](/docs/agents/run/agent-harnesses.md#requirements-and-setup).

BYOK can provide chat access without a Copilot plan, but it doesn't replace the GitHub Copilot service for inline suggestions, semantic search, or embeddings.

> [!NOTE]
> [product.prodname_anthropic_claude_short] and [product.prodname_openai_codex_short] harnesses are disabled by default when [Copilot enterprise-managed settings apply](/docs/enterprise/manage-ai-settings.md#claude-and-codex-availability), even with separate provider credentials, unless your administrator explicitly permits them. Contact the IT team that deployed the settings to discuss access.

## Use a different [product.prodname_github] account with Copilot

If your Copilot subscription is associated with another [product.prodname_github] account, sign out of your current [product.prodname_github] account in VS Code and sign in with the other account.

1. Select the **Accounts** menu in the Activity Bar, select your current [product.prodname_github] account, and then select **Sign Out**.

    ![Screenshot showing the Accounts menu in VS Code with the Sign Out option for the current [product.prodname_github] account.](images/copilot/vscode-accounts-menu-signout.png)

1. Sign in to your other [product.prodname_github] account using any entry point from [Set up GitHub Copilot](#set-up-github-copilot):

    * Select **Sign In** in the title bar, or select the Copilot icon in the Status Bar.

        ![Screenshot showing the Sign In button highlighted in the VS Code title bar when signed out.](images/copilot/copilot-signedout-sign-in-2026120101.png)

    * Select the **Accounts** menu in the Activity Bar, and then select **Sign in to use GitHub Copilot**.

    * Run the **Chat: Use AI Features with Copilot for free** command in the Command Palette (``Shortcut: workbench.action.showCommands``).

## Use a different [product.prodname_github] account per workspace or profile

You can use different [product.prodname_github] accounts for Copilot per VS Code workspace or profile. This is useful if you use Copilot with different accounts for work and personal projects, or if you want to use different accounts for different extensions that use [product.prodname_github] authentication.

Follow these steps to choose which account to use within your [product.prodname_github] authentication provider. This configuration is saved per workspace and per profile.

1. In the **Accounts** menu in the Activity Bar, select **Manage Extension Account Preferences**.
1. Select **GitHub Copilot** from the list of extensions.
1. Choose the [product.prodname_github] account you want to use for Copilot in the current workspace and profile.

> [!NOTE]
> **Manage Extension Account Preferences** switches accounts within a single authentication provider ([product.prodname_github].com or GHE.com). To use a GHE.com account, follow [Continue with GHE.com](#use-copilot-with-a-ghe-account) first.

## Remove AI features from VS Code

You can disable the built-in AI features in VS Code with the ``chat.disableAIFeatures`` setting, similar to how you configure other features in VS Code.

This setting disables and hides features like chat and inline suggestions in VS Code and disables the Copilot extension. You can configure it at the user or workspace level in the Settings editor (``Shortcut: workbench.action.openSettings``) or in `settings.json`.

## Next steps

* [Explore your codebase without changing files](/docs/agents/guides/explore-a-codebase.md).
* [Build and validate a sample app with an agent](/docs/agents/quickstart.md).


---
# DOCUMENT_SOURCE: microsoft_vscode::src/vs/workbench/contrib/chat/chatCodeOrganization.md
- **CANONICAL_URL**: https://github.com/microsoft/vscode/blob/main/src/vs/workbench/contrib/chat/chatCodeOrganization.md
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode/main/src/vs/workbench/contrib/chat/chatCodeOrganization.md
- **SHA256_FINGERPRINT**: `b1a82f2e1d0a213c241e49d1f170c7464e77b0d42408e36613572b4f7840d48c`
- **LAST_VERIFIED_UTC**: 2026-11-23T23:37:08.348140+00:00
---

# workbench/contrib/chat Code Organization

This contrib is, as of the end of 2025, the largest workbench contrib in VS Code by a substantial margin. Let's try to keep it organized! Here's a rough description of some of the key folders.

## Agents titlebar experiments

The desktop editor titlebar action reads the string treatment `chatOpenInAgentsTitleBarLabel` for users who have not created a session in the Agents Window. It replaces the expanding hover/focus label, tooltip, and accessible name; without a valid non-empty string, the existing localized copy is retained. Other commands and menus keep their existing labels.

Eligibility reads `AgentsWindowUsage.createdSessionCount`. The helper wraps the existing application-scoped `AGENTS_WINDOW_TOTAL_SESSIONS_STORAGE_KEY` counter (`agentSessions.telemetry.totalSessions`), defaults missing values to zero, and provides change notifications without callers needing the storage key or scope. No additional usage state is stored. When the count becomes positive, the action restores its default copy.

Onboarding tours, new-session composer tips and first-run notices, Agents Window launch handling, and lifecycle telemetry also read this count through the helper. The lifecycle tracker remains responsible for incrementing the existing counter when a new session starts.

For local testing, set `"experiments.override.chatOpenInAgentsTitleBarLabel": "Try Agents"` in user settings with a fresh profile/data directory. Assignments are refreshed through the assignment service. A triggered scorecard can use `monacoworkbench/experimentTrigger` with `treatmentName == "chatOpenInAgentsTitleBarLabel"`; eligible rendered actions log the trigger in both control and treatment.

The boolean treatment `chatOpenInAgentsTitleBarExpandOnHover` applies to all users, independently of the copy experiment. It defaults to `true`; `false` keeps the action icon-only on pointer hover, while keyboard focus still reveals the label. Tooltips, accessible names, and action behavior remain available. Set `"experiments.override.chatOpenInAgentsTitleBarExpandOnHover": false` to test locally. Its `experimentTrigger` fires on pointer hover in both arms after the assignment resolves.

## Key Folders

### `browser/`

- `accessibility/` - Screen reader support and accessible views.
- `actions/` - All chat action registrations.
- `attachments/` - Context attachment model, pickers, context widgets.
- `chatContentParts/` - Rendering components for different response content types (markdown, code blocks, tool output, etc.).
- `chatEditing/` - The edit session model, edit diff UI, edit snapshots.
- `chatSetup/` - Placeholder registrations before the chat extentension is set up. Running the chat auth/install flow.
- `contextContrib/` - The contribution point for chat context providers - note the difference from `attachments/`.
- `widget/` - The core files related to rendering parts of the ChatWidget, including the list, the input, the model/agent pickers, and other main UI parts. Must have direct references from ChatWidget itself.
- `widgetHosts/` - Hosts that embed chat widgets in other places (view pane, editor, quick chat).

### `common/`

- `chatService/` - IChatService interface, implementation, and related code.
- `model/` - Chat data model, view model, and session storage.
- `participants/` - Chat participant management (sometimes called "agents" in code).
- `tools/` - Language model tools infrastructure and services.
	- `builtinTools/` - Implementations of some built-in tools.

## Rejected Agent Host requests

`AgentHostSessionHandler` listens for a local `chat/turnStarted` rejection before dispatch, including while subscription updates are buffered, and reports the reason through the normal failed-request UI. The prompt and error remain in the live transcript, including across history refreshes, without restoring text over a newer composer draft. Rejected requests are not added to the host's accepted turn history.

## Subagent file references

`RunSubagentTool` forwards file references as standalone `codeblockUri` response parts, with their subagent invocation ID, rather than opening a shared Markdown fence. The annotation pass keeps this metadata on an independent render part; the Markdown and list renderers use it to create file pills and route each to its owning subagent. Standalone references do not interrupt parent Markdown. Inline code-block annotations remain boundaries when merging streamed Markdown.

Undo stops remain model boundaries. Rendering merges parent Markdown across nested tool calls and edit groups without changing undo slices; copy/accessibility text places nested tool descriptions and standalone references after parent Markdown so they cannot interrupt code fences.

Older histories can contain fence-only scaffolding adjacent to structured subagent metadata. The model and annotation pass share its detection for copy/accessibility text and rendering. Nonempty Markdown and literal request examples are retained; request code blocks never interpret file annotation strings as metadata.

## Markdown file images

Response Markdown targets are resolved by the owning session content provider before rendering. Agent Host paths retain their connection identity in `vscode-agent-host:` URIs; relative image paths use the session or chat's advertised working directory. Recorded cloud history preserves this identity without requiring a live connection.

For Agent Host resources, chat permits parsed Markdown images only when they resolve to eligible local files on the owning connection. HTTP(S), network-file paths, and other connections remain disallowed before media sources are activated. Image eligibility is separate from byte delivery: the normal Markdown renderer uses `FileAccess` and the shared `IBrowserResourceService`, which reads through `IFileService`. Desktop and web embedders with a resource handler serve window-issued resource URLs; web hosts without a handler use render-scoped object URLs. The resource bridge does not connect to or resume a sandbox.


---
# DOCUMENT_SOURCE: microsoft_vscode::src/vs/workbench/contrib/chat/common/chatService/telemetry.md
- **CANONICAL_URL**: https://github.com/microsoft/vscode/blob/main/src/vs/workbench/contrib/chat/common/chatService/telemetry.md
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode/main/src/vs/workbench/contrib/chat/common/chatService/telemetry.md
- **SHA256_FINGERPRINT**: `a4a618ac686422056d8c1a4b98d213e804c9963c08b1ccf8d3ece84586106ead`
- **LAST_VERIFIED_UTC**: 2026-10-21T19:54:43.411115+00:00
---

# Request outcome context

`interactiveSessionProviderInvoked` reports workbench provider-invocation outcomes.
Its existing `result`, IDs, `model`, and once-per-invocation emission are unchanged.
It is not a model-attempt event or proof that the user saw an error.

## Request-start context

These additive fields describe context captured when `ChatRequestTelemetry` is
constructed, before invoking the provider:

| Field | Meaning |
| --- | --- |
| `requestStartCopilotSku` | The workbench's Copilot entitlement SKU, if known at request start. This does not identify the account or credential used by a remote host. |
| `selectedModelSource` | `copilot`, `byok`, `other`, or `unknown`, based on the selected model's registered metadata at request start. |

Explicit BYOK metadata, including a present Agent Host BYOK bridge identifier (even an empty string), takes
precedence over the catalog's vendor. A resolved Copilot catalog model or model
targeting a registered `copilotcli` host provider is `copilot`. A resolved model
from another non-host catalog or a known non-Copilot host provider is `other`.
Missing selection, unresolved metadata, and unresolved session providers are
`unknown`. Neither `other` nor `unknown` proves non-BYOK credentials; use `copilot`
to select the Copilot-classified population.
Only the category is emitted, not custom vendor names or BYOK bridge identifiers.

This is selection context, not an assertion about every model call: Auto,
HydraFusion, fallbacks, and provider-side model overrides can route differently.
The existing `model` field retains its completion-time lookup behavior.

## Reporting examples

- A request fails before producing any model-response telemetry: its terminal
  event can still carry the known SKU and selection source without an inner join
  that would drop the failure.
- A BYOK model is removed from the registry while a request is running: its
  selection source remains `byok`, even if the legacy `model` lookup is empty.
- Entitlement changes while a request is running: the outcome retains the
  request-start SKU. Missing initial entitlement stays missing.
- A request fails and is retried with the same ID: both existing invocation
  outcomes remain emitted. To count affected request identities, group by the
  appropriate device/session/request identity and test whether any outcome is
  `error` or `errorWithOutput`; do not overwrite an error with a later success.

Use the presence of `selectedModelSource` to identify enriched rows, distinguish
its explicit `unknown` value from absence, keep missing SKU context visible, and
verify field ingestion before updating a dashboard. This contract does not add
accepted-start coverage, execution IDs, retry provenance, internal-error
observation, or a user-facing interruption classification.


---
# DOCUMENT_SOURCE: microsoft_vscode::src/vs/workbench/contrib/chat/common/plugins/AGENTS_PLUGINS.md
- **CANONICAL_URL**: https://github.com/microsoft/vscode/blob/main/src/vs/workbench/contrib/chat/common/plugins/AGENTS_PLUGINS.md
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode/main/src/vs/workbench/contrib/chat/common/plugins/AGENTS_PLUGINS.md
- **SHA256_FINGERPRINT**: `77874863bb5344f2338ffa08b67cf8c24cd44a4e3a0fc8d7868741974d46dd3e`
- **LAST_VERIFIED_UTC**: 2026-12-18T04:39:23.071122+00:00
---

# Agent Plugins Architecture

Agent plugins are a modular extension system that allows external packages of prompts, hooks, skills, agents, and MCP server definitions to be discovered, installed, and contributed into the chat experience. This document describes the architecture of the `src/vs/workbench/contrib/chat/common/plugins/` layer and its browser-side implementations.

## Directory Structure

### Common layer (`common/plugins/`)
| File | Role |
|------|------|
| `agentPluginService.ts` | Core interfaces (`IAgentPlugin`, `IAgentPluginService`, `IAgentPluginDiscovery`) and the discovery registry singleton |
| `agentPluginServiceImpl.ts` | `AgentPluginService` implementation, `AbstractAgentPluginDiscovery` base class, and workbench projections for all plugin formats |
| `agentPluginEnablement.ts` | Plugin collision enablement, canonical plugin identity, and enterprise-policy identity helpers |
| `agentPluginRepositoryService.ts` | `IAgentPluginRepositoryService` — abstract repository clone/pull/cache operations |
| `pluginMarketplaceService.ts` | `IPluginMarketplaceService` — marketplace metadata, installed-plugin storage, trusted-marketplace tracking, periodic update checks |
| `pluginInstallService.ts` | `IPluginInstallService` — install/update/uninstall orchestration interface |
| `pluginSource.ts` | `IPluginSource` — per-source-kind strategy interface (install path, ensure, update, cleanup) |

### Browser layer (`browser/`)
| File | Role |
|------|------|
| `agentPluginRepositoryService.ts` | Browser implementation of `IAgentPluginRepositoryService` (git clone/pull via Git service) |
| `pluginSources.ts` | Concrete `IPluginSource` implementations: `GitHubPluginSource`, `GitUrlPluginSource`, `NpmPluginSource`, `PipPluginSource`, `RelativePathPluginSource` |
| `pluginInstallService.ts` | Browser implementation of `IPluginInstallService` |
| `agentPluginsView.ts` | Installed-plugins tree view UI |
| `agentPluginActions.ts` | Context-menu actions for plugins |
| `agentPluginEditor/` | Rich editor for browsing a single plugin's contents |

## Core Interfaces

### IAgentPlugin

Represents a single discovered plugin:

```
uri              – Unique filesystem URI for the plugin root
label            – Human-readable display name
enablement       – Observable enable/disable state (ContributionEnablementState)
hooks            – Observable list of IAgentPluginHook
commands         – Observable list of IAgentPluginCommand  (*.md files in commands/)
skills           – Observable list of IAgentPluginSkill    (dirs with SKILL.md in skills/)
agents           – Observable list of IAgentPluginAgent    (*.md files in agents/)
mcpServerDefinitions – Observable list of IAgentPluginMcpServerDefinition
fromMarketplace  – Set when the plugin was installed from a marketplace
remove()         – Removes this plugin from its discovery source
```

### IAgentPluginService

Main entry point consumed by the rest of the workbench:

```
plugins          – IObservable<readonly IAgentPlugin[]>  (aggregate of all ready discoveries, sorted by URI)
enablementModel  – Shared IEnablementModel for plugin enable/disable state
```

Registered as `InstantiationType.Delayed` — only instantiated when first injected.

### IAgentPluginDiscovery

Strategy for finding plugins from a particular source:

```
plugins  – IObservable<readonly IAgentPlugin[] | undefined>
start(enablementModel) – Begin watching the source
```

Discoveries are registered into the global `agentPluginDiscoveryRegistry` singleton with a priority and instantiated by `AgentPluginService` on startup. A discovery reports `undefined` until its first scan completes; the service waits until every discovery has an initial result before exposing plugins.

## Discovery & Plugin Reading

### AbstractAgentPluginDiscovery

Shared base class that handles:

1. **Format detection** — recognizes strict Agent Plugins v1 by its root schema, then falls back to the Copilot, Claude, and Open Plugin path conventions.
2. **Content reading** — reads commands, skills, agents, hooks, and MCP server definitions from the filesystem.
3. **File watching** — by default, watches plugin directories for changes and re-reads their contents. Sources that own atomic replacement of plugin directories can opt out and rebuild entries from discovery-level events instead.
4. **Observable propagation** — sets the `plugins` observable on each refresh cycle.

Subclasses implement `_discoverPluginSources()` to determine *which* plugin URIs exist.

### Discovery Implementations

**ConfiguredAgentPluginDiscovery** — resolves `chat.pluginLocations` configuration entries (absolute, tilde-expanded, or workspace-relative paths) and watches for config changes. Redundant paths into the Copilot CLI-owned cache are ignored; committed CLI installations are owned by `CopilotCliAgentPluginDiscovery`.

**MarketplaceAgentPluginDiscovery** — resolves entries from `IPluginMarketplaceService.installedPlugins`, publishes only targets that still exist as directories, and delegates exact-URI removal and source cleanup to `IPluginInstallService`.

**CopilotCliAgentPluginDiscovery** — lists the plugins that the Copilot runtime installed using the Agent Host's plugin inventory. Discovery waits for an enabled, connected host rather than starting it, and refreshes when the host connects or reports changed customizations. Installed folders are read without watchers inside them, so the runtime can replace them atomically on Windows. Enablement and uninstall go through the runtime, which owns the complete transaction; direct installs carry the runtime-compatible opaque source ID needed to disambiguate same-name sources, and VS Code never deletes the runtime's cache directories directly. These plugins serve Local chat and are never forwarded to other harnesses' sessions; Copilot sessions discover them natively.

### Plugin Formats

Four format adapters share the discovery surface:

| | Agent Plugins v1 | Copilot | Claude | Open Plugin |
|-|------------------|---------|--------|-------------|
| Manifest | `plugin.json` with the exact Agent Plugins v1 schema | `plugin.json` | `.claude-plugin/plugin.json` | `.plugin/plugin.json` |
| Portable components | `skills/*/SKILL.md`, `mcp.json` | Host-specific components | Host-specific components | Open Plugin components |
| Hooks config | `com.github.copilot/hooks/hooks.json` client extension | `hooks.json` | `hooks/hooks.json` | `hooks/hooks.json` |
| Special handling | Compatible schema recognition, portable fixed paths, Copilot client extensions, package containment, `${PLUGIN_ROOT}` in Copilot hooks, and Agent Plugin MCP path semantics | Legacy permissive behavior and `${PLUGIN_ROOT}` hook replacement | `${CLAUDE_PLUGIN_ROOT}` token replacement | `${PLUGIN_ROOT}` token replacement |

Auto-detection first reads root `plugin.json`. The Agent adapter is selected when `$schema` uses the `agent-plugins.org` plugin schema namespace. Compatible schema revisions are accepted and known usable fields are read without rejecting unknown or malformed optional metadata. An Agent manifest wins over coexisting legacy metadata. Otherwise `.plugin/plugin.json` selects Open Plugin, a Claude path or manifest selects Claude, and the remaining packages use the Copilot adapter.

Agent Plugins use the shared plugin discovery pipeline and permissive component readers. Portable discovery scans only immediate children of `skills/` and root `mcp.json`. Copilot-specific commands, agents, rules, and hooks use the sanctioned `com.github.copilot` client extension namespace in both the manifest and filesystem. Their defaults are `com.github.copilot/commands/`, `com.github.copilot/agents/`, `com.github.copilot/rules/`, and `com.github.copilot/hooks/hooks.json`. Component path configuration under `extensions["com.github.copilot"]` resolves relative to the matching extension directory and supports the same string, string array, and `{ paths, exclusive }` forms as legacy plugin manifests. Inline hook and MCP definitions are also accepted there. Other extension namespaces and malformed optional metadata are ignored.

### Plugin Contents (Filesystem Layout)

```
<plugin-root>/
├── plugin.json                                    # Agent Plugins v1 or Copilot manifest
├── .claude-plugin/plugin.json                     # Claude manifest
├── .plugin/plugin.json                            # Open Plugin manifest
├── hooks.json   OR  hooks/hooks.json              # hook definitions
├── mcp.json                                       # Agent Plugins v1 MCP definitions
├── com.github.copilot/                            # Copilot Agent Plugin client extension
│   ├── commands/
│   │   └── do-thing.md
│   ├── agents/
│   │   └── helper.md
│   ├── rules/
│   │   └── project.instructions.md
│   └── hooks/
│       └── hooks.json
├── .mcp.json                                      # Legacy MCP server definitions
├── commands/
│   ├── do-thing.md                                # → IAgentPluginCommand
│   └── other.md
├── skills/
│   └── my-skill/
│       └── SKILL.md                               # → IAgentPluginSkill
└── agents/
    └── helper.md                                  # → IAgentPluginAgent
```

## Marketplace & Installation

### IPluginMarketplaceService

Manages the catalog of available and installed plugins:

- **Fetch** — reads `chat.plugins.marketplaces` config (GitHub shorthand, Git URLs, or file URIs), fetches `marketplace.json` from each, and returns parsed `IMarketplacePlugin` entries.
- **Installed storage** — persists `{ pluginUri, relativePath?, enablementUri?, marketplace, name? }` entries in `agent-plugins/installed.json`. Managed plugins resolve `relativePath` against the current plugin home so moving a portable installation does not invalidate them; external plugins retain absolute URIs. Escaping relative paths fall back to `pluginUri` and are removed or replaced with a valid managed path during migration. Descendant paths preserve plugin-directory casing and use the same casing policy as containment, including on macOS. Legacy entries under the current home and relocated absolute URIs are migrated at startup and after external edits. The store serializes its own file operations and preserves pending local changes instead of publishing stale migration results. Migration uses the file service's existing modification-time and etag checks; detected conflicts are reloaded and rescheduled. This is best-effort protection, not a cross-process transaction: same-size edits, unchanged timestamps, and changes after validation can still be overwritten. A stable `enablementUri` preserves each profile's enablement decisions through `IAgentPluginEnablementService`, including in-window profile switches and after another profile rewrites the shared manifest. Updates that move an installation transfer this identity from its previous recorded URI; a stale update whose source was already removed retains the target's established identity.
- **Trust** — marketplace canonical IDs must be explicitly trusted before install proceeds (`chat.plugins.trustedMarketplaces.v1`). Generic Git repository paths are case-sensitive for identity, deduplication, and strict marketplace policy matching; only GitHub.com owner/repository identities are case-folded. Host names remain case-insensitive.
- **Trust upgrade** — legacy generic Git trust IDs were lowercased and cannot safely be migrated to an exact repository. Generic Git sources require one-time approval again when no strict policy applies; new approvals use a `case-sensitive:` prefix in the trust store. Existing GitHub approvals and strict-policy authorization are unchanged. Path case includes the `.git` suffix: `Catalog.GIT` may be a different repository from `Catalog.git` on a generic Git host, even though both suffixes are recognized by the parser.
- **Auto-update** — checks eligible installed marketplaces approximately every 24 hours and reports their canonical IDs through `marketplacesWithUpdates`. Managed `extraKnownMarketplaces.<name>.autoUpdate` values override `extensions.autoUpdate` for that marketplace; undefined entries inherit the global setting. Checks and updates are restricted to enabled marketplaces and still enforce `strictKnownMarketplaces`.
- **GitHub discovery and caching** — uses the shared anonymous GitHub client, resolving the configured ref (or `main` when omitted) once per discovery and reading definition candidates at that immutable commit. Parsed catalogs retain their 8-hour persisted cache. On a cache miss, ref resolution can revalidate a shared ETag with GitHub; forced refresh bypasses both the catalog cache and ref ETag caching. Raw definition downloads are uncached. Private repositories retain clone-based discovery.
- **GitHub request priority** — user-requested discovery uses the interactive lane. Metadata hydration, recommendation checks, and automatic updates use the background lane for both ref resolution and definition downloads, independently of whether the catalog cache is bypassed.

### Marketplace Definition Files

Checked in order per repository:
1. `marketplace.json` → `MarketplaceType.OpenPlugin`
2. `.plugin/marketplace.json` → `MarketplaceType.OpenPlugin`
3. `.github/plugin/marketplace.json` → `MarketplaceType.Copilot`
4. `.claude-plugin/marketplace.json` → `MarketplaceType.Claude`

The first definition containing a plugins array wins; catalogs from different configured marketplaces are combined. GitHub raw definitions use the shared client's 1 MiB text limit. An oversized response reports a marketplace error rather than selecting a lower-priority definition or falling back to cloning.

### IPluginInstallService

Orchestrates install and update workflows:

- `installPlugin()` — checks marketplace trust, delegates to the appropriate source strategy to ensure files are locally available, and registers the plugin in installed storage.
- `installPluginFromSource()` — installs from a source string: GitHub shorthand (`owner/repo`), a git clone URL, or a local folder path (`file://` URI, absolute path, or `~`-prefixed path). Local folders are inspected to decide whether they are a marketplace (registered under `chat.plugins.marketplaces`) or a standalone plugin (registered under `chat.pluginLocations`).
- `updatePlugin()` / `updateAllPlugins()` — pulls latest changes for cloned repositories and re-runs package-manager installs where applicable.

### Plugin Source Strategies (IPluginSource)

Supported `PluginSourceKind` values have a strategy that knows how to compute cache paths, provision files, update, and clean up. Archive entries are retained for discovery so that Local harness install and content-resolution attempts can report that installation requires the Copilot harness. They have no workbench install or update strategy, and the workbench does not download or extract archives. If a Git marketplace's only entry switches to an archive, Local can still load the existing installation from its on-disk plugin manifest.

| Kind | Provisioning | Cache path |
|------|-------------|------------|
| `RelativePath` | No-op (lives inside marketplace repo) | `<marketplaceRepository>/<path>` |
| `GitHub` | `git clone` / `git pull` | `<cacheRoot>/github.com/<owner>/<repo>[/ref_<ref>]` |
| `GitUrl` | `git clone` / `git pull` | `<cacheRoot>/<host>/<path>[/ref_<ref>]` |
| `Npm` | `npm install` in terminal | `<cacheRoot>/npm/<sanitized-package>/` |
| `Pip` | `pip install` in terminal | `<cacheRoot>/pip/<package>/` |

GitHub marketplace repositories use `<cacheRoot>/<host>/<path>` when unpinned and the isolated `<cacheRoot>/.marketplace-repositories/<host>/<path>/ref_<ref>` namespace when pinned. Storage-indexed legacy GitHub locations remain usable while valid. Generic Git marketplaces use `<cacheRoot>/.marketplace-repositories/git/<identity-digest>`, with a lowercase hexadecimal digest of the complete case-preserving canonical ID, including any ref. This isolates repository, suffix, and ref case variants on case-insensitive filesystems. Ambiguous legacy Git cache paths and index entries are not reused; repositories are cloned into the new namespace without deleting old installations.

## Configuration & Storage Keys

### Configuration
| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `chat.pluginsEnabled` | boolean | `true` | Master switch for the plugin system |
| `chat.pluginLocations` | `Record<string, boolean>` | `{}` | Local plugin directories to discover |
| `chat.pluginMarketplaces` | `string[]` | `[]` | Marketplace references to fetch from |

### Enterprise customization lockdown

The managed customization controls are complementary:

- `strictKnownMarketplaces` restricts which marketplace sources may provide plugins.
- `strictPluginOnlyCustomization` blocks standalone user and workspace skills, agents, hooks, instructions, and MCP servers, plus executable Copilot extensions from user, workspace/project, and session directories. Eligible plugin contributions remain available.
- `allowManagedMcpServersOnly` makes the managed MCP allowlist authoritative; lower-layer allow entries cannot broaden it and deny entries remain restrictive.
- `allowManagedHooksOnly` permits plugin hooks only when managed `enabledPlugins` force-enables the plugin. User/workspace hooks and hooks from otherwise user-enabled plugins do not load.

`strictPluginOnlyCustomization` does not replace strict marketplace enforcement. Hardened deployments apply both controls when plugin source and standalone customization provenance must both be constrained.

In Copilot Agent Host sessions, the runtime reads `strictPluginOnlyCustomization` from Copilot managed settings, including its array form, and applies it to the customizations it discovers. The user and workspace skills and agents that VS Code forwards (for example, from configured skill locations), and every MCP server it forwards (for example, from VS Code's `mcp.json` or an extension), are bundled separately from other synced content. The host passes them through the SDK's `skillDirectories`, `customAgents`, and session `mcpServers` instead of `pluginDirectories`, so the runtime treats them as standalone customizations rather than plugin content. Extension and built-in skills and agents stay in the synced plugin, matching the workbench lockdown, which blocks only standalone prompt files. Executable Copilot extensions remain runtime-owned: the runtime filters standalone roots, verifies eligible plugin provenance, and enforces current policy before invoking VS Code's launch resolver.

### Storage (ApplicationScope, MachineTarget)
| Key | Description |
|-----|-------------|
| `chat.plugins.installed.v1` | Legacy installed marketplace plugins, migrated to `agent-plugins/installed.json` |
| `chat.plugins.trustedMarketplaces.v1` | User-trusted marketplace canonical IDs |
| `chat.plugins.lastFetchedPlugins.v2` | Last marketplace fetch results (persisted until next fetch) |
| `chat.plugins.marketplaces.githubCache.v1` | GitHub API response cache (8 hour TTL) |
| `chat.plugins.lastUpdateCheck.v1` | Timestamp of last periodic update check |

### Enablement Storage
Stored in `StorageScope.APPLICATION`, so every window and profile (including the Agents Window's `agents` profile) shares the same switches. Values from non-default profiles are merged in once, "off wins" (`customizationEnablementStorage.ts`).

| Key | Description |
|-----|-------------|
| `agentPlugins.enablement` | Per-plugin enable/disable state (shared `EnablementModel`) |
| `agentPlugins.enablementIdentities` | Aliases from relocated install URIs to the URI their enablement is stored under |

## Reactivity Model

The entire system is built on `IObservable`:

1. **Configuration observables** (`observableConfigValue`) — push changes when settings are modified.
2. **Discovery observables** — each `IAgentPluginDiscovery` exposes an `IObservable<readonly IAgentPlugin[] | undefined>` updated on filesystem changes after the first scan completes.
3. **Service-level derived** — `AgentPluginService.plugins` is a `derived()` that waits for all discovery observables, aggregates their plugin lists, and sorts by URI.
4. **Per-plugin observables** — each `IAgentPlugin` has observable properties for hooks, commands, skills, agents, and MCP definitions that update independently on file changes.
5. **UI bindings** — views and editors use `autorun()` / `derived()` to reactively render plugin state.

## Integration Points

- **Chat prompts** — plugin hooks are contributed to the prompt system via the hook infrastructure.
- **MCP servers** — plugins can define stdio and remote MCP servers. Agent Plugins v1 validates Streamable HTTP and legacy SSE declarations before passing remote servers to the existing MCP transport auto-detection.
- **AI Customization UI** — the AI customization views aggregate plugin stats alongside MCP servers, prompts, and other customization surfaces.
- **Extension API** — the plugin system is internal; there is no public `vscode` API surface for third-party access.

## Key Design Patterns

- **Strategy pattern** — the separate strict Agent Plugin and permissive legacy adapters, plus source strategies (`IPluginSource`), keep portable validation isolated from backward-compatible host behavior.
- **Discovery registry** — `agentPluginDiscoveryRegistry` decouples discovery implementations from the core service via priority-ordered `SyncDescriptor0<IAgentPluginDiscovery>` registration.
- **Disposable management** — plugin entries are tracked in a `Map` keyed by URI string, each with its own `DisposableStore` for file watchers. Removal or format changes dispose the store.
- **Debounced refresh** — filesystem changes trigger a 200 ms `RunOnceScheduler` to batch rapid edits into a single re-read.
- **Collision enablement** — multiple discoveries may produce equivalent plugins from different install roots; the service groups them by canonical identity so only the highest-priority copy is enabled by default, while enabling any copy disables the other copies in the same group.
- **Lazy instantiation** — the service is registered as `InstantiationType.Delayed` and only created on first injection.

Synthetic `.plugin/plugin.json` plus `.mcp.json` bundles created by customization synchronization remain legacy Open Plugin packages. Root Agent Plugin recognition is also used for direct standalone installs, but `MarketplaceType.OpenPlugin` and the existing marketplace protocol remain unchanged because Agent Plugins v1 defines no marketplace format.

The synced bundle can also contain client-authored instruction rules without source files. Remote Copilot sessions receive an always-applied image rule through this path: use an absolute Markdown image path, and call `view` once only if no tool has already returned the image. The client resolves matching paths from raster image bytes in that chat's tool results, including restored history, without requiring the original sandbox file. Path inference accepts common path arguments and avoids ambiguous multi-image or multi-path results; stable host-provided resource identities remain the long-term solution.

Provider adapters do not delegate strict packages to legacy SDK plugin discovery. Copilot explicitly receives skills and MCP, Codex explicitly receives skills and MCP, and Claude explicitly receives remote MCP. Remote MCP transport selection remains the responsibility of each provider's existing auto-detection. The Claude SDK currently has no external skill-directory API or per-server stdio working-directory option, so strict Claude skills and stdio MCP are skipped rather than reinterpreted.
