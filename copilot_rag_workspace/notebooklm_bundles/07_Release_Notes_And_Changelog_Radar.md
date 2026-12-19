# COMPENDIO RAG NOTEBOOKLM: 07_Release_Notes_And_Changelog_Radar
- **Generado (UTC)**: 2026-12-19T16:45:11.749722+00:00
- **Total Palabras**: 21,457 / 500,000 máx.
- **Instrucción de Citación para NotebookLM**: Al responder consultas técnicas, citar siempre el identificador `DOCUMENT_SOURCE` y la `CANONICAL_URL` declarados en el encabezado de cada sección.


---
# DOCUMENT_SOURCE: microsoft_vscode-docs::release-notes/v1_150.md
- **CANONICAL_URL**: https://code.visualstudio.com/updates/v1_150
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode-docs/main/release-notes/v1_150.md
- **SHA256_FINGERPRINT**: `6a68c90dbce7ef3dd94a4f8d91612453b20809a7044352d22d1416f0fd2929c2`
- **LAST_VERIFIED_UTC**: 2026-12-09T10:29:36.752765+00:00
---

**MetaDescription**: Learn what's new in Visual Studio Code 1.150

# Visual Studio Code 1.150

## Release highlights

This week, working across folders and repositories no longer requires separate sessions. Keep working from your phone or browser, and give agents the runtime context they need to help diagnose bugs.

* [Multi-root workspaces](#multi-root-workspace-support-experimental): Work across multiple local folders and Git repositories in one Agents window session (Experimental).

* [Remote sessions (Experimental)](#model-routers-on-remote-agent-hosts-experimental): Use your own model routers and model API keys across remote agent hosts.

* [Continue on web or mobile](#continue-sessions-on-the-web-or-on-your-phone-experimental): Check progress or answer an agent's questions in your browser, or scan a QR code to pick up the session in GitHub Mobile (Experimental).

* [Debug session context](#add-debug-session-context-to-chat): Attach a debug session or paused debugger items to chat so an agent can help diagnose a bug without you copying runtime details.

* [Sandbox profiles](#sandbox-profiles-for-remote-environments): Reuse sandbox settings across remote agent hosts while applying different rules where needed.

* [SHA-256 Git repositories](#support-for-sha-256-repositories): Work with repositories that use SHA-256 commit hashes in Source Control and agent workflows.

<br/>

Join us live on December 15 for [**GitHub Copilot Day**](http://aka.ms/githubcopilotday?referrer=vs-code-release-notes) and see how to use Copilot wherever you work. Watch developers take real coding tasks from idea to merge, see how Copilot Fusion picks the right models for each task, and learn how automations can handle repeat work.

Happy coding!

## Agents

### Multi-root workspace support (Experimental)

**Setting**: ``sessions.workspaces.enabled``

Tasks often span more than one folder or repository. You can work across multiple local folders and Git repositories in a single Agents window session, either by adding folders on the fly to a session or by saving reusable workspaces.

* **Multi-folder sessions.** Add local folders before sending a prompt or during a running chat with **Add Context** > **Folder**, and remove added folders anytime except the default folder. This works without enabling any setting.
* **Reusable workspaces.** Create named `.code-workspace` workspaces with custom icons, colors, and a default folder from **New** > **New Workspace**, and group sessions by workspace in the Sessions list.
* **Per-repository changes and worktrees.** Filter, commit, and discard changes per Git repository in the **Changes** tab, or select **New Worktree for All Folders** to create a separate worktree for each Git repository in the session up front.
* **Editor handoff.** Move local multi-root workspaces between editor windows and the Agents window with **Open in Agents** and **Open in Editor**.

<video src="images/1_150/multi-root-workspace-2026120801.mp4" title="Video showing creating a reusable multi-root workspace in the Agents window, running a prompt across both repositories with New Worktree for All Folders, filtering per-repository changes in the Changes tab, and continuing both repositories in the Editor window." autoplay loop controls muted></video>

Multi-root workspace sessions apply to local sessions on your computer, not remote hosts, Dev Containers, or Cloud sessions. Custom instructions such as `AGENTS.md` and `.github/copilot-instructions.md` load only from the default folder in the workspace.

Learn more about [working across multiple folders and workspaces in the Agents window](https://code.visualstudio.com/docs/agents/run/agents-window#_work-across-multiple-folders-and-workspaces).

### Resume agent sessions after VS Code restarts

**Setting**: ``chat.agentHost.resumeSessionsAfterRestart``

You no longer have to wait for your agents to finish before you update VS Code. When VS Code restarts, for example because of an update, local [Copilot harness](https://code.visualstudio.com/docs/agents/run/agent-harnesses) sessions that were still active will continue automatically once VS Code is back.

Sessions that are waiting for your input, such as a tool confirmation or a question, don't continue on their own, so VS Code still warns you about them before it restarts.

To also continue sessions after you quit VS Code, set ``chat.agentHost.resumeSessionsAfterRestart`` to `afterShutdown`, or set it to `off` to turn off this behavior.

### Use your own model keys on remote agent hosts (Experimental)

**Setting**: ``chat.agentHost.byokModels.directEndpoints.enabled``

Previously, models you [add with your own API key](https://code.visualstudio.com/docs/agent-customization/model-providers#_bring-your-own-language-model-key) (BYOK) weren't available in [remote agent host sessions](https://code.visualstudio.com/docs/agents/run/remote-agent-sessions). For local sessions, every request went through VS Code before it reached your provider.

With ``chat.agentHost.byokModels.directEndpoints.enabled``, VS Code shares your BYOK provider groups with your local and remote agent hosts. The agent host then calls each provider's endpoint directly with the group's API key. Azure providers that use your Microsoft account instead of an API key also work.

Your BYOK models appear in the model picker for sessions on remote agent hosts, such as hosts you connect to over SSH, a dev tunnel, or WSL. Agent hosts keep your keys in memory only. A remote host only receives models with public HTTPS endpoints that it can reach, so a model on your machine or local network, such as Ollama on `localhost`, is only available in local sessions.

This feature is still experimental. Give it a try, and let us know about any problems by [filing an issue](https://github.com/microsoft/vscode/issues).

### Model routers on remote agent hosts (Experimental)

**Setting**: ``chat.copilot.modelRouter.enabled``

Previously, a session on a [remote agent host](https://code.visualstudio.com/docs/agents/run/remote-agent-sessions) only offered the [model routers](https://code.visualstudio.com/docs/agent-customization/automatic-model-selection#_use-model-routers) that are stored on the remote machine and not the ones on your computer.

VS Code now shares the routers on your computer with the remote agent hosts it connects to directly, such as hosts you connect to over SSH, a dev tunnel, or WSL. Your routers appear on the **Routers** tab of the model picker in sessions on those hosts. From there, you can select **New Router**, or open a router's details and select **Edit Router**, to create or change a router without leaving the remote session.

Routing happens on the remote host, so a route can only use the models that are available there. Anyone that connects to that host can read the router configuration you share on it. A computer shared as a GitHub environment doesn't receive your routers and offers the routers stored on that computer instead.

## Agent sessions

### Continue sessions on the web or on your phone (Experimental)

**Setting**: ``chat.agentHost.openOnWebAndMobile.enabled``

Keep a code-change session moving when you step away from your development machine by checking the agent's progress or answering its questions. Scan a QR code to continue the session in GitHub Mobile, or open it in the Agents window in your browser.

To continue a session, select **Continue on** > **Web** or **Mobile** from its context menu or **More Actions** menu. You can also select **Continue on Web** or **Continue on Mobile** under the last response.

This works for cloud sessions, sessions on computers shared as GitHub environments, and local sessions. If needed, VS Code offers to share your computer as a GitHub environment. Sessions on computers shared through dev tunnels can continue on the web only.

![Screenshot showing the Continue on Mobile dialog with a QR code that opens the session in GitHub Mobile and links to download the app for iOS or Android.](images/1_150/continue-on-mobile-qr-code.webp)

### Identify sessions that need follow-up (Preview)

**Setting**: ``sessions.list.needsYou.enabled``

Agents sometimes end a turn with a plain-text question, such as "Should I also update the tests?", instead of using a question prompt. This can make a session look finished and go unnoticed even though it still needs your response.

With the setting enabled, a Copilot decision model checks the last message of finished sessions and flags those that need your response. The session shows the same icon as a session waiting for input in every sessions-list grouping, whether or not [Inbox mode](https://code.visualstudio.com/docs/agents/run/sessions/organize-sessions#_triage-sessions-with-inbox-mode) is enabled. In Inbox mode, flagged sessions also appear above other finished sessions.

![Screenshot showing a session flagged with the needs-input icon in the sessions list because the agent ended its turn by asking in plain text whether to use a light or dark theme.](images/1_150/needs-you.webp)

The hover and screen reader label of the session explain why it is flagged. This feature sends session titles and the last agent message to the decision model with your Copilot account. Administrators can control it with the `ChatSessionsDecisionModels` policy.

### Inbox priorities (Preview)

**Settings**: ``sessions.list.inboxPriorities.enabled``, ``sessions.list.inboxPrioritiesHint.enabled``

[Inbox mode](https://code.visualstudio.com/docs/agents/run/sessions/organize-sessions#_triage-sessions-with-inbox-mode) groups your Agents Window sessions by what needs your attention. However, priorities differ from person to person, so Inbox can use a Copilot decision model to raise sessions that match your own priorities.

With ``sessions.list.inboxPriorities.enabled``, you can describe your priorities in `~/.copilot/inbox.md`: each heading is a priority, and the text below it describes the priority. Sessions that match a priority appear first in their Inbox section, whether they are in inbox, working, on hold, or acknowledged.

Run **Edit Inbox Priorities** from the Inbox **...** menu or the Command Palette to create the file with commented examples and open it.

![Screenshot showing inbox.md with an Improve the inbox priority heading and a description to polish the experience and consider more features.](images/1_150/inbox-markdown-2026120701.webp)

When ``sessions.list.inboxPrioritiesHint.enabled`` is on and you haven't written any priorities yet, inbox shows a hint with keyboard-accessible actions to edit your priorities or dismiss the hint.

![Screenshot showing the Tell Inbox what matters to you hint with an Edit Priorities button and a dismiss action.](images/1_150/inbox-priorities-2026120701.webp)

The hover and screen reader label of a session name the matched priority. Matching a priority doesn't change a session's Inbox category. This feature sends session titles, the last agent message, and your priorities to the decision model with your Copilot account. Administrators can control it with the `ChatSessionsDecisionModels` policy.

### Mark inbox sessions as high priority (Experimental)

**Setting**: ``sessions.list.inboxHighPriority.enabled``

Keep an important session more noticeable as it moves between **Inbox**, **Working**, and **Acknowledged**, without pinning it or changing its status. Select **Mark as High Priority** from the context menu of one or more sessions. Flagged sessions appear first in their current section, and the usual sort order still applies within each priority tier.

Select the flag on a row, or press ``Enter`` or ``Space`` on it, to clear the priority of that session without opening it. Screen readers announce the high-priority state. This feature is available by default in Inbox mode, and you can turn it off with ``sessions.list.inboxHighPriority.enabled``.

<video src="images/1_150/inbox-high-priority.mp4" title="Video showing sessions being marked and unmarked as high priority in Inbox mode." autoplay loop controls muted></video>

### Inbox category tabs (Experimental)

**Setting**: ``sessions.list.inboxTabs.enabled``

If you prefer switching between inbox categories over expanding and collapsing them, enable ``sessions.list.inboxTabs.enabled`` to show **Inbox**, **Working**, **On Hold**, and **Acknowledged** as tabs above the sessions list. When the sidebar is too narrow for the labels, the tabs show the category icons instead. Use the `kbst(Left)` and `kbst(Right)` arrow keys to switch categories, and `kbst(Tab)` to move into the list. Pinned sessions, drafts, and archived sessions keep their own sections.

<video src="images/1_150/inbox-tabs-2026120701.mp4" title="Video showing Inbox category tabs in the Agents window." autoplay loop controls muted></video>

## Agent sandboxing

### Repair missing sandbox dependencies on Linux agent hosts

When [agent sandboxing](https://code.visualstudio.com/docs/agents/run/agent-sandboxing) is enabled on a Linux agent host (such as a remote Linux host, WSL, or local Linux machine), it requires system dependencies like Bubblewrap (`bwrap`) and `slirp4netns`. Previously, if any of these dependencies were missing, you had to leave chat to install or configure them.

Now, the sandbox warning banner in chat includes a repair action. Selecting **Repair** checks what is missing on that host and walks you through fixing it:

* Shows the missing packages and exact commands before running anything.
* Runs the installation in a terminal on the session's host, where you can enter your `sudo` password if prompted.
* Asks for a separate confirmation before changing any system security settings, such as unprivileged user namespaces.
* Re-checks the sandbox when installation finishes and offers to restart the agent host so the changes take effect.

<video src="images/1_150/sandbox-repair.mp4" title="Video showing the sandbox warning banner's Repair action installing missing Bubblewrap and slirp4netns packages on a remote Linux agent host, confirming a system security setting change, restarting the remote agent host, and retrying the command inside the sandbox." autoplay loop controls muted></video>

Learn more about [installing sandbox dependencies](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_install-missing-sandbox-dependencies).

### Sandbox profiles for remote environments

[Sandbox profiles](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_use-sandbox-profiles-for-remote-hosts) let you save reusable sets of agent sandbox settings and assign different rules to each remote agent host. Sandbox profiles are now enabled by default.

You can create and manage sandbox profiles with **Sandbox: Manage Sandbox Profiles** and assign different rules to each remote agent host in **Manage Remote Environments** in the Agents window.

Changes you make to a profile will sync to your remote hosts, and if a conflict occurs between your local copy and the host's copy, you can explicitly update the host with your local version by using the **Sync** button in **Manage Remote Environments**.

## Editor experience

### Cards in the multi diff editor

**Setting**: ``multiDiffEditor.experimental.variant``

Review multi-file changes by file in the multi diff editor, which displays each file in its own card, for example when you view all changes of a commit. To go back to the previous layout, set ``multiDiffEditor.experimental.variant`` to `noCards`.

| After | Before |
| --- | --- |
| ![Screenshot of the multi diff editor showing the changes of three files, each in its own card with a border and rounded corners.](images/1_150/multi-diff-editor-cards.webp) | ![Screenshot of the previous multi diff editor showing the changes of the same three files without cards, separated only by their file headers.](images/1_150/multi-diff-editor-no-cards.webp) |

### Actions for new untitled files

**Setting**: ``workbench.editor.experimental.emptyEditorHintActions``

The redesigned empty editor experience for new untitled files is now enabled by default. Instead of showing inline links on the first line, a list of actions is shown. This lets you start typing immediately without accidental clicks. There are several actions available, such as generating code, selecting a language, reopening the file in another editor such as the Markdown editor, or starting a new chat editor.

You can start typing or select **dismiss** to hide the hint for the current editor, or select **Don't Show Again** to turn off empty editor hints altogether.

![Screenshot of a new empty untitled editor showing the tab bar, line 1 clear at the top with the cursor, and the centered action list below with Generate Code, Select a Language, Open in Markdown Editor, New Chat Editor, and the footer with clickable dismiss and Don't Show Again links.](images/1_150/untitled-file-hint-actions.webp)

### Modern file icons in color

You can now add color to the Modern file icons while keeping the same file and folder associations. Run **Preferences: File Icon Theme** and select **VS Code Modern Color Icons**.

![Screenshot showing the same Explorer tree side by side, with colorful Modern file icons on the left and monochrome Modern file icons on the right.](images/1_150/modern-icons-comparison.webp)

### Find icons by meaning

Icon pickers now search aliases, tags, categories, and descriptions, so you can find an icon without knowing its exact name. For example, search for `test` in a terminal's **Change Icon** picker to find testing-related icons.

![Screenshot showing the terminal Change Icon picker with test in the search field and testing-related icons in the results.](images/1_150/icon-search-test.webp)

### Sharper GPU rendering on Windows (Experimental)

**Setting**: ``editor.experimentalGpuAcceleration``

The experimental GPU renderer that we [introduced in the last release](https://code.visualstudio.com/updates/v1_149#_gpu-rendering-in-the-editor-experimental) now renders text like the DOM editor on Windows:

* **ClearType**: text uses LCD (subpixel) antialiasing, like the rest of VS Code, instead of grayscale antialiasing that looked blurry ([#351651](https://github.com/microsoft/vscode/issues/351651)).
* **No more drifting text**: at display scales and zoom levels such as 125% or 175%, letters no longer drift away from the cursor and the selection or overlap each other ([#351715](https://github.com/microsoft/vscode/issues/351715)).
* **Crisper edges**: text baselines, selections, and other backgrounds line up with whole device pixels, so they look sharp at fractional display scales and when you zoom out.

![Zoomed-in comparison of the same code drawn by the GPU renderer on Windows: before, with grayscale antialiasing, and after, with ClearType antialiasing, which adds colored fringes to the edges of the letters.](images/1_150/gpu-cleartype-before-after.webp)

![Closer comparison of a gray comment drawn by the GPU renderer on Windows: before, every pixel of the letters is a shade of gray, and after, with ClearType, the edges of the letters have colored fringes.](images/1_150/gpu-cleartype-before-after-zoomed.webp)

The GPU renderer also works in notebook cells now, with line numbers and cell backgrounds ([#351726](https://github.com/microsoft/vscode/issues/351726)).

ClearType requires WebGPU. When VS Code falls back to WebGL2, text stays grayscale.

To try it, set ``editor.experimentalGpuAcceleration`` to `on`. Let us know how it works for you by [filing an issue](https://github.com/microsoft/vscode/issues).

## Source control

### Support for SHA-256 repositories

VS Code now supports Git repositories that use SHA-256 object IDs (64-character commit hashes), which are available in [public preview on GitHub](https://github.blog/changelog/2026-12-03-sha-256-git-repositories-are-now-in-public-preview/). You can work with SHA-256 repositories across the built-in Git integration and agent workflows just as you do with SHA-1 repositories.

## Debugging

### Add debug session context to chat

Diagnose and fix bugs with an agent by attaching a running debug session or paused debugger items to a prompt in the Chat view.

In an editor window's Chat view, select **Add Context** (`+`) > **Debug Session** to attach a running or paused session, or right-click a session in **Call Stack** or an item in **Variables** or **Watch** and select **Add to Chat**.

A full session attachment captures a point-in-time snapshot of the session state, call stack, breakpoints, watch expressions, loaded variables, and recent **Debug Console** output, including in remote workspaces and with remote Agent Hosts.

<video src="images/1_150/debug-session-context-short-2026120701.mp4" title="Video showing debugging and fixing a runtime failure in the Chat view: reproducing the TypeError, attaching the paused debug session as context, adding a regression test and minimal fix, reviewing the diff, and verifying the fix with tests and the integrated browser." autoplay loop controls muted></video>

Attaching a debug session doesn't give the agent live debugger control, and the snapshot stays attached even if the session ends before you send. Learn more about [adding debug session context to chat](https://code.visualstudio.com/docs/chat/copilot-chat-context#_add-debug-session-context) or follow the [guide for debugging and fixing a bug with an agent](https://code.visualstudio.com/docs/agents/guides/fix-a-bug-with-agents).

## Extension authoring

### Finalized `workspace.isAgentManaged`

The `workspace.isAgentManaged` API is now finalized, letting extensions determine if the current workspace is managed by an agent. Currently, this means that the workspace is in the Agents Window.

## Deprecated features and settings

### New deprecations in this release

None

### Upcoming deprecations

* [The Local harness is deprecated](https://code.visualstudio.com/updates/v1_146#_copilot-harness-and-deprecation-of-the-local-harness) and will be removed in February 2027.

## Thank you

Contributions to `vscode`:

* [@gdomingu (Gabe D)](https://github.com/gdomingu): Update copilotUpgrade path for GitHub settings [PR #346089](https://github.com/microsoft/vscode/pull/346089)
* [@Orrison (Kevin Ullyott)](https://github.com/Orrison): Inbox mode: use a date and time picker for custom Snooze [PR #352032](https://github.com/microsoft/vscode/pull/352032)
* [@Project516 (project516)](https://github.com/Project516): fix: use XDG_RUNTIME_DIR for long portable IPC socket paths [PR #351688](https://github.com/microsoft/vscode/pull/351688)

Contributions to `node-pty`:

* [@AdzerKI (Konstantin Adzer)](https://github.com/AdzerKI): fix: walk /proc/self/fd when close_range is not available [PR #1012](https://github.com/microsoft/node-pty/pull/1012)

### Issue tracking

Contributions to our issue tracking:

* [@gjsjohnmurray (John Murray)](https://github.com/gjsjohnmurray)
* [@RedCMD (RedCMD)](https://github.com/RedCMD)
* [@IllusionMH (Andrii Dieiev)](https://github.com/IllusionMH)
* [@albertosantini (Alberto Santini)](https://github.com/albertosantini)

---

We really appreciate people trying our new features as soon as they are ready, so check back here often and learn what's new.

>If you'd like to read release notes for previous VS Code versions, go to [Updates](https://code.visualstudio.com/updates) on [code.visualstudio.com](https://code.visualstudio.com).

<a id="scroll-to-top" role="button" title="Scroll to top" aria-label="scroll to top" href="#"><span class="icon"></span></a>
<link rel="stylesheet" type="text/css" href="css/inproduct_releasenotes.css"/>


---
# DOCUMENT_SOURCE: microsoft_vscode-docs::release-notes/v1_151.md
- **CANONICAL_URL**: https://code.visualstudio.com/updates/v1_151
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode-docs/main/release-notes/v1_151.md
- **SHA256_FINGERPRINT**: `784e1814619cc37582a0fff143c73b05bbc03c6fd9e0525fce7b3b09d6d6cf4f`
- **LAST_VERIFIED_UTC**: 2026-12-19T04:31:03.001968+00:00
---

**MetaDescription**: Learn what's new in Visual Studio Code 1.151

# Visual Studio Code 1.151

**Update 1.151.1**: The update addresses these [security issues](https://github.com/microsoft/vscode/issues?q=is%3Aissue+is%3Aclosed+milestone%3A1.151.1).

## Release highlights

This week, keep agent work moving when you switch devices or disconnect, and spend less time writing Markdown syntax.

* [GitHub environments are generally available](#github-environments-are-generally-available): Share your development machine so you can pick up an agent session from another device or Copilot experience.

* [Automations (Preview)](#automations-on-github-environments-preview): Manage recurring tasks remotely or keep scheduled tasks running after all clients disconnect.

* [Apple container (Experimental)](#run-dev-containers-with-apple-container-experimental): Run Dev Containers in the Agents window without Docker on Apple silicon Macs.

* [Custom agent handoffs (Experimental)](#custom-agent-handoffs-in-the-agent-host-experimental): Move from planning to implementation without starting a new chat by handing off to another custom agent in an Agent Host session.

* [Markdown editor](#insert-content-from-the-markdown-editor-gutter): Insert tables, code blocks, and Mermaid diagrams from the gutter, or [edit Mermaid flowcharts directly](#edit-mermaid-flowcharts-in-the-markdown-editor-experimental) (Experimental).

<br/>
Happy coding!

## Agent sessions

### GitHub Environments are generally available

[GitHub environments](https://code.visualstudio.com/docs/agents/run/remote-agent-sessions#_github-environments) let you share your development machine so you can access it remotely and continue agent sessions from another device, such as with the GitHub Mobile app.

The sessions run on the host machine, so it must stay online for the remote agent sessions to continue.

### Automations on GitHub environments (Preview)

**Setting**: ``chat.automations.githubEnvironments.enabled``

With [automations](https://code.visualstudio.com/docs/agents/run/automations), you can run recurring agent tasks. With GitHub environments, you can now manage automations that are configured and running on a host machine shared as a GitHub environment.

Start by adding a host folder from the client in the new session view to manage automations for that folder. ([microsoft/vscode#353052](https://github.com/microsoft/vscode/issues/353052))

Enable the setting on both computers to try it. It is off by default.

### Run scheduled automations with no connected clients (Preview)

**Setting**: ``chat.automations.runInBackground``

Previously, when a scheduled automation was set to run, you needed to keep a client connected for it to execute. In this update, you no longer need to keep a client connected for scheduled automations to run.

When you enable this setting, a host is started with `code agent host` to handle scheduled automations in the background, even if no clients are connected. The host will continue running and executing scheduled tasks as long as the computer remains awake and operational.

### Mark all quick chats as done

[Quick chats](https://code.visualstudio.com/docs/agents/run/agents-window#_start-a-quick-chat) are handy for one-off questions, but they can pile up in the **Chats** section of the sessions list.

You can now clear them in one step: hover over the **Chats** header and select **Mark All as Done**, or right-click the header and select it from the context menu. You can undo the action or restore the chats later from **Done**. ([microsoft/vscode#324483](https://github.com/microsoft/vscode/issues/324483))

![Screenshot showing the Chats section header in the Agents window sessions list, with the Mark All as Done button highlighted next to New Quick Chat.](images/1_151/quick-chats-mark-all-as-done.webp)

### Computer use in cloud sessions (Preview)

Copilot can now interact with desktop applications and a browser in [cloud sessions](https://code.visualstudio.com/docs/agents/run/cloud-sandbox-sessions). It can run, test, and debug your app inside the cloud sandbox without accessing applications or files on your computer.

Open **Desktop** in the Agents window to follow along. For example, ask Copilot to open a to-do app, add a task, and mark it complete.

<video src="images/1_151/cloud-session-computer-use.mp4" title="Video showing where to open Desktop in the Agents window, the prompt to test a to-do app, and the recorded result confirming that the task was completed." autoplay loop controls muted></video>

### Forward ports from cloud sessions (Preview)

You can now try a web app or API running in a cloud session without checking out the code locally or deploying it to a staging environment.

Ask Copilot to start your app and forward its port, or forward it yourself. In the **Ports** panel in the Agents window or the **Agent Ports** panel in the editor, select **Forward a Port** and enter the port number.

<video src="images/1_151/cloud-session-port-forwarding.mp4" title="Video showing how to forward port 3000 from the Agent Ports panel in the editor window." autoplay loop controls muted></video>

Select **Open in Browser** to try your app. You can also copy the forwarded address or stop forwarding the port from the panel. The address is private and only accessible to you when you're signed in with your GitHub account.

## Agents

### Run Dev Containers with Apple container (Experimental)

**Settings**: ``chat.agentHost.devContainer.appleContainer.enabled``, ``chat.agentHost.devContainer.containerEngine``

On Apple silicon Macs running macOS 26 or later, Dev Containers in the Agents window can run with [Apple container](https://github.com/apple/container), Apple's `container` CLI. This means you don't need Docker on your machine.

Run **Agents: Install Apple Container** to install it. Apple container doesn't support Docker Compose configurations or terminal sandboxing. Learn more about [choosing a container engine](https://code.visualstudio.com/docs/agents/run/dev-containers#_choose-a-container-engine-experimental).

### Custom agent handoffs in the Agent Host (Experimental)

**Setting**: ``chat.agentHost.handoffs.enabled``

With the Local harness, custom agent configurations could define handoffs that transfer conversations between agents, such as from a planner to an implementer.

You can now also define handoffs directly in Agent Host-based harnesses to control how conversations transfer between agents. In the custom agent configuration file, specify a handoff question and the available choices for what happens next.

Selecting a handoff runs its follow-up prompt in the same chat. Enable the setting to try it. It is off by default.

```markdown
---
name: Planner
description: Write implementation plans without editing files.
---

Research the request and present an implementation plan. Do not edit files.

When the plan is complete, call the `request_agent_handoff` tool with the question
"The plan is ready. How do you want to continue?" and these choices:

- Label: Start Implementation. Agent: Implementer. Prompt: Implement the plan above and run the relevant tests. Model: <optional model ID or exact name available in this chat>.
- Label: Continue in Agent Mode. Agent: agent. Prompt: Implement the plan above.
```

Learn more about [handoffs in the custom agents](https://code.visualstudio.com/docs/agent-customization/custom-agents#_handoffs).

### Programmatic tool calling (Preview)

**Setting**: ``chat.copilot.programmaticToolCalling.enabled``

Instead of returning to the model after every tool call, Copilot can now write a short JavaScript program that it runs with the `run_program` tool to chain dependent calls, loop over items, and filter large outputs. Only the final result goes back to the model, which means fewer round trips and less noise in your context.

The program runs locally in a restricted environment, and every tool call it makes still follows your normal permissions, hooks, and sandbox settings. The setting is off by default and applies to new and resumed sessions.

Learn more in [Programmatic tool calling for GitHub Copilot](https://docs.github.com/copilot/concepts/prompting-and-context/programmatic-tool-calling).

## Chat

### Image generation in Copilot is generally available

**Settings**: ``chat.copilot.imageGeneration.model``, ``chat.copilot.imageGeneration.watermark``

When you need a mockup for a prototype or an illustration for a README, you don't have to switch to a separate tool and import the result. [Image generation](https://code.visualstudio.com/docs/chat/chat-overview#_generate-and-edit-images), introduced as a preview in [VS Code 1.144](https://code.visualstudio.com/updates/v1_144#_image-generation-in-copilot-preview), is now generally available. Describe the image you need in a [Copilot harness](https://code.visualstudio.com/docs/agents/run/agent-harnesses) session to get a file you can use in your project.

* **Generate**: The agent creates the image with GPT Image 2.5 Flare and previews it in the conversation, where you can save it or ask the agent to add it to your project.
* **Refine**: Ask for edits in the same conversation, or attach an existing image and describe the changes.
* **Label**: Turn on ``chat.copilot.imageGeneration.watermark`` to request a visible 'Made with AI' watermark on images you generate or edit.

<video src="images/1_144/image-gen.mp4" title="Video showing GPT Image 2.5 Flare generating an image of a cat sleeping in front of a laptop in a rainy cafe, and the image preview appearing in the chat in the Agents window." autoplay loop controls muted></video>

Image generation is available with Copilot Pro, Copilot Pro+, Copilot Business, and Copilot Enterprise. It's billed separately from your session's model and counts toward your AI credits. The default image model is GPT Image 2.5 Flare. To turn off image generation, set ``chat.copilot.imageGeneration.model`` to `off`.

Read the [GitHub announcement of image generation general availability](https://blog.github.com/changelog/2026-12-10-image-generation-in-copilot-ga/). For billing details and information about how organization and enterprise owners can manage access, see [image generation in GitHub Copilot](https://docs.github.com/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/image-generation).

## Editor experience

### Rust-based WebAssembly diff algorithm enabled by default

**Settings**: ``diffEditor.diffAlgorithm``, ``mergeEditor.diffAlgorithm``

The Rust-based WebAssembly diff algorithm (`@vscode/diff`), introduced in [VS Code 1.148](https://code.visualstudio.com/updates/v1_148#_rust-based-webassembly-diff-algorithm), is now the default diff algorithm across VS Code. It computes diffs faster and more reliably, which is especially noticeable on large files or when reviewing multiple heavily modified files in the multi-file diff editor.

### Insert content from the Markdown editor gutter

**Setting**: ``markdown.editor.insertActions.enabled``

You can now insert a table, a code block, or a Mermaid diagram without having to remember the Markdown syntax. In the [Markdown editor](https://code.visualstudio.com/docs/languages/markdown#_markdown-editor), place the cursor on a blank line in editing mode. Select **+** in the gutter or press ``Shortcut: markdown.editor.openInsertMenu`` to open the insert menu.

For example, select **Table** and use the grid to choose the number of rows and columns. Extensions can also add items under **Blocks**.

<video src="images/1_151/markdown-editor-insert-table.mp4" title="Video showing how to insert a table from the Markdown editor gutter and fill in the column headings." autoplay loop controls muted></video>

### Edit Mermaid flowcharts in the Markdown editor (Experimental)

**Setting**: ``markdown-mermaid.interactiveEditing.enabled``

You can now edit a Mermaid flowchart directly in the Markdown editor. Enable the setting and switch to editing mode. Double-click a node or an arrow to edit its label. Drag from a connection point on a node to another node to connect them, or drag to empty space to create a connected node.

The Markdown editor updates the Mermaid source as you edit the diagram.

<video src="images/1_151/mermaid-flowchart-editing.mp4" title="Video showing how to rename a flowchart node and drag from it to create a connected node in the Markdown editor." autoplay loop controls muted></video>

### Open links to the side or in a modal editor

**Setting**: ``workbench.editor.openLinksInModalOnMiddleClick``

In chat and the Markdown editor, you can now choose where to open a file link:

* **Click** to open the file in the current editor group.
* **Alt+click** (**Option+click** on macOS) to open the file to the side and keep the original chat or document visible.
* **Middle-click** to open the file in a modal editor when you enable ``workbench.editor.openLinksInModalOnMiddleClick``. Press ``Escape`` to return to your previous layout.

<video src="images/1_151/open-file-links.mp4" title="Video showing a regular click opening a file in the current editor group, Alt+click opening it to the side, and middle-click opening it in a modal editor over both chats." autoplay loop controls muted></video>

### Agent-assisted testing in the editor

Instead of copying output into chat, use **Add to Chat** in **Test Explorer**, **Test Results**, or **Failure Peek** to attach structured failures or run summaries, then ask the active agent to diagnose them.

Select **Fix Test Failure** to send a failure to the agent to investigate and fix it, then rerun the test.

With a matching testing extension, the agent can also run discovered tests and collect coverage using the `runTests` tool.

<video src="images/1_151/test-code-with-ai-demo-2026121001.mp4" title="Video showing test results passed from Test Explorer to an agent that adds tests and investigates a failure." controls muted></video>

For a complete walkthrough, see [testing existing code with an agent](https://code.visualstudio.com/docs/agents/guides/test-code-with-ai).

## Debugging

### JavaScript debugger

#### Support for in-browser remote debugging

Previously, attaching an external debugger to a browser required starting it with specific process arguments. Edge and Chrome recently added support for remote debugging at `edge://inspect` and `chrome://inspect`.

VS Code's debugger now supports this kind of debugging. Turn on **Allow remote debugging for this browser instance** on the respective page, and [attach the browser](https://code.visualstudio.com/docs/nodejs/browser-debugging#_attaching-to-browsers) as you would with a `.vscode/launch.json` file:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "msedge",
      "request": "attach",
      "name": "Attach to browser",
      "port": 9222
    }
  ]
}
```

#### Debugger performance improvements

The debugger starts with significantly less overhead in this release, especially in projects with many files and source maps. In VS Code, startup overhead is about **45% lower** than in the previous version.

## Deprecated features and settings

### New deprecations in this release

* VS Code desktop on **macOS Ventura** (version 13), **macOS Sonoma** (version 14), and **32-bit ARM Linux (armhf)** is no longer supported. VS Code `1.150` is the last release for these platforms. Refer to our FAQ on [old macOS versions](https://code.visualstudio.com/docs/supporting/faq#_can-i-run-vs-code-on-old-macos-versions) and [32-bit ARM Linux](https://code.visualstudio.com/docs/supporting/faq#_can-i-run-vs-code-on-32-bit-arm-linux) for additional information.

### Upcoming deprecations

* [The Local harness is deprecated](https://code.visualstudio.com/updates/v1_146#_copilot-harness-and-deprecation-of-the-local-harness) and will be removed in February 2027.

## Thank you

Contributions to `vscode`:

* [@SimonSiefke (Simon Siefke)](https://github.com/SimonSiefke)
  * perf: decode IPC message bodies only on the side that handles them [PR #351601](https://github.com/microsoft/vscode/pull/351601)
  * fix: memory leak in customizationsTelemetryService [PR #351604](https://github.com/microsoft/vscode/pull/351604)
  * fix: memory leak in chatSideChatService [PR #351605](https://github.com/microsoft/vscode/pull/351605)
  * fix: memory leak in decorationAddon._registeredMenuItems [PR #352274](https://github.com/microsoft/vscode/pull/352274)
  * fix: memory leak in chat input decorations [PR #351612](https://github.com/microsoft/vscode/pull/351612)
  * fix: memory leak in sessionsTelemetryContribution [PR #351608](https://github.com/microsoft/vscode/pull/351608)

### Issue tracking

Contributions to our issue tracking:

* [@gjsjohnmurray (John Murray)](https://github.com/gjsjohnmurray)
* [@RedCMD (RedCMD)](https://github.com/RedCMD)
* [@IllusionMH (Andrii Dieiev)](https://github.com/IllusionMH)
* [@albertosantini (Alberto Santini)](https://github.com/albertosantini)

---

We really appreciate people trying our new features as soon as they are ready, so check back here often and learn what's new.

>If you'd like to read release notes for previous VS Code versions, go to [Updates](https://code.visualstudio.com/updates) on [code.visualstudio.com](https://code.visualstudio.com).

<a id="scroll-to-top" role="button" title="Scroll to top" aria-label="scroll to top" href="#"><span class="icon"></span></a>
<link rel="stylesheet" type="text/css" href="css/inproduct_releasenotes.css"/>


---
# DOCUMENT_SOURCE: microsoft_vscode-docs::release-notes/v1_152.md
- **CANONICAL_URL**: https://code.visualstudio.com/updates/v1_152
- **RAW_SOURCE_URL**: https://raw.githubusercontent.com/microsoft/vscode-docs/main/release-notes/v1_152.md
- **SHA256_FINGERPRINT**: `61f00b21d66dc80b5d26831008c80a796ee2ce71b55d404c2c0995f3a6878f48`
- **LAST_VERIFIED_UTC**: 2026-12-17T17:47:35.802502+00:00
---

**MetaDescription**: Learn what's new in Visual Studio Code 1.152 (Insiders)

# Visual Studio Code 1.152

Follow us on [LinkedIn](https://www.linkedin.com/showcase/vs-code), [X](https://go.microsoft.com/fwlink/?LinkID=533687), [Bluesky](https://bsky.app/profile/vscode.dev), [Instagram](https://www.instagram.com/vscode)

---

_Last updated: December 17, 2026_

Welcome to the 1.152  release of Visual Studio Code.

Happy Coding!

---

## December 16, 2026

* Choose whether pages in the **Integrated Browser** follow your system or VS Code theme, or prefer light or dark mode. _[#353863: Integrated Browser should respect the VS Code color theme](https://github.com/microsoft/vscode/issues/353863)_
* View and respond to comment threads, including pull request reviews, directly in the Markdown editor. _[#353448: Markdown editor: show the comment threads of all comment controllers](https://github.com/microsoft/vscode/issues/353448)_
* Create a branch from the Agents window branch picker when starting a session with **Folder** isolation. _[#303634: Sessions: Want to be able to create new branch from branch picker](https://github.com/microsoft/vscode/issues/303634)_
* Save named **Debug Console** filter presets in your settings and apply them from the filter menu. _[#202340: Feature: Debug console filters in settings.json](https://github.com/microsoft/vscode/issues/202340)_
* See how many lines match an active **Debug Console** filter and press Escape in the filter box to clear it. _[#142922: Debug Console Filter is a bit confusing](https://github.com/microsoft/vscode/issues/142922)_
* Use **Disconnect Single Session** to detach from one debug session without stopping the others in the compound. _[#158575: Add "Disconnect single session" command](https://github.com/microsoft/vscode/issues/158575)_
* Show hexadecimal values from the **Variables** view header menu when your debugger supports value formatting. _[#148125: Support DAP's ValueFormat for formatting values in variables list](https://github.com/microsoft/vscode/issues/148125)_
* Jump directly to an instruction address with **Go to Address** in the **Disassembly** editor. _[#129538: Disassembly view: support keyboard navigation](https://github.com/microsoft/vscode/issues/129538)_

## December 15, 2026

* Extend the default Dev Container idle timeout to 15 minutes, show idle-stopped containers as stopped, and restart them when you interact with them. _[#353277: Dev Container idle timeout feels aggressive and the disconnected UX looks like a failure](https://github.com/microsoft/vscode/issues/353277)_
* Show as many actions as fit in the editor title toolbar instead of limiting it to nine. _[#226423: Allow more than 9 items in the title bar](https://github.com/microsoft/vscode/issues/226423)_
* Add an option to keep minimized editor groups from expanding when you activate them. _[#338183: Disable automatic expansion of editor group on click](https://github.com/microsoft/vscode/issues/338183)_
* Add an option to maximize editor windows opened with commands such as **Move Editor into New Window**. _[#340504: When using "Move into New Window", there should be an option for the new window to be maximized automatically.](https://github.com/microsoft/vscode/issues/340504)_
* Double-click empty space in the Agents window chat tab bar to add a chat to the current session. _[#322347: Feature Request: double clicking on chat bar should create a new chat](https://github.com/microsoft/vscode/issues/322347)_
* Choose a maximum width for messages and the input box or use all available width in **Chat** and the Agents window. _[#340650: Request: Width setting for VS Code workbench (eg. for GitHub Copilot Chat)](https://github.com/microsoft/vscode/issues/340650)_
* Hold Alt (Option on macOS) on the **Start Debugging** button in **Run and Debug** to select **Run Without Debugging**. _[#243751: Add `Run Without Debug` button in `Run and Debug` Activity Bar](https://github.com/microsoft/vscode/issues/243751)_
* Show a notification if `serverReadyAction` fails to start browser debugging. _[#71177: No clue that server ready action is running](https://github.com/microsoft/vscode/issues/71177)_
* Select and remove multiple breakpoints at once in the **Breakpoints** view. _[#282251: Allow Ctrl and Shift select functions when deleting breakpoints](https://github.com/microsoft/vscode/issues/282251)_
* Show a source's origin on hover in **Loaded Scripts** and dim scripts the debugger marks as less relevant. _[#62277: Surface the 'origin and 'presentationHint' attributes of a Source in the Loaded Scripts Explorer](https://github.com/microsoft/vscode/issues/62277)_
* Automatically expand the first three scopes in the **Variables** view, skipping scopes the debugger marks as expensive. _[#205821: Option to auto-expand groups in variables panel while debugging](https://github.com/microsoft/vscode/issues/205821)_
* Close the **Disassembly** editor by default when its debug session ends, but keep it open on restart. _[#138237: Disassembly editor is not getting closed automatically after debug session ended](https://github.com/microsoft/vscode/issues/138237)_

## December 14, 2026

* Add support for tinting monochrome SVG extension icons with the current theme's icon foreground color through the opt-in `icon.tint` contribution property. _[#111985: SVG icons look different than codicons](https://github.com/microsoft/vscode/issues/111985)_
* Add the `panel.foreground` theme color to customize panel text independently from sidebar text. _[#350460: New Color Customization Option panel.foreground](https://github.com/microsoft/vscode/issues/350460)_

## December 11, 2026

* Add a **Clear Condition** action for source breakpoints to clear condition and hit-count expressions without removing log messages. _[#111670: Consider adding a clear condition option](https://github.com/microsoft/vscode/issues/111670)_
* Report invalid `serverReadyAction.pattern` regular expressions in `launch.json` and prevent the launch from continuing. _[#71145: Debug: Server ready action pattern should have validation](https://github.com/microsoft/vscode/issues/71145)_

---

We really appreciate people trying our new features as soon as they are ready, so check back here often and learn what's new.

<a id="scroll-to-top" role="button" title="Scroll to top" aria-label="scroll to top" href="#"><span class="icon"></span></a>
<link rel="stylesheet" type="text/css" href="css/inproduct_releasenotes.css"/>


---
# DOCUMENT_SOURCE: vscode_insiders::endgame-plan_340685
- **CANONICAL_URL**: https://github.com/microsoft/vscode/issues/340685
- **RAW_SOURCE_URL**: https://github.com/microsoft/vscode/issues/340685
- **SHA256_FINGERPRINT**: `438282fc27afeb01c2d44ec01629bb43339cc5959e6595f8c153584d05c387e8`
- **LAST_VERIFIED_UTC**: 2026-10-21T19:55:00.169852+00:00
---

# VS Code Insiders Roadmap: 1.142.0 Endgame
- **Issue Number**: #340685
- **Category**: `endgame-plan`
- **State**: closed
- **Source Issue**: https://github.com/microsoft/vscode/issues/340685

[Endgame guide](https://github.com/microsoft/vscode-internalbacklog/blob/main/guidelines/endgame-guide.md)

# Before Monday 6AM Zurich time

`@team`:
- Update endgame availability
- Test plan items created
- Milestone only has TPIs. All other issues need to be closed
- All closed issues in milestone labeled `on-testplan`, `bug`, or `verification-needed`
- Verification steps added to `bug` and `verification-needed` issues

# Monday morning  (Zurich)

`@endgame-champ`:
- [x] Unpin the previous endgame plan from the [VS Code issue tracker](https://github.com/microsoft/vscode/issues)
- [x] Pin this endgame plan in the [VS Code issue tracker](https://github.com/microsoft/vscode/issues)
- [x] Assign TPIs
  - [x] Create TPI's for all verification needed bugs. Visit `Testing and Verification` on tools site, and generate groupings, then create TPIs. The TPI section below  will update with all of the generated items.
- [x] Pause automatic releases (this also ensures chat-pre-release isn't released) after 10am. ([Pipeline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=383))
- [x] Run the [Start Endgame](https://github.com/microsoft/vscode-engineering/actions/workflows/start-endgame.yml) workflow

  - PRs opened with auto-merge enabled — ensure they get reviewed and merged Monday morning so Insiders picks up the next milestone version:
    - [x] Version bump (`microsoft/vscode`): https://github.com/microsoft/vscode/pull/340991
    - [x] Endgame notebook milestone bump (`microsoft/vscode`): https://github.com/microsoft/vscode/pull/340990

  - If you need to run these steps manually, see the [Branching guide](https://github.com/microsoft/vscode-internalbacklog/blob/main/guidelines/endgame-guide.md#branching).
- [ ] In absence of the tech writer, follow the steps in the [website endgame issue](https://github.com/microsoft/vscode-website/wiki#performing-a-weekly-release)

# Monday morning (Redmond and Zurich)

`@team`:
- [Test plan items](https://github.com/issues?q=org%3Amicrosoft%20milestone%3A%221.142.0%22%20is%3Aissue%20is%3Aopen%20label%3Atestplan-item). All TPIs must be finished by noon. This includes verification TPIs.
- Make sure your TPIs are being tested and ping folks if to confirm they will finish by noon.

# Monday afternoon (Redmond and Zurich)

`@team`:
- Fix essential issues. Default to pushing to next iteration
- Release notes

# Monday EOD Redmond time

`@team`:
- All issues including late fixes, are verified ([query](https://github.com/issues?q=org%3Amicrosoft+milestone%3A%221.142.0%22+is%3Aissue+is%3Aclosed+reason%3Acompleted++label%3Abug+-label%3Averified+-label%3Aon-testplan+-label%3A*duplicate+-label%3Aduplicate+-label%3Ainvalid+-label%3A*as-designed+-label%3Aerror-telemetry+-label%3Averification-steps-needed+-label%3Az-author-verified+-label%3Aunreleased+-label%3A*not-reproducible+-label%3A*out-of-scope+sort%3Aupdated-asc))
- Release notes written

`@endgame-champ`:
- [x] Build and release Insiders from `release/<x.y>` branch so we can finish verification. ([Pipeline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=111))
- [ ] Build stable from `release/<x.y>` branch (do not release) so that the Zurich team would have a build to release given no candidates. ([Pipline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=111))

# Tuesday by noon CET

`@team`:
- Fix essential issues. Default to pushing to next iteration
- Release notes

`@endgame-champ`:
- [x] Generate "Thank you" section of the release notes in the `vnext` branch of the `vscode-docs` repo.
    - [x] [Acknowledge third-party pull requests](https://tools.code.visualstudio.com/acknowledgement) in release notes.
    - [x] Acknowledge [issue trackers](https://github.com/microsoft/vscode-internalbacklog/wiki/Community-Triage---Credits#community-triage---role-based) from the community (do the copy-paste variant) -
- [ ] If this is not Patch Tuesday only:
  - [x] Build and release insiders from release/<x.y> (if there have been newer changes since last release)
  - [x] Build stable from release/<x.y> and release to MSFT folks
  - [x] Reenable automatic releases
    - A build is scheduled for 7:00 PM Zurich time (`19:00 GMT+2`); make sure automatic releases are reenabled before then so we get an Insiders build from `main` on Tuesday evening.

# Tuesday afternoon/Wednesday morning

- In extreme cases, accept candidate changes
    - [x] Build stable from `release/<x.y>`. Do *not* bump the VS Code version.
    - [x] Release stable to MSFT folks

# Wednesday
`@endgame-champ`:
- [x] Publish website so that in-product release notes are ready
- [x] Start Stable rollout to everyone (start percentage: `20%`, end time UTC: `6AM next Wednesday`)
- [x] Deploy vscode.dev
  - [x] Verify the [release candidate](https://dev.azure.com/monacotools/Monaco/_build?definitionId=276) `release/x.y` passed the sanity tests in the last step
  - [x] [Kick off deploy](https://dev.azure.com/monacotools/Monaco/_build?definitionId=276) (Branch `release/x.y`, Deployment Target `prod`, needs peer approval)
- [x] [Publish @vscode/chat-lib](https://dev.azure.com/monacotools/Monaco/_build?definitionId=683) (Branch `release/x.y`, Release Version `auto`; the release pipeline job requires two approvals)
- [x] Publish socials (ping Cynthia)
- [x] [Publish @types/vscode](https://github.com/microsoft/vscode/wiki/Publish-vscode-types) if you find type diffs after running the steps
- [x] Create an official release
  - [x] Create a tag (make sure you pull the release branch first): `git tag <x.y.z>`
  - [x] Push the tag: `git push origin <x.y.z>`
  - [x] Create a GitHub release: [Open the GitHub tags](https://github.com/microsoft/vscode/tags), and click far right ... > Create Release. Use the version as title <x.y.z> and use the release link `https://code.visualstudio.com/updates/v<x_y>` for the description
- [x] Close milestone (**do not** delete it): https://github.com/microsoft/vscode/milestones
- [x] Move all remaining issues to "On Deck"
- [x] Ensure that the latest Insiders release from main has succeeded


---
# DOCUMENT_SOURCE: vscode_insiders::endgame-plan_341510
- **CANONICAL_URL**: https://github.com/microsoft/vscode/issues/341510
- **RAW_SOURCE_URL**: https://github.com/microsoft/vscode/issues/341510
- **SHA256_FINGERPRINT**: `91a5fdaa0a2097e17e5773dcfa339cef278e82b284fdbe6a8ed7d46754263b69`
- **LAST_VERIFIED_UTC**: 2026-10-21T19:55:00.168782+00:00
---

# VS Code Insiders Roadmap: 1.141.2 Endgame
- **Issue Number**: #341510
- **Category**: `endgame-plan`
- **State**: closed
- **Source Issue**: https://github.com/microsoft/vscode/issues/341510

- [x] Create a milestone `1.141.2` **@alexr00**
- [x] Bump the version number & run `npm i` to bump `package-lock.json` as well. Ensure there are no other `package-lock.json` changes. **@alexr00**
- [x] [🔖candidate issues](https://github.com/issues?q=org%3Amicrosoft%20is%3Aissue%20milestone%3A%221.141.2%22%20label%3Acandidate)
- [x] Assign candidate issues to the recovery milestone **team**
- [x] Review the `candidate` issues, and if they pass the review assign them to the recovery milestone **team**
- [x] All `candidate` fixes are peer reviewed and pushed to `main` and then cherry-picked into the release branch **team**
- [x] Initiate `insiders` build from `main`
- [x] Issues are tested in the `insiders` **team**
- [ ] Build and manually release Insider from main branch for vscode.dev (if there were vscode.dev candidates)
  - [ ] Issues are tested in the `insiders` **team**
- [x] Build `stable` for all platforms from release branch **@alexr00**
- [x] Issues are verified on `stable` build and the `verified` label is added **@alexr00**
- [x] Check `https://github.com/Microsoft/vscode/compare/release/<x.y>` to ensure no other commits have been made in the release branch **@alexr00**
- [x] The `insiders` build with all candidate fixes needs to be in the wild for 24 hours before recovery release, unless explicitly approved by @kieferrm
- [x] Update the release notes and include a link to a query for the fixed issues @ntrogh
- [x] Publish website @ntrogh
- [x] Publish stable build **@alexr00**
- [ ] (if there were vscode.dev candidates) Trigger the [vscode.dev Deploy pipeline](https://dev.azure.com/monacotools/Monaco/_build?definitionId=276) for `release/x.y` for the `prod` deployment target. **@alexr00**
  - [ ] Request approval from another team member at the necessary step to deploy the vscode.dev build. **@alexr00**
- [ ] [Publish @vscode/chat-lib](https://dev.azure.com/monacotools/Monaco/_build?definitionId=683) (Branch `release/x.y`, Release Version `auto`; the release pipeline job requires two approvals) **@alexr00**
- [x] Create an official release **@alexr00**
  - [x] Create a tag (make sure you pull the release branch first): `git tag <x.y.z> release/<x.y>`
  - [x] Push the tag: `git push origin <x.y.z>`
  - [x] Create a GitHub release: [Open the GitHub tags](https://github.com/microsoft/vscode/tags), and click far right `... > Create Release`. Use the correct title and description from our release notes. [Example](https://github.com/microsoft/vscode/releases/tag/1.81.1)
- [x] Close the milestone on [GitHub](https://github.com/microsoft/vscode/milestones) **@alexr00**


---
# DOCUMENT_SOURCE: vscode_insiders::endgame-plan_342482
- **CANONICAL_URL**: https://github.com/microsoft/vscode/issues/342482
- **RAW_SOURCE_URL**: https://github.com/microsoft/vscode/issues/342482
- **SHA256_FINGERPRINT**: `2a890fa1bfd88d4f3d5a78550370cb3eac60947d8af3c060aa0b0f156dd1e49d`
- **LAST_VERIFIED_UTC**: 2026-10-22T16:53:38.324435+00:00
---

# VS Code Insiders Roadmap: 1.143.0 Endgame
- **Issue Number**: #342482
- **Category**: `endgame-plan`
- **State**: closed
- **Source Issue**: https://github.com/microsoft/vscode/issues/342482

[Endgame guide](https://github.com/microsoft/vscode-internalbacklog/blob/main/guidelines/endgame-guide.md)

# Before Monday 6AM Zurich time

`@team`:
- Update endgame availability
- Test plan items created
- Milestone only has TPIs. All other issues need to be closed
- All closed issues in milestone labeled `on-testplan`, `bug`, or `verification-needed`
- Verification steps added to `bug` and `verification-needed` issues

# Monday morning  (Zurich)

`@endgame-champ`:
- [x] Unpin the previous endgame plan from the [VS Code issue tracker](https://github.com/microsoft/vscode/issues)
- [x] Pin this endgame plan in the [VS Code issue tracker](https://github.com/microsoft/vscode/issues)
- [x] Assign TPIs
  - [x] Create TPI's for all verification needed bugs. Visit `Testing and Verification` on tools site, and generate groupings, then create TPIs. The TPI section below  will update with all of the generated items.
- [x] Pause automatic releases (this also ensures chat-pre-release isn't released) after 10am. ([Pipeline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=383))
  - [486055](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=486055&view=results) succeeded.
- [x] Run the [Start Endgame](https://github.com/microsoft/vscode-engineering/actions/workflows/start-endgame.yml) workflow
  - [Start Endgame run](https://github.com/microsoft/vscode-engineering/actions/runs/39207024336) succeeded.

  - PRs opened with auto-merge enabled — ensure they get reviewed and merged Monday morning so Insiders picks up the next milestone version:
    - [x] Version bump (`microsoft/vscode`): https://github.com/microsoft/vscode/pull/342485
    - [x] Endgame notebook milestone bump (`microsoft/vscode`): https://github.com/microsoft/vscode/pull/342484

  - If you need to run these steps manually, see the [Branching guide](https://github.com/microsoft/vscode-internalbacklog/blob/main/guidelines/endgame-guide.md#branching).
- [ ] In absence of the tech writer, follow the steps in the [website endgame issue](https://github.com/microsoft/vscode-website/wiki#performing-a-weekly-release)

# Monday morning (Redmond and Zurich)

`@team`:
- [Test plan items](https://github.com/issues?q=org%3Amicrosoft%20milestone%3A%221.143.0%22%20is%3Aissue%20is%3Aopen%20label%3Atestplan-item). All TPIs must be finished by noon. This includes verification TPIs.
- Make sure your TPIs are being tested and ping folks if to confirm they will finish by noon.

# Monday afternoon (Redmond and Zurich)

`@team`:
- Fix essential issues. Default to pushing to next iteration
- Release notes

# Monday EOD Redmond time

`@team`:
- All issues including late fixes, are verified ([query](https://github.com/issues?q=org%3Amicrosoft+milestone%3A%221.143.0%22+is%3Aissue+is%3Aclosed+reason%3Acompleted++label%3Abug+-label%3Averified+-label%3Aon-testplan+-label%3A*duplicate+-label%3Aduplicate+-label%3Ainvalid+-label%3A*as-designed+-label%3Aerror-telemetry+-label%3Averification-steps-needed+-label%3Az-author-verified+-label%3Aunreleased+-label%3A*not-reproducible+-label%3A*out-of-scope+sort%3Aupdated-asc))
- Release notes written

`@endgame-champ`:
- [x] Build and release Insiders from `release/<x.y>` branch so we can finish verification. ([Pipeline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=111))
- [ ] Build stable from `release/<x.y>` branch (do not release) so that the Zurich team would have a build to release given no candidates. ([Pipline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=111))

# Tuesday by noon CET

`@team`:
- Fix essential issues. Default to pushing to next iteration
- Release notes

`@endgame-champ`:
- [x] Generate "Thank you" section of the release notes in the `vnext` branch of the `vscode-docs` repo.
    - [x] [Acknowledge third-party pull requests](https://tools.code.visualstudio.com/acknowledgement) in release notes.
      - [Acknowledgements commit](https://github.com/microsoft/vscode-docs/commit/7a1efd2c6c2c4dbc283759f337c5d52669ff07c3).
    - [ ] Acknowledge [issue trackers](https://github.com/microsoft/vscode-internalbacklog/wiki/Community-Triage---Credits#community-triage---role-based) from the community (do the copy-paste variant) -
- [ ] If this is not Patch Tuesday only:
  - [x] Build and release insiders from release/<x.y> (if there have been newer changes since last release)
    - [Build 486707](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=486707&view=results) published (sanity failures); [release 486751](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=486751&view=results) succeeded.
  - [x] Build stable from release/<x.y> and release to MSFT folks
    - [Build 486708](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=486708&view=results) published (sanity failures); [internal release 486750](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=486750&view=results) succeeded.
  - [x] Reenable automatic releases
    - [486752](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=486752&view=results) succeeded.
    - A build is scheduled for 7:00 PM Zurich time (`19:00 GMT+2`); make sure automatic releases are reenabled before then so we get an Insiders build from `main` on Tuesday evening.

# Tuesday afternoon/Wednesday morning

- In extreme cases, accept candidate changes
    - [x] Build stable from `release/<x.y>`. Do *not* bump the VS Code version.
      - [487217](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=487217&view=results) published `2d0b7506` with warnings.
    - [x] Release stable to MSFT folks
      - [487314](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=487314&view=results) succeeded, target `2d0b7506`.

# Wednesday
`@endgame-champ`:
- [x] Publish website so that in-product release notes are ready
  - [Production 487477](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=487477&view=results) succeeded; [release notes live](https://code.visualstudio.com/updates/v1_143).
- [x] Start Stable rollout to everyone (start percentage: `20%`, end time UTC: `6AM next Wednesday`)
  - [487478](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=487478&view=results) started at 20%, target `2d0b7506`. Configured end: Oct 28, 06:13 UTC.
- [x] Deploy vscode.dev
  - [x] Verify the [release candidate](https://dev.azure.com/monacotools/Monaco/_build?definitionId=276) `release/x.y` passed the sanity tests in the last step
    - [Candidate 485945](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=485945&view=results) / [sanity log](https://dev.azure.com/monacotools/Monaco/_apis/build/builds/485945/logs/178): **12 passing**, on Insiders; host commit `f82b72f8`.
  - [x] [Kick off deploy](https://dev.azure.com/monacotools/Monaco/_build?definitionId=276) (Branch `release/x.y`, Deployment Target `prod`, needs peer approval)
    - [488021](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=488021&view=results): production deployment succeeded in all three regions.
- [ ] [Publish @vscode/chat-lib](https://dev.azure.com/monacotools/Monaco/_build?definitionId=683) (Branch `release/x.y`, Release Version `auto`; the release pipeline job requires two approvals)
  - [488023](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=488023&view=results): publish pipeline succeeded for `0.71.0`; [public npm](https://registry.npmjs.org/@vscode%2fchat-lib/0.71.0) still returns 404 (16:35 Zurich).
- [x] Publish socials (ping Cynthia)
  - [Cynthia: published social posts](https://vscodeteam.slack.com/archives/CG14A4G3Z/p1792615182045779).
- [x] [Publish @types/vscode](https://github.com/microsoft/vscode/wiki/Publish-vscode-types) if you find type diffs after running the steps
  - N/A: documentation-only diff; no API signature changes. Publication skipped per endgame champ.
- [x] Create an official release
  - [x] Create a tag (make sure you pull the release branch first): `git tag <x.y.z>`
    - [Tag 1.143.0](https://github.com/microsoft/vscode/tree/1.143.0) → `2d0b7506`, matching [shipped Stable](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=487478&view=results).
  - [x] Push the tag: `git push origin <x.y.z>`
    - [Remote tag ref](https://api.github.com/repos/microsoft/vscode/git/ref/tags/1.143.0) verified.
  - [x] Create a GitHub release: [Open the GitHub tags](https://github.com/microsoft/vscode/tags), and click far right ... > Create Release. Use the version as title <x.y.z> and use the release link `https://code.visualstudio.com/updates/v<x_y>` for the description
    - [GitHub release 1.143.0](https://github.com/microsoft/vscode/releases/tag/1.143.0) published.
- [x] Close milestone (**do not** delete it): https://github.com/microsoft/vscode/milestones
- [x] Move all remaining issues to "On Deck"
- [x] Ensure that the latest Insiders release from main has succeeded
  - [487914](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=487914&view=results) passed build/sanity; [public update API](https://update.code.visualstudio.com/api/update/win32-x64-user/insider/087f03b7b82a0c89753986603421c3d24a24cd41) served `c8f3fd17` (Oct 22).


---
# DOCUMENT_SOURCE: vscode_insiders::endgame-plan_343623
- **CANONICAL_URL**: https://github.com/microsoft/vscode/issues/343623
- **RAW_SOURCE_URL**: https://github.com/microsoft/vscode/issues/343623
- **SHA256_FINGERPRINT**: `18426cbb8b6205a79d6152b929b14ae7359f837df212c27a17d405b8c5051841`
- **LAST_VERIFIED_UTC**: 2026-10-30T05:00:19.910662+00:00
---

# VS Code Insiders Roadmap: 1.143.1 Endgame
- **Issue Number**: #343623
- **Category**: `endgame-plan`
- **State**: closed
- **Source Issue**: https://github.com/microsoft/vscode/issues/343623

- [x] Create a milestone `1.143.1` **@hediet**
- [x] Bump the version number & run `npm i` to bump `package-lock.json` as well. Ensure there are no other `package-lock.json` changes. **@hediet**
- [x] [🔖candidate issues](https://github.com/issues?q=org%3Amicrosoft%20is%3Aissue%20milestone%3A%221.143.1%22%20label%3Acandidate)
- [x] Assign candidate issues to the recovery milestone **team**
- [x] Review the `candidate` issues, and if they pass the review assign them to the recovery milestone **team**
- [x] All `candidate` fixes are peer reviewed and pushed to `main` and then cherry-picked into the release branch **team**
- [ ] Initiate `insiders` build from `main`
- [ ] Issues are tested in the `insiders` **team**
- [ ] Build and manually release Insider from main branch for vscode.dev (if there were vscode.dev candidates)
  - [ ] Issues are tested in the `insiders` **team**
- [x] Build `stable` for all platforms from release branch **@hediet**
- [x] Issues are verified on `stable` build and the `verified` label is added **@hediet**
- [x] Check `https://github.com/Microsoft/vscode/compare/release/<x.y>` to ensure no other commits have been made in the release branch **@hediet**
- [x] The `insiders` build with all candidate fixes needs to be in the wild for 24 hours before recovery release, unless explicitly approved by @kieferrm
- [x] Update the release notes and include a link to a query for the fixed issues @ntrogh
- [x] Publish website @ntrogh
- [x] Publish stable build **@hediet**
- [ ] (if there were vscode.dev candidates) Trigger the [vscode.dev Deploy pipeline](https://dev.azure.com/monacotools/Monaco/_build?definitionId=276) for `release/x.y` for the `prod` deployment target. **@hediet**
  - [ ] Request approval from another team member at the necessary step to deploy the vscode.dev build. **@hediet**
- [x] [Publish @vscode/chat-lib](https://dev.azure.com/monacotools/Monaco/_build?definitionId=683) (Branch `release/x.y`, Release Version `auto`; the release pipeline job requires two approvals) **@hediet**
- [x] Create an official release **@hediet**
  - [x] Create a tag (make sure you pull the release branch first): `git tag <x.y.z> release/<x.y>`
  - [x] Push the tag: `git push origin <x.y.z>`
  - [x] Create a GitHub release: [Open the GitHub tags](https://github.com/microsoft/vscode/tags), and click far right `... > Create Release`. Use the correct title and description from our release notes. [Example](https://github.com/microsoft/vscode/releases/tag/1.81.1)
- [x] Close the milestone on [GitHub](https://github.com/microsoft/vscode/milestones) **@hediet**


---
# DOCUMENT_SOURCE: vscode_insiders::endgame-plan_344219
- **CANONICAL_URL**: https://github.com/microsoft/vscode/issues/344219
- **RAW_SOURCE_URL**: https://github.com/microsoft/vscode/issues/344219
- **SHA256_FINGERPRINT**: `ccdcd5790e5f58965f428005589e78773fe2fdd5f9c5ca68e61d139fab2d7a17`
- **LAST_VERIFIED_UTC**: 2026-10-29T18:15:13.508000+00:00
---

# VS Code Insiders Roadmap: 1.144.0 Endgame
- **Issue Number**: #344219
- **Category**: `endgame-plan`
- **State**: open
- **Source Issue**: https://github.com/microsoft/vscode/issues/344219

[Endgame guide](https://github.com/microsoft/vscode-internalbacklog/blob/main/guidelines/endgame-guide.md)

# Before Monday 6AM Zurich time

`@team`:
- Update endgame availability
- Test plan items created
- Milestone only has TPIs. All other issues need to be closed
- All closed issues in milestone labeled `on-testplan`, `bug`, or `verification-needed`
- Verification steps added to `bug` and `verification-needed` issues

# Monday morning  (Zurich)

`@endgame-champ`:
- [x] Unpin the previous endgame plan from the [VS Code issue tracker](https://github.com/microsoft/vscode/issues) — [#342482](https://github.com/microsoft/vscode/issues/342482) unpinned.
- [x] Pin this endgame plan in the [VS Code issue tracker](https://github.com/microsoft/vscode/issues) — [#344219](https://github.com/microsoft/vscode/issues/344219) pinned.
- [x] Assign TPIs
  - Former assignment gaps [microsoft/vscode-internalbacklog#10404](https://github.com/microsoft/vscode-internalbacklog/issues/10404) and [microsoft/vscode-internalbacklog#10382](https://github.com/microsoft/vscode-internalbacklog/issues/10382) are now closed.
  - [x] Create TPI's for all verification needed bugs. Visit `Testing and Verification` on tools site, and generate groupings, then create TPIs. The TPI section below  will update with all of the generated items.
    - [37 verification TPIs](https://github.com/microsoft/vscode-internalbacklog/issues?q=is%3Aissue%20milestone%3A1.144.0%20%22Verification%20TPI%3A%22%20in%3Atitle) created and assigned.
- [x] Pause automatic releases (this also ensures chat-pre-release isn't released) after 10am. ([Pipeline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=383))
  - [489137](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=489137): Disable continuous release succeeded.
- [x] Run the [Start Endgame](https://github.com/microsoft/vscode-engineering/actions/workflows/start-endgame.yml) workflow

  - PRs opened with auto-merge enabled — ensure they get reviewed and merged Monday morning so Insiders picks up the next milestone version:
    - [x] Version bump (`microsoft/vscode`): [#344221](https://github.com/microsoft/vscode/pull/344221) merged.
    - [x] Endgame notebook milestone bump (`microsoft/vscode`): [#344220](https://github.com/microsoft/vscode/pull/344220) merged.

  - [Run 40289809619](https://github.com/microsoft/vscode-engineering/actions/runs/40289809619) succeeded; three release branches created.
  - If you need to run these steps manually, see the [Branching guide](https://github.com/microsoft/vscode-internalbacklog/blob/main/guidelines/endgame-guide.md#branching).
- [x] Monday-morning addition: build Stable from `release/1.144`, validate it, and release internally to Microsoft.
  - [x] Queue the Stable Product build (publish artifacts; do not release publicly).
    - [489126](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=489126): Stable build and Publish succeeded at `ff05b50`.
  - [x] Verify Stable build and sanity results.
    - [489126](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=489126&view=logs): Sanity Tests stage and all 46 Run Sanity tasks succeeded.
  - [x] Release the validated Stable build internally to Microsoft.
    - [489193](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=489193): internal Stable release succeeded at `ff05b50`.
- [ ] In absence of the tech writer, follow the steps in the [website endgame issue](https://github.com/microsoft/vscode-website/wiki#performing-a-weekly-release)

# Monday morning (Redmond and Zurich)

`@team`:
- [Test plan items](https://github.com/issues?q=org%3Amicrosoft%20milestone%3A%221.144.0%22%20is%3Aissue%20is%3Aopen%20label%3Atestplan-item). All TPIs must be finished by noon. This includes verification TPIs.
- Make sure your TPIs are being tested and ping folks if to confirm they will finish by noon.

# Monday afternoon (Redmond and Zurich)

`@team`:
- Fix essential issues. Default to pushing to next iteration
- Release notes

# Monday EOD Redmond time

`@team`:
- All issues including late fixes, are verified ([query](https://github.com/issues?q=org%3Amicrosoft+milestone%3A%221.144.0%22+is%3Aissue+is%3Aclosed+reason%3Acompleted++label%3Abug+-label%3Averified+-label%3Aon-testplan+-label%3A*duplicate+-label%3Aduplicate+-label%3Ainvalid+-label%3A*as-designed+-label%3Aerror-telemetry+-label%3Averification-steps-needed+-label%3Az-author-verified+-label%3Aunreleased+-label%3A*not-reproducible+-label%3A*out-of-scope+sort%3Aupdated-asc))
- Release notes written

`@endgame-champ`:
- [x] Build and release Insiders from `release/<x.y>` branch so we can finish verification. ([Pipeline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=111))
  - [489425](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=489425): Insiders release succeeded at `9559530`.
- [x] Build stable from `release/<x.y>` branch (do not release) so that the Zurich team would have a build to release given no candidates. ([Pipline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=111))
  - [489330](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=489330): Stable build succeeded at `9559530`; [489428](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=489428) subsequently released it internally.

# Tuesday by noon CET

`@team`:
- Fix essential issues. Default to pushing to next iteration
- Release notes

`@endgame-champ`:
- [x] Generate "Thank you" section of the release notes in the `vnext` branch of the private `vscode-docs-pr` repo.
    - [01f066493](https://github.com/microsoft/vscode-docs-pr/commit/01f0664939c85ba3c954e46cbaa7c3ace04b4c77): 4 issue-tracking credits, 10 contributors, 11 PRs.
    - [x] [Acknowledge third-party pull requests](https://tools.code.visualstudio.com/acknowledgement) in release notes.
    - [x] Acknowledge [issue trackers](https://github.com/microsoft/vscode-internalbacklog/wiki/Community-Triage---Credits#community-triage---role-based) from the community (do the copy-paste variant) -
- [ ] If this is not Patch Tuesday only:
  - [x] Build and release insiders from release/<x.y> (if there have been newer changes since last release)
  - [x] Build stable from release/<x.y> and release to MSFT folks
  - [ ] Reenable automatic releases
    - A build is scheduled for 7:00 PM Zurich time (`19:00 GMT+2`); make sure automatic releases are reenabled before then so we get an Insiders build from `main` on Tuesday evening.

# Tuesday afternoon/Wednesday morning

- In extreme cases, accept candidate changes
    - [ ] Build stable from `release/<x.y>`. Do *not* bump the VS Code version.
    - [ ] Release stable to MSFT folks

# Wednesday
`@endgame-champ`:
- [x] Publish website so that in-product release notes are ready
- [x] Start Stable rollout to everyone (start percentage: `20%`, end time UTC: `6AM next Wednesday`)
- [x] Deploy vscode.dev
  - [x] Verify the [release candidate](https://dev.azure.com/monacotools/Monaco/_build?definitionId=276) `release/x.y` passed the sanity tests in the last step
  - [x] [Kick off deploy](https://dev.azure.com/monacotools/Monaco/_build?definitionId=276) (Branch `release/x.y`, Deployment Target `prod`, needs peer approval)
- [x] [Publish @vscode/chat-lib](https://dev.azure.com/monacotools/Monaco/_build?definitionId=683) (Branch `release/x.y`, Release Version `auto`; the release pipeline job requires two approvals)
    - https://dev.azure.com/monacotools/Monaco/_build/results?buildId=490463&view=results
- [x] Publish socials (ping Cynthia)
- [x] [Publish @types/vscode](https://github.com/microsoft/vscode/wiki/Publish-vscode-types) if you find type diffs after running the steps
- [x] Create an official release
  - [x] Create a tag (make sure you pull the release branch first): `git tag <x.y.z>`
  - [x] Push the tag: `git push origin <x.y.z>`
  - [x] Create a GitHub release: [Open the GitHub tags](https://github.com/microsoft/vscode/tags), and click far right ... > Create Release. Use the version as title <x.y.z> and use the release link `https://code.visualstudio.com/updates/v<x_y>` for the description
- [x] Close milestone (**do not** delete it): https://github.com/microsoft/vscode/milestones
- [x] Move all remaining issues to "On Deck"
- [x] Ensure that the latest Insiders release from main has succeeded


---
# DOCUMENT_SOURCE: vscode_insiders::endgame-plan_345227
- **CANONICAL_URL**: https://github.com/microsoft/vscode/issues/345227
- **RAW_SOURCE_URL**: https://github.com/microsoft/vscode/issues/345227
- **SHA256_FINGERPRINT**: `1be6bfb630e2e87994241b2ed6133c4b6c6eab5649fed6a8c61205cbcfdb4647`
- **LAST_VERIFIED_UTC**: 2026-11-04T19:33:34.300959+00:00
---

# VS Code Insiders Roadmap: 1.145.0 Endgame
- **Issue Number**: #345227
- **Category**: `endgame-plan`
- **State**: closed
- **Source Issue**: https://github.com/microsoft/vscode/issues/345227

[Endgame guide](https://github.com/microsoft/vscode-internalbacklog/blob/main/guidelines/endgame-guide.md)

# Before Monday 6AM Zurich time

`@team`:
- Update endgame availability
- Test plan items created
- Milestone only has TPIs. All other issues need to be closed
- All closed issues in milestone labeled `on-testplan`, `bug`, or `verification-needed`
- Verification steps added to `bug` and `verification-needed` issues

# Monday morning  (Zurich)

`@endgame-champ`:
- [x] Unpin the previous endgame plan from the [VS Code issue tracker](https://github.com/microsoft/vscode/issues)
- [x] Pin this endgame plan in the [VS Code issue tracker](https://github.com/microsoft/vscode/issues)
- [x] Assign TPIs
  - [x] Create TPI's for all verification needed bugs. Visit `Testing and Verification` on tools site, and generate groupings, then create TPIs. The TPI section below  will update with all of the generated items.
- [x] Pause automatic releases (this also ensures chat-pre-release isn't released) after 10am. ([Pipeline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=383))
- [x] Run the [Start Endgame](https://github.com/microsoft/vscode-engineering/actions/workflows/start-endgame.yml) workflow

  - PRs opened with auto-merge enabled — ensure they get reviewed and merged Monday morning so Insiders picks up the next milestone version:
    - [x] Version bump (`microsoft/vscode`): https://github.com/microsoft/vscode/pull/345477
    - [x] Endgame notebook milestone bump (`microsoft/vscode`): https://github.com/microsoft/vscode/pull/345476

  - If you need to run these steps manually, see the [Branching guide](https://github.com/microsoft/vscode-internalbacklog/blob/main/guidelines/endgame-guide.md#branching).
- [ ] In absence of the tech writer, follow the steps in the [website endgame issue](https://github.com/microsoft/vscode-website/wiki#performing-a-weekly-release)

# Monday morning (Redmond and Zurich)

`@team`:
- [Test plan items](https://github.com/issues?q=org%3Amicrosoft%20milestone%3A%221.145.0%22%20is%3Aissue%20is%3Aopen%20label%3Atestplan-item). All TPIs must be finished by noon. This includes verification TPIs.
- Make sure your TPIs are being tested and ping folks if to confirm they will finish by noon.

# Monday afternoon (Redmond and Zurich)

`@team`:
- Fix essential issues. Default to pushing to next iteration
- Release notes

# Monday EOD Redmond time

`@team`:
- All issues including late fixes, are verified ([query](https://github.com/issues?q=org%3Amicrosoft+milestone%3A%221.145.0%22+is%3Aissue+is%3Aclosed+reason%3Acompleted++label%3Abug+-label%3Averified+-label%3Aon-testplan+-label%3A*duplicate+-label%3Aduplicate+-label%3Ainvalid+-label%3A*as-designed+-label%3Aerror-telemetry+-label%3Averification-steps-needed+-label%3Az-author-verified+-label%3Aunreleased+-label%3A*not-reproducible+-label%3A*out-of-scope+sort%3Aupdated-asc))
- Release notes written

`@endgame-champ`:
- [x] Build and release Insiders from `release/<x.y>` branch so we can finish verification. ([Pipeline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=111))
- [x] Build stable from `release/<x.y>` branch (do not release) so that the Zurich team would have a build to release given no candidates. ([Pipline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=111))

# Tuesday by noon CET

`@team`:
- Fix essential issues. Default to pushing to next iteration
- Release notes

`@endgame-champ`:
- [x] Generate "Thank you" section of the release notes in the `vnext` branch of the `vscode-docs` repo.
    - [x] [Acknowledge third-party pull requests](https://tools.code.visualstudio.com/acknowledgement) in release notes.
    - [x] Acknowledge [issue trackers](https://github.com/microsoft/vscode-internalbacklog/wiki/Community-Triage---Credits#community-triage---role-based) from the community (do the copy-paste variant) -
- [ ] If this is not Patch Tuesday only:
  - [x] Build and release insiders from release/<x.y> (if there have been newer changes since last release)
  - [x] Build stable from release/<x.y> and release to MSFT folks
  - [x] Reenable automatic releases
    - A build is scheduled for 7:00 PM Zurich time (`19:00 GMT+2`); make sure automatic releases are reenabled before then so we get an Insiders build from `main` on Tuesday evening.

# Tuesday afternoon/Wednesday morning

- In extreme cases, accept candidate changes
    - [x] Build stable from `release/<x.y>`. Do *not* bump the VS Code version.
    - [x] Release stable to MSFT folks

# Wednesday
`@endgame-champ`:
- [x] Publish website so that in-product release notes are ready
- [x] Start Stable rollout to everyone (start percentage: `20%`, end time UTC: `6AM next Wednesday`)
- [x] Deploy vscode.dev
  - [x] Verify the [release candidate](https://dev.azure.com/monacotools/Monaco/_build?definitionId=276) `release/x.y` passed the sanity tests in the last step
  - [x] [Kick off deploy](https://dev.azure.com/monacotools/Monaco/_build?definitionId=276) (Branch `release/x.y`, Deployment Target `prod`, needs peer approval)
- [x] [Publish @vscode/chat-lib](https://dev.azure.com/monacotools/Monaco/_build?definitionId=683) (Branch `release/x.y`, Release Version `auto`; the release pipeline job requires two approvals)
- [x] Publish socials (ping Cynthia)
- [x] [Publish @types/vscode](https://github.com/microsoft/vscode/wiki/Publish-vscode-types) if you find type diffs after running the steps
- [x] Create an official release
  - [x] Create a tag (make sure you pull the release branch first): `git tag <x.y.z>`
  - [x] Push the tag: `git push origin <x.y.z>`
  - [x] Create a GitHub release: [Open the GitHub tags](https://github.com/microsoft/vscode/tags), and click far right ... > Create Release. Use the version as title <x.y.z> and use the release link `https://code.visualstudio.com/updates/v<x_y>` for the description
- [x] Close milestone (**do not** delete it): https://github.com/microsoft/vscode/milestones
- [x] Move all remaining issues to "On Deck"
- [x] Ensure that the latest Insiders release from main has succeeded


---
# DOCUMENT_SOURCE: vscode_insiders::endgame-plan_346279
- **CANONICAL_URL**: https://github.com/microsoft/vscode/issues/346279
- **RAW_SOURCE_URL**: https://github.com/microsoft/vscode/issues/346279
- **SHA256_FINGERPRINT**: `d65fe3a95fadfef7ee3c70e5ce4c6ae97070908c040573ac130792a56a190e0f`
- **LAST_VERIFIED_UTC**: 2026-11-06T05:48:43.971858+00:00
---

# VS Code Insiders Roadmap: 1.145.1 Endgame
- **Issue Number**: #346279
- **Category**: `endgame-plan`
- **State**: closed
- **Source Issue**: https://github.com/microsoft/vscode/issues/346279

- [x] Create a milestone `1.145.1` **@deepak1556**
- [x] Bump the version number & run `npm i` to bump `package-lock.json` as well. Ensure there are no other `package-lock.json` changes. **@deepak1556**
- [x] [🔖candidate issues](https://github.com/issues?q=org%3Amicrosoft%20is%3Aissue%20milestone%3A%221.145.1%22%20label%3Acandidate)
- [x] Assign candidate issues to the recovery milestone **team**
- [x] Review the `candidate` issues, and if they pass the review assign them to the recovery milestone **team**
- [x] All `candidate` fixes are peer reviewed and pushed to `main` and then cherry-picked into the release branch **team**
- [x] Initiate `insiders` build from `main` — Remaining work confirmed complete by @amunger at recovery closeout; not independently re-exercised here.
- [x] Issues are tested in the `insiders` **team** — Remaining work confirmed complete by @amunger at recovery closeout; not independently re-exercised here.
- [x] Build and manually release Insider from main branch for vscode.dev (if there were vscode.dev candidates) — **Not applicable:** no vscode.dev candidate in this recovery.
  - [x] Issues are tested in the `insiders` **team** — **Not applicable:** conditional vscode.dev step.
- [x] Build `stable` for all platforms from release branch **@deepak1556**
- [x] Issues are verified on `stable` build and the `verified` label is added **@deepak1556**
- [x] Check `https://github.com/Microsoft/vscode/compare/release/<x.y>` to ensure no other commits have been made in the release branch **@deepak1556**
- [x] ~~The `insiders` build with all candidate fixes needs to be in the wild for 24 hours before recovery release, unless explicitly approved by @kieferrm~~ — **Skipped:** @amunger confirmed the recovery proceeded without the 24-hour soak. This records the actual deviation, not an assertion of a named approval.
- [x] Update the release notes and include a link to a query for the fixed issues @ntrogh
- [x] Publish website @ntrogh
- [x] Publish stable build **@deepak1556**
- [x] (if there were vscode.dev candidates) Trigger the [vscode.dev Deploy pipeline](https://dev.azure.com/monacotools/Monaco/_build?definitionId=276) for `release/x.y` for the `prod` deployment target. **@deepak1556** — **Not applicable:** no vscode.dev candidate in this recovery.
  - [x] Request approval from another team member at the necessary step to deploy the vscode.dev build. **@deepak1556** — **Not applicable:** no vscode.dev candidate in this recovery.
- [x] [Publish @vscode/chat-lib](https://dev.azure.com/monacotools/Monaco/_build?definitionId=683) (Branch `release/x.y`, Release Version `patch`; the release pipeline job requires two approvals) **@deepak1556** — **Not applicable:** no Copilot Chat/library code changes; only `engines.vscode` changed. Patch publication run 493511 was canceled.
- [x] Create an official release **@deepak1556**
  - [x] Create a tag (make sure you pull the release branch first): `git tag <x.y.z> release/<x.y>`
  - [x] Push the tag: `git push origin <x.y.z>`
  - [x] Create a GitHub release: [Open the GitHub tags](https://github.com/microsoft/vscode/tags), and click far right `... > Create Release`. Use the correct title and description from our release notes. [Example](https://github.com/microsoft/vscode/releases/tag/1.81.1)
- [x] Close the milestone on [GitHub](https://github.com/microsoft/vscode/milestones) **@deepak1556**

## Recovery evidence

- Version bump: #346285. Approved candidate backports: #346275 and #346280. Both candidate issues (#346286, #346287) are closed and labeled `verified`.
- Stable [493338](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=493338&view=results): build, Publish, and Sanity succeeded at `6bab64e2d12b04d04c0d99c27ff166023efd1dda`. Release branch comparison contains only the version bump and the two candidate backports since 1.145.0.
- Packaged Windows ARM64 verification: edit-survival attribution was exercised with real Copilot edits and Git commits, including an overwrite control. Engine pairing was exercised with 26 controlled checks against the exact packaged router and a no-network capture sink; no native engine snapshots arrived during the live model calls. Live account-switching/subagent and backend-ingestion checks were not performed.
- Internal Stable [493439](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=493439&view=results) succeeded. Superseding rollout [493451](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=493451&view=results) succeeded, targeting the same commit and replacing 1.145.0. Public Windows update API now serves 1.145.1 at that commit.
- Website production [493455](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=493455&view=results) succeeded; [release notes](https://code.visualstudio.com/updates/v1_145) include the 1.145.1 issue query.
- [Official 1.145.1 GitHub release](https://github.com/microsoft/vscode/releases/tag/1.145.1) and tag created at the shipped commit.
- Chat-lib publication was deemed not applicable: Copilot Chat/library code and package version did not change. Only the VS Code engine requirement changed. [493511](https://dev.azure.com/monacotools/Monaco/_build/results?buildId=493511&view=results) is confirmed canceled.
- **Closeout:** @amunger confirmed remaining release work complete and that 1.145.1 is rolling out. The 24-hour soak was explicitly not followed; the checklist records that deviation rather than claiming the wait or a named waiver occurred.

[comment authored by copilot]


---
# DOCUMENT_SOURCE: vscode_insiders::endgame-plan_346427
- **CANONICAL_URL**: https://github.com/microsoft/vscode/issues/346427
- **RAW_SOURCE_URL**: https://github.com/microsoft/vscode/issues/346427
- **SHA256_FINGERPRINT**: `7eed945f870c1d4b1ae8867df6056882b837a38fa9bf9f0dcfc1d9adaead9d93`
- **LAST_VERIFIED_UTC**: 2026-11-06T19:05:39.543045+00:00
---

# VS Code Insiders Roadmap: 1.145.2 Endgame
- **Issue Number**: #346427
- **Category**: `endgame-plan`
- **State**: closed
- **Source Issue**: https://github.com/microsoft/vscode/issues/346427

- [x] Create a milestone `1.145.2` **@deepak1556**
- [x] Bump the version number & run `npm i` to bump `package-lock.json` as well. Ensure there are no other `package-lock.json` changes. **@deepak1556**
- [x] [🔖candidate issues](https://github.com/issues?q=org%3Amicrosoft%20is%3Aissue%20milestone%3A%221.145.2%22%20label%3Acandidate)
- [x] Assign candidate issues to the recovery milestone **team**
- [x] Review the `candidate` issues, and if they pass the review assign them to the recovery milestone **team**
- [x] All `candidate` fixes are peer reviewed and pushed to `main` and then cherry-picked into the release branch **team**
- [x] Initiate `insiders` build from `main`
- [x] Issues are tested in the `insiders` **team**
- [ ] Build and manually release Insider from main branch for vscode.dev (if there were vscode.dev candidates)
  - [ ] Issues are tested in the `insiders` **team**
- [x] Build `stable` for all platforms from release branch **@deepak1556**
- [x] Issues are verified on `stable` build and the `verified` label is added **@deepak1556**
- [x] Check `https://github.com/Microsoft/vscode/compare/release/<x.y>` to ensure no other commits have been made in the release branch **@deepak1556**
- [x] The `insiders` build with all candidate fixes needs to be in the wild for 24 hours before recovery release, unless explicitly approved by @kieferrm
- [x] Update the release notes and include a link to a query for the fixed issues @ntrogh
- [x] Publish website @ntrogh
- [x] Publish stable build **@deepak1556**
- [ ] (if there were vscode.dev candidates) Trigger the [vscode.dev Deploy pipeline](https://dev.azure.com/monacotools/Monaco/_build?definitionId=276) for `release/x.y` for the `prod` deployment target. **@deepak1556**
  - [ ] Request approval from another team member at the necessary step to deploy the vscode.dev build. **@deepak1556**
- [x] [Publish @vscode/chat-lib](https://dev.azure.com/monacotools/Monaco/_build?definitionId=683) (Branch `release/x.y`, Release Version `patch`; the release pipeline job requires two approvals) **@deepak1556**
- [x] Create an official release **@deepak1556**
  - [x] Create a tag (make sure you pull the release branch first): `git tag <x.y.z> release/<x.y>`
  - [x] Push the tag: `git push origin <x.y.z>`
  - [x] Create a GitHub release: [Open the GitHub tags](https://github.com/microsoft/vscode/tags), and click far right `... > Create Release`. Use the correct title and description from our release notes. [Example](https://github.com/microsoft/vscode/releases/tag/1.81.1)
- [x] Close the milestone on [GitHub](https://github.com/microsoft/vscode/milestones) **@deepak1556**


---
# DOCUMENT_SOURCE: vscode_insiders::endgame-plan_346882
- **CANONICAL_URL**: https://github.com/microsoft/vscode/issues/346882
- **RAW_SOURCE_URL**: https://github.com/microsoft/vscode/issues/346882
- **SHA256_FINGERPRINT**: `e077509966ea8f7fc95606e2f6edc04c1f3ec7922a618fd5474930e666e0a06c`
- **LAST_VERIFIED_UTC**: 2026-11-11T19:24:27.293311+00:00
---

# VS Code Insiders Roadmap: 1.146.0 Endgame
- **Issue Number**: #346882
- **Category**: `endgame-plan`
- **State**: closed
- **Source Issue**: https://github.com/microsoft/vscode/issues/346882

[Endgame guide](https://github.com/microsoft/vscode-internalbacklog/blob/main/guidelines/endgame-guide.md)

# Before Monday 6AM Zurich time

`@team`:
- Update endgame availability
- Test plan items created
- Milestone only has TPIs. All other issues need to be closed
- All closed issues in milestone labeled `on-testplan`, `bug`, or `verification-needed`
- Verification steps added to `bug` and `verification-needed` issues

# Monday morning  (Zurich)

`@endgame-champ`:
- [x] Unpin the previous endgame plan from the [VS Code issue tracker](https://github.com/microsoft/vscode/issues)
- [x] Pin this endgame plan in the [VS Code issue tracker](https://github.com/microsoft/vscode/issues)
- [x] Assign TPIs
  - [x] Create TPI's for all verification needed bugs. Visit `Testing and Verification` on tools site, and generate groupings, then create TPIs. The TPI section below  will update with all of the generated items.
- [x] Pause automatic releases (this also ensures chat-pre-release isn't released) after 10am. ([Pipeline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=383))
- [x] Run the [Start Endgame](https://github.com/microsoft/vscode-engineering/actions/workflows/start-endgame.yml) workflow

  - PRs opened with auto-merge enabled — ensure they get reviewed and merged Monday morning so Insiders picks up the next milestone version:
    - [x] Version bump (`microsoft/vscode`): https://github.com/microsoft/vscode/pull/346890
    - [x] Endgame notebook milestone bump (`microsoft/vscode`): https://github.com/microsoft/vscode/pull/346889

  - If you need to run these steps manually, see the [Branching guide](https://github.com/microsoft/vscode-internalbacklog/blob/main/guidelines/endgame-guide.md#branching).
- [ ] In absence of the tech writer, follow the steps in the [website endgame issue](https://github.com/microsoft/vscode-website/wiki#performing-a-weekly-release)

# Monday morning (Redmond and Zurich)

`@team`:
- [Test plan items](https://github.com/issues?q=org%3Amicrosoft%20milestone%3A%221.146.0%22%20is%3Aissue%20is%3Aopen%20label%3Atestplan-item). All TPIs must be finished by noon. This includes verification TPIs.
- Make sure your TPIs are being tested and ping folks if to confirm they will finish by noon.

# Monday afternoon (Redmond and Zurich)

`@team`:
- Fix essential issues. Default to pushing to next iteration
- Release notes

# Monday EOD Redmond time

`@team`:
- All issues including late fixes, are verified ([query](https://github.com/issues?q=org%3Amicrosoft+milestone%3A%221.146.0%22+is%3Aissue+is%3Aclosed+reason%3Acompleted++label%3Abug+-label%3Averified+-label%3Aon-testplan+-label%3A*duplicate+-label%3Aduplicate+-label%3Ainvalid+-label%3A*as-designed+-label%3Aerror-telemetry+-label%3Averification-steps-needed+-label%3Az-author-verified+-label%3Aunreleased+-label%3A*not-reproducible+-label%3A*out-of-scope+sort%3Aupdated-asc))
- Release notes written

`@endgame-champ`:
- [x] Build and release Insiders from `release/<x.y>` branch so we can finish verification. ([Pipeline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=111))
- [x] Build stable from `release/<x.y>` branch (do not release) so that the Zurich team would have a build to release given no candidates. ([Pipline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=111))

# Tuesday by noon CET

`@team`:
- Fix essential issues. Default to pushing to next iteration
- Release notes

`@endgame-champ`:
- [x] Generate "Thank you" section of the release notes in the `vnext` branch of the `vscode-docs` repo.
    - [x] [Acknowledge third-party pull requests](https://tools.code.visualstudio.com/acknowledgement) in release notes.
    - [x] Acknowledge [issue trackers](https://github.com/microsoft/vscode-internalbacklog/wiki/Community-Triage---Credits#community-triage---role-based) from the community (do the copy-paste variant) -
- [ ] If this is not Patch Tuesday only:
  - [ ] Build and release insiders from release/<x.y> (if there have been newer changes since last release)
  - [ ] Build stable from release/<x.y> and release to MSFT folks
  - [ ] Reenable automatic releases
    - A build is scheduled for 7:00 PM Zurich time (`19:00 GMT+2`); make sure automatic releases are reenabled before then so we get an Insiders build from `main` on Tuesday evening.

# Tuesday afternoon/Wednesday morning

- In extreme cases, accept candidate changes
    - [x] Build stable from `release/<x.y>`. Do *not* bump the VS Code version.
    - [x] Release stable to MSFT folks

# Wednesday
`@endgame-champ`:
- [x] Publish website so that in-product release notes are ready
- [x] Start Stable rollout to everyone (start percentage: `20%`, end time UTC: `6AM next Wednesday`)
- [x] Deploy vscode.dev
  - [x] Verify the [release candidate](https://dev.azure.com/monacotools/Monaco/_build?definitionId=276) `release/x.y` passed the sanity tests in the last step
  - [x] [Kick off deploy](https://dev.azure.com/monacotools/Monaco/_build?definitionId=276) (Branch `release/x.y`, Deployment Target `prod`, needs peer approval)
- [x] [Publish @vscode/chat-lib](https://dev.azure.com/monacotools/Monaco/_build?definitionId=683) (Branch `release/x.y`, Release Version `auto`; the release pipeline job requires two approvals)
- [x] Publish socials (ping Cynthia)
- [x] [Publish @types/vscode](https://github.com/microsoft/vscode/wiki/Publish-vscode-types) if you find type diffs after running the steps
- [x] Create an official release
  - [x] Create a tag (make sure you pull the release branch first): `git tag <x.y.z>`
  - [x] Push the tag: `git push origin <x.y.z>`
  - [x] Create a GitHub release: [Open the GitHub tags](https://github.com/microsoft/vscode/tags), and click far right ... > Create Release. Use the version as title <x.y.z> and use the release link `https://code.visualstudio.com/updates/v<x_y>` for the description
- [x] Close milestone (**do not** delete it): https://github.com/microsoft/vscode/milestones
- [x] Move all remaining issues to "On Deck"
- [x] Ensure that the latest Insiders release from main has succeeded


---
# DOCUMENT_SOURCE: vscode_insiders::endgame-plan_348483
- **CANONICAL_URL**: https://github.com/microsoft/vscode/issues/348483
- **RAW_SOURCE_URL**: https://github.com/microsoft/vscode/issues/348483
- **SHA256_FINGERPRINT**: `6155adabb15d02aa0bcbf4a9612b44b7acb202c76ad87acd77034fe946b5db2b`
- **LAST_VERIFIED_UTC**: 2026-11-23T23:37:12.473169+00:00
---

# VS Code Insiders Roadmap: 1.147.0 Endgame
- **Issue Number**: #348483
- **Category**: `endgame-plan`
- **State**: closed
- **Source Issue**: https://github.com/microsoft/vscode/issues/348483

[Endgame guide](https://github.com/microsoft/vscode-internalbacklog/blob/main/guidelines/endgame-guide.md)

# Before Monday 6AM Zurich time

`@team`:
- Update endgame availability
- Test plan items created
- Milestone only has TPIs. All other issues need to be closed
- All closed issues in milestone labeled `on-testplan`, `bug`, or `verification-needed`
- Verification steps added to `bug` and `verification-needed` issues

# Monday morning  (Zurich)

`@endgame-champ`:
- [x] Unpin the previous endgame plan from the [VS Code issue tracker](https://github.com/microsoft/vscode/issues)
- [x] Pin this endgame plan in the [VS Code issue tracker](https://github.com/microsoft/vscode/issues)
- [x] Assign TPIs
  - [x] Create TPI's for all verification needed bugs. Visit `Testing and Verification` on tools site, and generate groupings, then create TPIs. The TPI section below  will update with all of the generated items.
- [x] Pause automatic releases (this also ensures chat-pre-release isn't released) after 10am. ([Pipeline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=383))
- [x] Run the [Start Endgame](https://github.com/microsoft/vscode-engineering/actions/workflows/start-endgame.yml) workflow

  - PRs opened with auto-merge enabled — ensure they get reviewed and merged Monday morning so Insiders picks up the next milestone version:
    - [x] Version bump (`microsoft/vscode`): https://github.com/microsoft/vscode/pull/348492
    - [x] Endgame notebook milestone bump (`microsoft/vscode`): https://github.com/microsoft/vscode/pull/348491

  - If you need to run these steps manually, see the [Branching guide](https://github.com/microsoft/vscode-internalbacklog/blob/main/guidelines/endgame-guide.md#branching).
- [x] In absence of the tech writer, follow the steps in the [website endgame issue](https://github.com/microsoft/vscode-website/wiki#performing-a-weekly-release)

# Monday morning (Redmond and Zurich)

`@team`:
- [Test plan items](https://github.com/issues?q=org%3Amicrosoft%20milestone%3A%221.147.0%22%20is%3Aissue%20is%3Aopen%20label%3Atestplan-item). All TPIs must be finished by noon. This includes verification TPIs.
- Make sure your TPIs are being tested and ping folks if to confirm they will finish by noon.

# Monday afternoon (Redmond and Zurich)

`@team`:
- Fix essential issues. Default to pushing to next iteration
- Release notes

# Monday EOD Redmond time

`@team`:
- All issues including late fixes, are verified ([query](https://github.com/issues?q=org%3Amicrosoft+milestone%3A%221.147.0%22+is%3Aissue+is%3Aclosed+reason%3Acompleted++label%3Abug+-label%3Averified+-label%3Aon-testplan+-label%3A*duplicate+-label%3Aduplicate+-label%3Ainvalid+-label%3A*as-designed+-label%3Aerror-telemetry+-label%3Averification-steps-needed+-label%3Az-author-verified+-label%3Aunreleased+-label%3A*not-reproducible+-label%3A*out-of-scope+sort%3Aupdated-asc))
- Release notes written

`@endgame-champ`:
- [x] Build and release Insiders from `release/<x.y>` branch so we can finish verification. ([Pipeline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=111))
- [x] Build stable from `release/<x.y>` branch (do not release) so that the Zurich team would have a build to release given no candidates. ([Pipline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=111))

# Tuesday by noon CET

`@team`:
- Fix essential issues. Default to pushing to next iteration
- Release notes

`@endgame-champ`:
- [x] Generate "Thank you" section of the release notes in the `vnext` branch of the `vscode-docs` repo.
    - [x] [Acknowledge third-party pull requests](https://tools.code.visualstudio.com/acknowledgement) in release notes.
    - [x] Acknowledge [issue trackers](https://github.com/microsoft/vscode-internalbacklog/wiki/Community-Triage---Credits#community-triage---role-based) from the community (do the copy-paste variant) -
- [x] If this is not Patch Tuesday only:
  - [x] Build and release insiders from release/<x.y> (if there have been newer changes since last release)
  - [x] Build stable from release/<x.y> and release to MSFT folks
  - [x] Reenable automatic releases
    - A build is scheduled for 7:00 PM Zurich time (`19:00 GMT+2`); make sure automatic releases are reenabled before then so we get an Insiders build from `main` on Tuesday evening.

# Tuesday afternoon/Wednesday morning

- In extreme cases, accept candidate changes
    - [ ] Build stable from `release/<x.y>`. Do *not* bump the VS Code version.
    - [ ] Release stable to MSFT folks

# Wednesday
`@endgame-champ`:
- [x] Publish website so that in-product release notes are ready
- [x] Start Stable rollout to everyone (start percentage: `20%`, end time UTC: `6AM next Wednesday`)
- [x] Deploy vscode.dev
  - [x] Verify the [release candidate](https://dev.azure.com/monacotools/Monaco/_build?definitionId=276) `release/x.y` passed the sanity tests in the last step
  - [x] [Kick off deploy](https://dev.azure.com/monacotools/Monaco/_build?definitionId=276) (Branch `release/x.y`, Deployment Target `prod`, needs peer approval)
- [x] [Publish @vscode/chat-lib](https://dev.azure.com/monacotools/Monaco/_build?definitionId=683) (Branch `release/x.y`, Release Version `auto`; the release pipeline job requires two approvals)
- [x] Publish socials (ping Cynthia)
- [x] [Publish @types/vscode](https://github.com/microsoft/vscode/wiki/Publish-vscode-types) if you find type diffs after running the steps
- [x] Create an official release
  - [x] Create a tag (make sure you pull the release branch first): `git tag <x.y.z>`
  - [x] Push the tag: `git push origin <x.y.z>`
  - [x] Create a GitHub release: [Open the GitHub tags](https://github.com/microsoft/vscode/tags), and click far right ... > Create Release. Use the version as title <x.y.z> and use the release link `https://code.visualstudio.com/updates/v<x_y>` for the description
- [x] Close milestone (**do not** delete it): https://github.com/microsoft/vscode/milestones
- [x] Move all remaining issues to "On Deck"
- [x] Ensure that the latest Insiders release from main has succeeded


---
# DOCUMENT_SOURCE: vscode_insiders::endgame-plan_349753
- **CANONICAL_URL**: https://github.com/microsoft/vscode/issues/349753
- **RAW_SOURCE_URL**: https://github.com/microsoft/vscode/issues/349753
- **SHA256_FINGERPRINT**: `54bdc8d0e0edf02d8a2c766bcaf8e51e3dc80226b485dda079386ee4e941b934`
- **LAST_VERIFIED_UTC**: 2026-12-01T01:30:17.192132+00:00
---

# VS Code Insiders Roadmap: 1.148.0 Endgame
- **Issue Number**: #349753
- **Category**: `endgame-plan`
- **State**: closed
- **Source Issue**: https://github.com/microsoft/vscode/issues/349753

[Endgame guide](https://github.com/microsoft/vscode-internalbacklog/blob/main/guidelines/endgame-guide.md)

# Before Monday 6AM Zurich time

`@team`:
- Update endgame availability
- Test plan items created
- Milestone only has TPIs. All other issues need to be closed
- All closed issues in milestone labeled `on-testplan`, `bug`, or `verification-needed`
- Verification steps added to `bug` and `verification-needed` issues

# Monday morning  (Zurich)

`@endgame-champ`:
- [x] Unpin the previous endgame plan from the [VS Code issue tracker](https://github.com/microsoft/vscode/issues)
- [x] Pin this endgame plan in the [VS Code issue tracker](https://github.com/microsoft/vscode/issues)
- [x] Assign TPIs
  - [x] Create TPI's for all verification needed bugs. Visit `Testing and Verification` on tools site, and generate groupings, then create TPIs. The TPI section below  will update with all of the generated items.
- [x] Pause automatic releases (this also ensures chat-pre-release isn't released) after 10am. ([Pipeline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=383))
- [x] Run the [Start Endgame](https://dev.azure.com/monacotools/Monaco/_build?definitionId=730) pipeline. It replaces the workflow below, which can no longer sign in to Azure. It pushes the version bump and endgame notebook branches but doesn't open their PRs: open them from the links it adds under this task, enable auto-merge, and get them approved.

  - Open these PRs, enable auto-merge, and get them reviewed and merged Monday morning so Insiders picks up the next milestone version:
    - [x] Version bump (`microsoft/vscode`): [open the PR](https://github.com/microsoft/vscode/compare/main...automation/bump-version-1.149.0?quick_pull=1&title=Bump%20version%20to%201.149.0&body=Automated%20version%20bump%20after%20release%20branch%20creation.%0A%0A1.148.0%20%E2%86%92%201.149.0%20(copilot%200.76.0%20%E2%86%92%200.77.0)%0A%0A**How%20this%20bump%20was%20generated%3A**%0A-%20The%20edits%20of%20%60scripts%2Fvscode-version-bump%2Fbump-version-fields.ts%60%20in%20microsoft%2Fvscode-engineering%2C%20which%20only%20change%20the%20version%20values%0A%0ATriggered%20by%20%5Bpipeline%20run%5D(https%3A%2F%2Fdev.azure.com%2Fmonacotools%2FMonaco%2F_build%2Fresults%3FbuildId%3D502599))
    - [x] Endgame notebook milestone bump (`microsoft/vscode`): [open the PR](https://github.com/microsoft/vscode/compare/main...automation/update-endgame-notebooks-1.148?quick_pull=1&title=Update%20endgame%20notebook%20milestones%20to%201.148.0&body=Automated%20milestone%20update%20for%20endgame%20notebooks.%0A%0AUpdated%20milestone%20to%201.148.0%20in%3A%0A-%20%60.vscode%2Fnotebooks%2Fendgame.github-issues%60%0A-%20%60.vscode%2Fnotebooks%2Fmy-endgame.github-issues%60%0A%0ATriggered%20by%20%5Bpipeline%20run%5D(https%3A%2F%2Fdev.azure.com%2Fmonacotools%2FMonaco%2F_build%2Fresults%3FbuildId%3D502599))

- [ ] ~~Run the [Start Endgame](https://github.com/microsoft/vscode-engineering/actions/workflows/start-endgame.yml) workflow~~
  - ~~If you need to run these steps manually, see the [Branching guide](https://github.com/microsoft/vscode-internalbacklog/blob/main/guidelines/endgame-guide.md#branching).~~
- [x] In absence of the tech writer, follow the steps in the [website endgame issue](https://github.com/microsoft/vscode-website/wiki#performing-a-weekly-release)

# Monday morning (Redmond and Zurich)

`@team`:
- [Test plan items](https://github.com/issues?q=org%3Amicrosoft%20milestone%3A%221.148.0%22%20is%3Aissue%20is%3Aopen%20label%3Atestplan-item). All TPIs must be finished by noon. This includes verification TPIs.
- Make sure your TPIs are being tested and ping folks if to confirm they will finish by noon.

# Monday afternoon (Redmond and Zurich)

`@team`:
- Fix essential issues. Default to pushing to next iteration
- Release notes

# Monday EOD Redmond time

`@team`:
- All issues including late fixes, are verified ([query](https://github.com/issues?q=org%3Amicrosoft+milestone%3A%221.148.0%22+is%3Aissue+is%3Aclosed+reason%3Acompleted++label%3Abug+-label%3Averified+-label%3Aon-testplan+-label%3A*duplicate+-label%3Aduplicate+-label%3Ainvalid+-label%3A*as-designed+-label%3Aerror-telemetry+-label%3Averification-steps-needed+-label%3Az-author-verified+-label%3Aunreleased+-label%3A*not-reproducible+-label%3A*out-of-scope+sort%3Aupdated-asc))
- Release notes written

`@endgame-champ`:
- [x] Build and release Insiders from `release/<x.y>` branch so we can finish verification. ([Pipeline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=111))
- [x] Build stable from `release/<x.y>` branch (do not release) so that the Zurich team would have a build to release given no candidates. ([Pipline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=111))

# Tuesday by noon CET

`@team`:
- Fix essential issues. Default to pushing to next iteration
- Release notes

`@endgame-champ`:
- [x] Generate "Thank you" section of the release notes in the `vnext` branch of the `vscode-docs` repo.
    - [x] [Acknowledge third-party pull requests](https://tools.code.visualstudio.com/acknowledgement) in release notes.
    - [x] Acknowledge [issue trackers](https://github.com/microsoft/vscode-internalbacklog/wiki/Community-Triage---Credits#community-triage---role-based) from the community (do the copy-paste variant) -
- [x] If this is not Patch Tuesday only:
  - [x] Build and release insiders from release/<x.y> (if there have been newer changes since last release)
  - [x] Build stable from release/<x.y> and release to MSFT folks
  - [x] Reenable automatic releases
    - A build is scheduled for 7:00 PM Zurich time (`19:00 GMT+2`); make sure automatic releases are reenabled before then so we get an Insiders build from `main` on Tuesday evening.

# Tuesday afternoon/Wednesday morning

- In extreme cases, accept candidate changes
    - [ ] Build stable from `release/<x.y>`. Do *not* bump the VS Code version.
    - [ ] Release stable to MSFT folks

# Wednesday
`@endgame-champ`:
- [x] Publish website so that in-product release notes are ready
- [x] Start Stable rollout to everyone (start percentage: `20%`, end time UTC: `6AM next Wednesday`)
- [x] Deploy vscode.dev
  - [x] Verify the [release candidate](https://dev.azure.com/monacotools/Monaco/_build?definitionId=276) `release/x.y` passed the sanity tests in the last step
  - [x] [Kick off deploy](https://dev.azure.com/monacotools/Monaco/_build?definitionId=276) (Branch `release/x.y`, Deployment Target `prod`, needs peer approval)
- [x] [Publish @vscode/chat-lib](https://dev.azure.com/monacotools/Monaco/_build?definitionId=683) (Branch `release/x.y`, Release Version `auto`; the release pipeline job requires two approvals)
- [x] Publish socials (ping Cynthia)
- [x] [Publish @types/vscode](https://github.com/microsoft/vscode/wiki/Publish-vscode-types) if you find type diffs after running the steps
- [x] Create an official release
  - [x] Create a tag (make sure you pull the release branch first): `git tag <x.y.z>`
  - [x] Push the tag: `git push origin <x.y.z>`
  - [x] Create a GitHub release: [Open the GitHub tags](https://github.com/microsoft/vscode/tags), and click far right ... > Create Release. Use the version as title <x.y.z> and use the release link `https://code.visualstudio.com/updates/v<x_y>` for the description
- [x] Close milestone (**do not** delete it): https://github.com/microsoft/vscode/milestones
- [x] Move all remaining issues to "On Deck"
- [x] Ensure that the latest Insiders release from main has succeeded


---
# DOCUMENT_SOURCE: vscode_insiders::endgame-plan_351147
- **CANONICAL_URL**: https://github.com/microsoft/vscode/issues/351147
- **RAW_SOURCE_URL**: https://github.com/microsoft/vscode/issues/351147
- **SHA256_FINGERPRINT**: `3bd3c8bc261db724d211c2b1585b640a4361cf99954aa2e608b72720d44a109c`
- **LAST_VERIFIED_UTC**: 2026-12-03T14:46:41.070645+00:00
---

# VS Code Insiders Roadmap: 1.149.0 Endgame
- **Issue Number**: #351147
- **Category**: `endgame-plan`
- **State**: closed
- **Source Issue**: https://github.com/microsoft/vscode/issues/351147

[Endgame guide](https://github.com/microsoft/vscode-internalbacklog/blob/main/guidelines/endgame-guide.md)

# Before Monday 6AM Zurich time

`@team`:
- Update endgame availability
- Test plan items created
- Milestone only has TPIs. All other issues need to be closed
- All closed issues in milestone labeled `on-testplan`, `bug`, or `verification-needed`
- Verification steps added to `bug` and `verification-needed` issues

# Monday morning  (Zurich)

`@endgame-champ`:
- [x] Unpin the previous endgame plan from the [VS Code issue tracker](https://github.com/microsoft/vscode/issues)
- [x] Pin this endgame plan in the [VS Code issue tracker](https://github.com/microsoft/vscode/issues)
- [x] Assign TPIs
  - [ ] Create TPI's for all verification needed bugs. Visit `Testing and Verification` on tools site, and generate groupings, then create TPIs. The TPI section below  will update with all of the generated items.
- [x] Pause automatic releases (this also ensures chat-pre-release isn't released) after 10am. ([Pipeline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=383))
- [x] Run the [Start Endgame](https://dev.azure.com/monacotools/Monaco/_build?definitionId=730) pipeline. It replaces the workflow below, which can no longer sign in to Azure. It pushes the version bump and endgame notebook branches but doesn't open their PRs: open them from the links it adds under this task, enable auto-merge, and get them approved.

  - Open these PRs, enable auto-merge, and get them reviewed and merged Monday morning so Insiders picks up the next milestone version:
    - [x] Version bump (`microsoft/vscode`): [open the PR](https://github.com/microsoft/vscode/compare/main...automation/bump-version-1.150.0?quick_pull=1&title=Bump%20version%20to%201.150.0&body=Automated%20version%20bump%20after%20release%20branch%20creation.%0A%0A1.149.0%20%E2%86%92%201.150.0%20(copilot%200.77.0%20%E2%86%92%200.78.0)%0A%0A**How%20this%20bump%20was%20generated%3A**%0A-%20The%20edits%20of%20%60scripts%2Fvscode-version-bump%2Fbump-version-fields.ts%60%20in%20microsoft%2Fvscode-engineering%2C%20which%20only%20change%20the%20version%20values%0A%0ATriggered%20by%20%5Bpipeline%20run%5D(https%3A%2F%2Fdev.azure.com%2Fmonacotools%2FMonaco%2F_build%2Fresults%3FbuildId%3D505665))
    - [x] Endgame notebook milestone bump (`microsoft/vscode`): [open the PR](https://github.com/microsoft/vscode/compare/main...automation/update-endgame-notebooks-1.149?quick_pull=1&title=Update%20endgame%20notebook%20milestones%20to%201.149.0&body=Automated%20milestone%20update%20for%20endgame%20notebooks.%0A%0AUpdated%20milestone%20to%201.149.0%20in%3A%0A-%20%60.vscode%2Fnotebooks%2Fendgame.github-issues%60%0A-%20%60.vscode%2Fnotebooks%2Fmy-endgame.github-issues%60%0A%0ATriggered%20by%20%5Bpipeline%20run%5D(https%3A%2F%2Fdev.azure.com%2Fmonacotools%2FMonaco%2F_build%2Fresults%3FbuildId%3D505665))

- [ ] ~~Run the [Start Endgame](https://github.com/microsoft/vscode-engineering/actions/workflows/start-endgame.yml) workflow~~
  - ~~If you need to run these steps manually, see the [Branching guide](https://github.com/microsoft/vscode-internalbacklog/blob/main/guidelines/endgame-guide.md#branching).~~
- [x] In absence of the tech writer, follow the steps in the [website endgame issue](https://github.com/microsoft/vscode-website/wiki#performing-a-weekly-release)

# Monday morning (Redmond and Zurich)

`@team`:
- [Test plan items](https://github.com/issues?q=org%3Amicrosoft%20milestone%3A%221.149.0%22%20is%3Aissue%20is%3Aopen%20label%3Atestplan-item). All TPIs must be finished by noon. This includes verification TPIs.
- Make sure your TPIs are being tested and ping folks if to confirm they will finish by noon.

# Monday afternoon (Redmond and Zurich)

`@team`:
- Fix essential issues. Default to pushing to next iteration
- Release notes

# Monday EOD Redmond time

`@team`:
- All issues including late fixes, are verified ([query](https://github.com/issues?q=org%3Amicrosoft+milestone%3A%221.149.0%22+is%3Aissue+is%3Aclosed+reason%3Acompleted++label%3Abug+-label%3Averified+-label%3Aon-testplan+-label%3A*duplicate+-label%3Aduplicate+-label%3Ainvalid+-label%3A*as-designed+-label%3Aerror-telemetry+-label%3Averification-steps-needed+-label%3Az-author-verified+-label%3Aunreleased+-label%3A*not-reproducible+-label%3A*out-of-scope+sort%3Aupdated-asc))
- Release notes written

`@endgame-champ`:
- [x] Build and release Insiders from `release/<x.y>` branch so we can finish verification. ([Pipeline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=111))
- [x] Build stable from `release/<x.y>` branch (do not release) so that the Zurich team would have a build to release given no candidates. ([Pipline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=111))

# Tuesday by noon CET

`@team`:
- Fix essential issues. Default to pushing to next iteration
- Release notes

`@endgame-champ`:
- [x] Generate "Thank you" section of the release notes in the `vnext` branch of the `vscode-docs` repo.
    - [x] [Acknowledge third-party pull requests](https://tools.code.visualstudio.com/acknowledgement) in release notes.
    - [x] Acknowledge [issue trackers](https://github.com/microsoft/vscode-internalbacklog/wiki/Community-Triage---Credits#community-triage---role-based) from the community (do the copy-paste variant) -
- [ ] If this is not Patch Tuesday only:
  - [x] Build and release insiders from release/<x.y> (if there have been newer changes since last release)
  - [ ] Build stable from release/<x.y> and release to MSFT folks
  - [x] Reenable automatic releases
    - A build is scheduled for 7:00 PM Zurich time (`19:00 GMT+2`); make sure automatic releases are reenabled before then so we get an Insiders build from `main` on Tuesday evening.

# Tuesday afternoon/Wednesday morning

- In extreme cases, accept candidate changes
    - [x] Build stable from `release/<x.y>`. Do *not* bump the VS Code version.
    - [x] Release stable to MSFT folks

# Wednesday
`@endgame-champ`:
- [x] Publish website so that in-product release notes are ready
- [x] Start Stable rollout to everyone (start percentage: `20%`, end time UTC: `6AM next Wednesday`)
- [x] Deploy vscode.dev
  - [x] Verify the [release candidate](https://dev.azure.com/monacotools/Monaco/_build?definitionId=276) `release/x.y` passed the sanity tests in the last step
  - [x] [Kick off deploy](https://dev.azure.com/monacotools/Monaco/_build?definitionId=276) (Branch `release/x.y`, Deployment Target `prod`, needs peer approval)
- [x] [Publish @vscode/chat-lib](https://dev.azure.com/monacotools/Monaco/_build?definitionId=683) (Branch `release/x.y`, Release Version `auto`; the release pipeline job requires two approvals)
- [x] Publish socials (ping Cynthia)
- [x] [Publish @types/vscode](https://github.com/microsoft/vscode/wiki/Publish-vscode-types) if you find type diffs after running the steps
- [x] Create an official release
  - [x] Create a tag (make sure you pull the release branch first): `git tag <x.y.z>`
  - [x] Push the tag: `git push origin <x.y.z>`
  - [x] Create a GitHub release: [Open the GitHub tags](https://github.com/microsoft/vscode/tags), and click far right ... > Create Release. Use the version as title <x.y.z> and use the release link `https://code.visualstudio.com/updates/v<x_y>` for the description
- [x] Close milestone (**do not** delete it): https://github.com/microsoft/vscode/milestones
- [x] Move all remaining issues to "On Deck"
- [x] Ensure that the latest Insiders release from main has succeeded


---
# DOCUMENT_SOURCE: vscode_insiders::endgame-plan_351793
- **CANONICAL_URL**: https://github.com/microsoft/vscode/issues/351793
- **RAW_SOURCE_URL**: https://github.com/microsoft/vscode/issues/351793
- **SHA256_FINGERPRINT**: `95d1149af64a98ea65979881b493e356be2203d2857cdb3b30eff1e8665a4085`
- **LAST_VERIFIED_UTC**: 2026-12-10T02:40:38.318120+00:00
---

# VS Code Insiders Roadmap: 1.150.0 Endgame
- **Issue Number**: #351793
- **Category**: `endgame-plan`
- **State**: closed
- **Source Issue**: https://github.com/microsoft/vscode/issues/351793

[Endgame guide](https://github.com/microsoft/vscode-internalbacklog/blob/main/guidelines/endgame-guide.md)

# Before Monday 6AM Zurich time

`@team`:
- Update endgame availability
- Test plan items created
- Milestone only has TPIs. All other issues need to be closed
- All closed issues in milestone labeled `on-testplan`, `bug`, or `verification-needed`
- Verification steps added to `bug` and `verification-needed` issues

# Monday morning  (Zurich)

`@endgame-champ`:
- [x] Unpin the previous endgame plan from the [VS Code issue tracker](https://github.com/microsoft/vscode/issues)
- [x] Pin this endgame plan in the [VS Code issue tracker](https://github.com/microsoft/vscode/issues)
- [x] Assign TPIs
  - [x] Create TPI's for all verification needed bugs. Visit `Testing and Verification` on tools site, and generate groupings, then create TPIs. The TPI section below  will update with all of the generated items.
- [x] Pause automatic releases (this also ensures chat-pre-release isn't released) after 10am. ([Pipeline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=383))
- [x] Run the [Start Endgame](https://dev.azure.com/monacotools/Monaco/_build?definitionId=730) pipeline. It replaces the workflow below, which can no longer sign in to Azure. It pushes the version bump and endgame notebook branches but doesn't open their PRs: open them from the links it adds under this task, enable auto-merge, and get them approved.

  - Open these PRs, enable auto-merge, and get them reviewed and merged Monday morning so Insiders picks up the next milestone version:
    - [x] Version bump (`microsoft/vscode`): [open the PR](https://github.com/microsoft/vscode/compare/main...automation/bump-version-1.151.0?quick_pull=1&title=Bump%20version%20to%201.151.0&body=Automated%20version%20bump%20after%20release%20branch%20creation.%0A%0A1.150.0%20%E2%86%92%201.151.0%20(copilot%200.78.0%20%E2%86%92%200.79.0)%0A%0A**How%20this%20bump%20was%20generated%3A**%0A-%20The%20edits%20of%20%60scripts%2Fvscode-version-bump%2Fbump-version-fields.ts%60%20in%20microsoft%2Fvscode-engineering%2C%20which%20only%20change%20the%20version%20values%0A%0ATriggered%20by%20%5Bpipeline%20run%5D(https%3A%2F%2Fdev.azure.com%2Fmonacotools%2FMonaco%2F_build%2Fresults%3FbuildId%3D507473))
https://github.com/microsoft/vscode/pull/352402
    - [x] Endgame notebook milestone bump (`microsoft/vscode`): [open the PR](https://github.com/microsoft/vscode/compare/main...automation/update-endgame-notebooks-1.150?quick_pull=1&title=Update%20endgame%20notebook%20milestones%20to%201.150.0&body=Automated%20milestone%20update%20for%20endgame%20notebooks.%0A%0AUpdated%20milestone%20to%201.150.0%20in%3A%0A-%20%60.vscode%2Fnotebooks%2Fendgame.github-issues%60%0A-%20%60.vscode%2Fnotebooks%2Fmy-endgame.github-issues%60%0A%0ATriggered%20by%20%5Bpipeline%20run%5D(https%3A%2F%2Fdev.azure.com%2Fmonacotools%2FMonaco%2F_build%2Fresults%3FbuildId%3D507473))
https://github.com/microsoft/vscode/pull/352403

- [ ] ~~Run the [Start Endgame](https://github.com/microsoft/vscode-engineering/actions/workflows/start-endgame.yml) workflow~~
  - ~~If you need to run these steps manually, see the [Branching guide](https://github.com/microsoft/vscode-internalbacklog/blob/main/guidelines/endgame-guide.md#branching).~~
- [x] ~~In absence of the tech writer, follow the steps in the [website endgame issue](https://github.com/microsoft/vscode-website/wiki#performing-a-weekly-release)~~
@ntrogh confirmed to be owning this.

# Monday morning (Redmond and Zurich)

`@team`:
- [Test plan items](https://github.com/issues?q=org%3Amicrosoft%20milestone%3A%221.150.0%22%20is%3Aissue%20is%3Aopen%20label%3Atestplan-item). All TPIs must be finished by noon. This includes verification TPIs.
- Make sure your TPIs are being tested and ping folks if to confirm they will finish by noon.

# Monday afternoon (Redmond and Zurich)

`@team`:
- Fix essential issues. Default to pushing to next iteration
- Release notes

# Monday EOD Redmond time

`@team`:
- All issues including late fixes, are verified ([query](https://github.com/issues?q=org%3Amicrosoft+milestone%3A%221.150.0%22+is%3Aissue+is%3Aclosed+reason%3Acompleted++label%3Abug+-label%3Averified+-label%3Aon-testplan+-label%3A*duplicate+-label%3Aduplicate+-label%3Ainvalid+-label%3A*as-designed+-label%3Aerror-telemetry+-label%3Averification-steps-needed+-label%3Az-author-verified+-label%3Aunreleased+-label%3A*not-reproducible+-label%3A*out-of-scope+sort%3Aupdated-asc))
- Release notes written

`@endgame-champ`:
- [x] Build and release Insiders from `release/<x.y>` branch so we can finish verification. ([Pipeline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=111))
- [x] Build stable from `release/<x.y>` branch (do not release) so that the Zurich team would have a build to release given no candidates. ([Pipline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=111))

# Tuesday by noon CET

`@team`:
- Fix essential issues. Default to pushing to next iteration
- Release notes

`@endgame-champ`:
- [x] Generate "Thank you" section of the release notes in the `vnext` branch of the `vscode-docs` repo.
    - [x] [Acknowledge third-party pull requests](https://tools.code.visualstudio.com/acknowledgement) in release notes.
    - [x] Acknowledge [issue trackers](https://github.com/microsoft/vscode-internalbacklog/wiki/Community-Triage---Credits#community-triage---role-based) from the community (do the copy-paste variant) -
- [x] If this is not Patch Tuesday only:
  - [x] Build and release insiders from release/<x.y> (if there have been newer changes since last release)
  - [x] Build stable from release/<x.y> and release to MSFT folks
  - [x] Reenable automatic releases
    - A build is scheduled for 7:00 PM Zurich time (`19:00 GMT+2`); make sure automatic releases are reenabled before then so we get an Insiders build from `main` on Tuesday evening.

# Tuesday afternoon/Wednesday morning

- In extreme cases, accept candidate changes
    - [x] Build stable from `release/<x.y>`. Do *not* bump the VS Code version.
    - [x] Release stable to MSFT folks

# Wednesday
`@endgame-champ`:
- [x] Publish website so that in-product release notes are ready
- [x] Start Stable rollout to everyone (start percentage: `20%`, end time UTC: `6AM next Wednesday`)
- [x] Deploy vscode.dev
  - [x] Verify the [release candidate](https://dev.azure.com/monacotools/Monaco/_build?definitionId=276) `release/x.y` passed the sanity tests in the last step
  - [x] [Kick off deploy](https://dev.azure.com/monacotools/Monaco/_build?definitionId=276) (Branch `release/x.y`, Deployment Target `prod`, needs peer approval)
- [x] [Publish @vscode/chat-lib](https://dev.azure.com/monacotools/Monaco/_build?definitionId=683) (Branch `release/x.y`, Release Version `auto`; the release pipeline job requires two approvals)
- [x] Publish socials (ping Cynthia)
- [x] [Publish @types/vscode](https://github.com/microsoft/vscode/wiki/Publish-vscode-types) if you find type diffs after running the steps
- [x] Create an official release
  - [x] Create a tag (make sure you pull the release branch first): `git tag <x.y.z>`
  - [x] Push the tag: `git push origin <x.y.z>`
  - [x] Create a GitHub release: [Open the GitHub tags](https://github.com/microsoft/vscode/tags), and click far right ... > Create Release. Use the version as title <x.y.z> and use the release link `https://code.visualstudio.com/updates/v<x_y>` for the description
- [x] Close milestone (**do not** delete it): https://github.com/microsoft/vscode/milestones
- [x] Move all remaining issues to "On Deck"
- [x] Ensure that the latest Insiders release from main has succeeded


---
# DOCUMENT_SOURCE: vscode_insiders::endgame-plan_352793
- **CANONICAL_URL**: https://github.com/microsoft/vscode/issues/352793
- **RAW_SOURCE_URL**: https://github.com/microsoft/vscode/issues/352793
- **SHA256_FINGERPRINT**: `193a55e68b1ac0e9dfa6f3df4927e20edba1e8a5e8b35d843ce03f226315374d`
- **LAST_VERIFIED_UTC**: 2026-12-16T20:54:27.563877+00:00
---

# VS Code Insiders Roadmap: 1.151.0 Endgame
- **Issue Number**: #352793
- **Category**: `endgame-plan`
- **State**: closed
- **Source Issue**: https://github.com/microsoft/vscode/issues/352793

[Endgame guide](https://github.com/microsoft/vscode-internalbacklog/blob/main/guidelines/endgame-guide.md)

> [!IMPORTANT]
> **This endgame starts one day early.** It starts on **Friday, December 11** (Zurich morning) and the release goes out on **Tuesday, December 15**. Every section below is shifted one day earlier than the usual Monday-to-Wednesday schedule.

# Before Friday (Dec 11) 6AM Zurich time

`@team`:
- Update endgame availability
- Test plan items created
- Milestone only has TPIs. All other issues need to be closed
- All closed issues in milestone labeled `on-testplan`, `bug`, or `verification-needed`
- Verification steps added to `bug` and `verification-needed` issues

# Friday (Dec 11) morning (Zurich)

`@endgame-champ`:
- [x] Unpin the previous endgame plan from the [VS Code issue tracker](https://github.com/microsoft/vscode/issues)
- [x] Pin this endgame plan in the [VS Code issue tracker](https://github.com/microsoft/vscode/issues)
- [x] Assign TPIs
  - [x] Create TPI's for all verification needed bugs. Visit `Testing and Verification` on tools site, and generate groupings, then create TPIs. The TPI section below  will update with all of the generated items.
- [x] Pause automatic releases (this also ensures chat-pre-release isn't released) after 10am. ([Pipeline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=383))
- [x] Run the [Start Endgame](https://dev.azure.com/monacotools/Monaco/_build?definitionId=730) pipeline. It replaces the workflow below, which can no longer sign in to Azure. It pushes the version bump and endgame notebook branches but doesn't open their PRs: open them from the links it adds under this task, enable auto-merge, and get them approved.

  - Open these PRs, enable auto-merge, and get them reviewed and merged Monday morning so Insiders picks up the next milestone version:
    - [x] Version bump (`microsoft/vscode`): [open the PR](https://github.com/microsoft/vscode/compare/main...automation/bump-version-1.152.0?quick_pull=1&title=Bump%20version%20to%201.152.0&body=Automated%20version%20bump%20after%20release%20branch%20creation.%0A%0A1.151.0%20%E2%86%92%201.152.0%20(copilot%200.79.0%20%E2%86%92%200.80.0)%0A%0A**How%20this%20bump%20was%20generated%3A**%0A-%20The%20edits%20of%20%60scripts%2Fvscode-version-bump%2Fbump-version-fields.ts%60%20in%20microsoft%2Fvscode-engineering%2C%20which%20only%20change%20the%20version%20values%0A%0ATriggered%20by%20%5Bpipeline%20run%5D(https%3A%2F%2Fdev.azure.com%2Fmonacotools%2FMonaco%2F_build%2Fresults%3FbuildId%3D508675))
    - [x] Endgame notebook milestone bump (`microsoft/vscode`): [open the PR](https://github.com/microsoft/vscode/compare/main...automation/update-endgame-notebooks-1.151?quick_pull=1&title=Update%20endgame%20notebook%20milestones%20to%201.151.0&body=Automated%20milestone%20update%20for%20endgame%20notebooks.%0A%0AUpdated%20milestone%20to%201.151.0%20in%3A%0A-%20%60.vscode%2Fnotebooks%2Fendgame.github-issues%60%0A-%20%60.vscode%2Fnotebooks%2Fmy-endgame.github-issues%60%0A%0ATriggered%20by%20%5Bpipeline%20run%5D(https%3A%2F%2Fdev.azure.com%2Fmonacotools%2FMonaco%2F_build%2Fresults%3FbuildId%3D508675))

- [x] ~~Run the [Start Endgame](https://github.com/microsoft/vscode-engineering/actions/workflows/start-endgame.yml) workflow~~
  - ~~If you need to run these steps manually, see the [Branching guide](https://github.com/microsoft/vscode-internalbacklog/blob/main/guidelines/endgame-guide.md#branching).~~
- [x] ~~In absence of the tech writer, follow the steps in the [website endgame issue](https://github.com/microsoft/vscode-website/wiki#performing-a-weekly-release)~~ Confirmed with @ntrogh that he will be driving this.

# Friday (Dec 11) morning (Redmond and Zurich)

`@team`:
- [Test plan items](https://github.com/issues?q=org%3Amicrosoft%20milestone%3A%221.151.0%22%20is%3Aissue%20is%3Aopen%20label%3Atestplan-item). All TPIs must be finished by noon. This includes verification TPIs.
- Make sure your TPIs are being tested and ping folks if to confirm they will finish by noon.

# Friday (Dec 11) afternoon (Redmond and Zurich)

`@team`:
- Fix essential issues. Default to pushing to next iteration
- Release notes

# Friday (Dec 11) EOD Redmond time

`@team`:
- All issues including late fixes, are verified ([query](https://github.com/issues?q=org%3Amicrosoft+milestone%3A%221.151.0%22+is%3Aissue+is%3Aclosed+reason%3Acompleted++label%3Abug+-label%3Averified+-label%3Aon-testplan+-label%3A*duplicate+-label%3Aduplicate+-label%3Ainvalid+-label%3A*as-designed+-label%3Aerror-telemetry+-label%3Averification-steps-needed+-label%3Az-author-verified+-label%3Aunreleased+-label%3A*not-reproducible+-label%3A*out-of-scope+sort%3Aupdated-asc))
- Release notes written

`@endgame-champ`:
- [x] Build and release Insiders from `release/<x.y>` branch so we can finish verification. ([Pipeline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=111))
- [x] Build stable from `release/<x.y>` branch (do not release) so that the Zurich team would have a build to release given no candidates. ([Pipline Link](https://dev.azure.com/monacotools/Monaco/_build?definitionId=111))

# Monday (Dec 14) by noon CET

`@team`:
- Fix essential issues. Default to pushing to next iteration
- Release notes

`@endgame-champ`:
- [x] Generate "Thank you" section of the release notes in the `vnext` branch of the `vscode-docs` repo.
    - [x] [Acknowledge third-party pull requests](https://tools.code.visualstudio.com/acknowledgement) in release notes.
    - [x] Acknowledge [issue trackers](https://github.com/microsoft/vscode-internalbacklog/wiki/Community-Triage---Credits#community-triage---role-based) from the community (do the copy-paste variant) -
- [x] If this is not Patch Tuesday only:
  - [x] Build and release insiders from release/<x.y> (if there have been newer changes since last release)
  - [x] Build stable from release/<x.y> and release to MSFT folks
  - [x] Reenable automatic releases
    - A build is scheduled for 7:00 PM Zurich time (`19:00 GMT+2`); make sure automatic releases are reenabled before then so we get an Insiders build from `main` on Monday evening.

# Monday (Dec 14) afternoon/Tuesday (Dec 15) morning

- In extreme cases, accept candidate changes
    - [x] Build stable from `release/<x.y>`. Do *not* bump the VS Code version.
    - [x] Release stable to MSFT folks

# Tuesday (Dec 15)
`@endgame-champ`:
- [x] Publish website so that in-product release notes are ready
- [x] Start Stable rollout to everyone (start percentage: `20%`, end time UTC: `6AM next Tuesday`)
- [x] Deploy vscode.dev
  - [x] Verify the [release candidate](https://dev.azure.com/monacotools/Monaco/_build?definitionId=276) `release/x.y` passed the sanity tests in the last step
  - [x] [Kick off deploy](https://dev.azure.com/monacotools/Monaco/_build?definitionId=276) (Branch `release/x.y`, Deployment Target `prod`, needs peer approval)
- [x] [Publish @vscode/chat-lib](https://dev.azure.com/monacotools/Monaco/_build?definitionId=683) (Branch `release/x.y`, Release Version `auto`; the release pipeline job requires two approvals)
- [x] Publish socials (ping Cynthia)
- [x] [Publish @types/vscode](https://github.com/microsoft/vscode/wiki/Publish-vscode-types) if you find type diffs after running the steps
- [x] Create an official release
  - [x] Create a tag (make sure you pull the release branch first): `git tag <x.y.z>`
  - [x] Push the tag: `git push origin <x.y.z>`
  - [x] Create a GitHub release: [Open the GitHub tags](https://github.com/microsoft/vscode/tags), and click far right ... > Create Release. Use the version as title <x.y.z> and use the release link `https://code.visualstudio.com/updates/v<x_y>` for the description
- [x] Close milestone (**do not** delete it): https://github.com/microsoft/vscode/milestones
- [x] Move all remaining issues to "On Deck"
- [x] Ensure that the latest Insiders release from main has succeeded


---
# DOCUMENT_SOURCE: vscode_insiders::endgame-plan_354307
- **CANONICAL_URL**: https://github.com/microsoft/vscode/issues/354307
- **RAW_SOURCE_URL**: https://github.com/microsoft/vscode/issues/354307
- **SHA256_FINGERPRINT**: `f4f46461f87f411f1f16e1e2ed4ea3f6dc70fc36e4e358bf3687e197f4492f13`
- **LAST_VERIFIED_UTC**: 2026-12-19T16:45:11.748132+00:00
---

# VS Code Insiders Roadmap: 1.151.1 Endgame
- **Issue Number**: #354307
- **Category**: `endgame-plan`
- **State**: closed
- **Source Issue**: https://github.com/microsoft/vscode/issues/354307

Security recovery: 1.151.1 ships a patched Electron. There are no candidate issues, and the fix is desktop only.

- [x] Create a milestone `1.151.1` **@bhavyaus**
- [x] Bump the version to `1.151.1` (#354306). `pnpm-lock.yaml` doesn't record the version, so no lockfile changes are expected. **@bhavyaus**
- [x] Build and release `insiders` from `main`
- [x] Check https://github.com/microsoft/vscode/compare/release/1.151 to ensure no other commits have been made in the release branch **@bhavyaus**
- [x] Build `stable` for all platforms from `release/1.151` **@bhavyaus**
- [x] Release `stable` to Microsoft internal and smoke test it (About shows `1.151.1`) **@bhavyaus**
- [x] Update the release notes @ntrogh
- [x] Publish website @ntrogh
- [x] Publish stable build: supersede the 1.151.0 rollout with 1.151.1 **@bhavyaus**
- [x] Create an official release **@bhavyaus**
  - [x] Create a tag (make sure you pull the release branch first): `git tag 1.151.1 release/1.151`
  - [x] Push the tag: `git push origin 1.151.1`
  - [x] Create a GitHub release: [Open the GitHub tags](https://github.com/microsoft/vscode/tags), and click far right `... > Create Release`. Use the correct title and description from our release notes. [Example](https://github.com/microsoft/vscode/releases/tag/1.81.1)
- [x] Close the milestone on [GitHub](https://github.com/microsoft/vscode/milestones) **@bhavyaus**


---
# DOCUMENT_SOURCE: vscode_insiders::iteration-plan_271045
- **CANONICAL_URL**: https://github.com/microsoft/vscode/issues/271045
- **RAW_SOURCE_URL**: https://github.com/microsoft/vscode/issues/271045
- **SHA256_FINGERPRINT**: `c052b7684ca85ac366b4fd1620f565afa70efe0494eeed1a9cac40f9efc62120`
- **LAST_VERIFIED_UTC**: 2026-11-03T19:17:08.634501+00:00
---

# VS Code Insiders Roadmap: Iteration Plan for October 2025
- **Issue Number**: #271045
- **Category**: `iteration-plan`
- **State**: closed
- **Source Issue**: https://github.com/microsoft/vscode/issues/271045

This plan captures our work in **October 2025**. This is a 5-week iteration. We will ship in **early November**.

## Endgame
- **November 4, 2025**: Endgame begins
- **November 7, 2025**: Endgame done

The endgame details for this iteration are tracked [here](https://github.com/microsoft/vscode/issues?q=is%3Aissue+label%3Aendgame-plan+milestone%3A%22October+2025%22).

## Plan Items

Below is a summary of the top level plan items.

Legend of annotations:

| Mark                 | Description                                       |
| -------------------- | ------------------------------------------------- |
| :runner:             | work in progress                                  |
| :hand:               | blocked task                                      |
| :muscle:             | stretch goal for this iteration                   |
| :red_circle:         | missing issue reference                           |
| :large_blue_circle:  | more investigation required to remove uncertainty |
| :black_circle:       | under discussion within the team                  |
| :black_large_square: | a large work item, larger than one iteration      |

### Accessibility
- [x] Accessibility issues, see [query](https://github.com/microsoft/vscode/issues?q=is%3Aopen+is%3Aissue+label%3Aaccessibility+milestone%3A%22October+2025%22) @meganrogge @anthonykim1 **team**

### Workbench
- [x] Support JSON file as a policy backend on Linux [vscode#148945](https://github.com/microsoft/vscode/issues/148945) @pwang347 @joshspicer

### Code Editor
- [x] Allow using LSP in the Monaco Editor [vscode#262872](https://github.com/microsoft/vscode/issues/262872) @hediet

### Notebook Editor / Jupyter Notebooks
- [x] Support next/previous find matches (F3) in notebook [vscode#235762](https://github.com/microsoft/vscode/issues/235762) @dineshc-msft
- [ ] :runner: Inline Chat V2 for notebooks improvement [vscode#259903](https://github.com/microsoft/vscode/issues/259903) @amunger

### Source Control
- [x] SCM: Support single repositories only [vscode#245346](https://github.com/microsoft/vscode/issues/245346) @lszomoru
- [x] SCM: Improve Repositories view [vscode#271097](https://github.com/microsoft/vscode/issues/271097) @lszomoru
- [x] Git: Support deep link to continue working on PR in VS Code [vscode#271101](https://github.com/microsoft/vscode/issues/271101) @alexr00

### Settings
- [x] Configuration: Advanced settings support [vscode#270142](https://github.com/microsoft/vscode/issues/270142) @sandy081

### Languages
#### Python
- [ ] :runner: Roll out Python Environments Extension as bundled by default with the Python Extension [vscode-python-environments#190](https://github.com/microsoft/vscode-python-environments/issues/190) @eleanorjboyd
    - [ ] :runner: Add Support for Python Environments Extension API in the Python Debugger [vscode-python-debugger#835](https://github.com/microsoft/vscode-python-debugger/issues/835) @eleanorjboyd
    - [ ] :hand: :runner: Create setting to toggle using `uv` for venvs and support new `uv` specific environment tag from PET [vscode-python-environments#938](https://github.com/microsoft/vscode-python-environments/issues/938) @eleanorjboyd

### Terminal
- [x] Ship shell-agnostic terminal intellisense by default in stable [vscode#226562](https://github.com/microsoft/vscode/issues/226562) @meganrogge @Tyriar
- [x] Take ownership of terminal-links, terminal-find, terminal-layout, terminal-sticky-scroll, terminal-local-echo, terminal-external [vscode#261683](https://github.com/microsoft/vscode/issues/261683) @anthonykim1
    - [x] Exiting out of alt buffer brings the scroll to the top [vscode#224750](https://github.com/microsoft/vscode/issues/224750) @anthonykim1
    - [x] Unify timeout setting under `terminal.integrated.shellIntegration` to use in runCommand [vscode#270813](https://github.com/microsoft/vscode/issues/270813) @anthonykim1
- [ ] :runner: Ramp up on terminal-process @anthonykim1
    - [ ] :runner: Investigate issues integrating conpty on Windows 25H2 [vscode#243584](https://github.com/microsoft/vscode/issues/243584), [vscode#241978](https://github.com/microsoft/vscode/issues/241978) [vscode#274372](https://github.com/microsoft/vscode/issues/274372) @anthonykim1 @Tyriar
    - [ ] :hand: :runner: Investigate issues around cwd and remotes https://github.com/microsoft/vscode/issues/272892 @anthonykim1 @Tyriar

### API
- [ ] :runner: API proposals: [query](https://github.com/microsoft/vscode/issues?q=is%3Aissue+is%3Aopen+milestone%3A%22October+2025%22+label%3A%22api-proposal%22) @mjbvz @alexr00
- [ ] :runner: API finalization: [query](https://github.com/microsoft/vscode/issues?q=is%3Aissue+is%3Aopen+milestone%3A%22October+2025%22+label%3A%22api-finalization%22) @mjbvz @alexr00

### AI
#### Chat
- [ ] :runner: Support for CoT tokens [vscode#257104](https://github.com/microsoft/vscode/issues/257104) @justschen @karthiknadig @jo-oikawa
- [ ] :runner: Review and address Chat UX feedback from social channels [vscode#26703](https://github.com/microsoft/vscode/issues/260703) @justschen @jo-oikawa @bpasero @isidorn
- [x] Improvements to Auto model selection [vscode#265906](https://github.com/microsoft/vscode/issues/265906) @lramos15
- [x] Model picker models should be cached for reload [vscode#268856](https://github.com/microsoft/vscode/issues/268856) @lramos15
- [ ] :runner: Improve chat empty state with context clearing and active tasks [vscode#270465](https://github.com/microsoft/vscode/issues/270465) @eli-w-king @isidorn @bpasero
- [x] Add context menus for welcome prompts [vscode#266374](https://github.com/microsoft/vscode/issues/266374) @benvillalobos @eli-w-king @eleanorjboyd
- [ ] :runner: Chat: Support contributable chat context resources [vscode#271104](https://github.com/microsoft/vscode/issues/271104) @alexr00
- [ ] :runner: Chat: Improve model management UI [vscode#270143](https://github.com/microsoft/vscode/issues/270143) @sandy081

#### MCP
- [x] Support Client Id Metadata Document auth flow [vscode#270811](https://github.com/microsoft/vscode/issues/270811) @TylerLeonhardt
- [x] Support MCP registry endpoint as org-policy to allow-list MCP [vscode#272247](https://github.com/microsoft/vscode/issues/272247) @sandy081

#### Prompt, Instruction and Mode Files
- [x] Identify and close gaps needed to implement multi-step modes such as TDD [vscode#261542](https://github.com/microsoft/vscode/issues/261542) @digitarald @aeschli @roblourens @jo-oikawa
  - [x] Chat modes can define handoffs to the next mode/prompt [vscode#272211](https://github.com/microsoft/vscode/issues/272211) @digitarald @aeschli @bhavyaus
  - [x] Enable `runSubagent` tool for spawning isolated agent loops by default [vscode#270841](https://github.com/microsoft/vscode/issues/270841) @digitarald @roblourens
  - [x] Built-in Plan Mode [vscode#272211](https://github.com/microsoft/vscode/issues/272211) @digitarald
- [x] Improve `/save` for reusable prompts [vscode#262163](https://github.com/microsoft/vscode/issues/262163) @aeschli

#### Inline Chat
- None.

#### Tools and tools management
- [x] Improve pre-selection of tools [vscode#263272](https://github.com/microsoft/vscode/issues/263272) @connor4312 @yufanhuang-ms
- [x] Improve editing model to correctly reflect file renames [vscode#263275](https://github.com/microsoft/vscode/issues/263275) @connor4312
- [x] Support post-tool call approvals for inspecting incoming context [vscode#270618](https://github.com/microsoft/vscode/issues/270618) @connor4312

#### Terminal/task tools
- [x] Implement tree sitter-based parser for terminal auto approve [vscode#261794](https://github.com/microsoft/vscode/issues/261794) @Tyriar
- [x] Shell-specific instructions [vscode#262386](https://github.com/microsoft/vscode/issues/262386) @Tyriar
- [x] Fix terminal tool hanging when zsh+powerlevel10k is used [vscode#271897](https://github.com/microsoft/vscode/issues/271897) @Tyriar
- [x] Redirection file write detection [vscode#272984](https://github.com/microsoft/vscode/issues/272984) @Tyriar
- [x] Run in terminal: Show terminal inline inside the chat view [vscode#257468](https://github.com/microsoft/vscode/issues/257468) @meganrogge

#### NES / Completions
- [x] Offer completions from the chat extension [vscode#272672](https://github.com/microsoft/vscode/issues/272672) @benibenj @alexdima @dbaeumer @chrmarti
- [x] Trigger NES when switching files [vscode#268115](https://github.com/microsoft/vscode/issues/268115) @ulugbekna
- [x] Explore offering next cursor location predictions [vscode#271269](https://github.com/microsoft/vscode-internalbacklog/issues/6698) @ulugbekna
- [ ] :runner: Explore UX for next cursor location or cross-file next edits [vscode#271133](https://github.com/microsoft/vscode/issues/271133) @benibenj @hediet @mrleemurray
- [x] Create an npm package which contains NES as a library [vscode-copilot-chat#216](https://github.com/microsoft/vscode-copilot-chat/pull/216) @chrmarti
- [ ] :runner: Explore Optimistic Next Edit Suggestions [vscode-copilot-chat#222](https://github.com/microsoft/vscode-copilot-chat/pull/222) @chrmarti
- [ ] :runner: Revive TypeScript context provider experiment [vscode#255373](https://github.com/microsoft/vscode-internalbacklog/issues/10579) @dbaeumer

#### Integrations
- [ ] :runner: Improve GH Coding Agent (aka Padawan) integration [vscode#270856](https://github.com/microsoft/vscode/issues/270856) @osortega @rebornix
- [ ] :runner: Integrate GH Copilot CLI [vscode#270852](https://github.com/microsoft/vscode/issues/270852) @rebornix @DonJayamanne
- [x] Support Agent/Mode/Model picker for new session creation [vscode#270855](https://github.com/microsoft/vscode/issues/270855) @joshspicer
- [ ] :runner: Chat Sessions: Support single view [vscode#270945](https://github.com/microsoft/vscode/issues/270945) @bpasero @osortega
- [ ] :runner: Chat session provider/editor api [vscode#256396](https://github.com/microsoft/vscode/pull/256396) @mjbvz @roblourens

### Electron
- [ ] :runner: Support a better Windows update flow [vscode#249239](https://github.com/microsoft/vscode/issues/249239) @deepak1556
- [x] Deprecate macOS 11.0 [vscode#268375](https://github.com/microsoft/vscode/issues/268375) @deepak1556

### Engineering
- [ ] :runner: Engineering: Restructure project npm dependencies [vscode#252171](https://github.com/microsoft/vscode/issues/252171) @deepak1556
- [ ] :runner: Engineering: ESM restore support for ASAR [vscode#228064](https://github.com/microsoft/vscode/issues/228064) @deepak1556
- [ ] :runner: Explore leveraging Playwright MCP to "record a demo" as part of pull request review [vscode#272529](https://github.com/microsoft/vscode/issues/272529) @TylerLeonhardt

### Documentation
- [x] Add support info to Copilot docs [vscode-docs#895](https://github.com/microsoft/vscode-docs/issues/8953) @ntrogh
- [x] Consolidate built-in chat modes content (agent/edit/ask) [vscode-docs#8952](https://github.com/microsoft/vscode-docs/issues/8952) @ntrogh
- [ ] :runner: Test-driven development user guide [vscode-docs#8951](https://github.com/microsoft/vscode-docs/issues/8951) @ntrogh @digitarald
- [ ] :muscle: Working with large codebases user guide [vscode-docs#8932](https://github.com/microsoft/vscode-docs/pull/8932) @digitarald @ntrogh
- [ ] :muscle: Refresh Source Control overview [vscode-docs#8964](https://github.com/microsoft/vscode-docs/issues/8964) @ntrogh

### Website
- None

---
### Deferred
- [ ] Update Profiles UI to include AI features [vscode#270130](https://github.com/microsoft/vscode/issues/270130) @sandy081 @eli-w-king
- [ ] Support MCP metadata verion updates [vscode#271137](https://github.com/microsoft/vscode/issues/271137) @sandy081
- [ ] Link MCP servers with Marketplace extensions [vscode#271138](https://github.com/microsoft/vscode/issues/271138) @sandy081
- [ ] :red_circle: Unify the intent prompts by reusing the edit mode @jrieken
- [ ] Explore task-oriented workflow for chat/agent sessions [vscode-pr#8076](https://github.com/microsoft/vscode-pull-request-github/issues/8076) @mjbvz
- [ ] :runner: Allow configuring font family, font size and line height via syntactic tokens [vscode#263545](https://github.com/microsoft/vscode/issues/263545) @aiday-mar
- [ ] :hand: Support to approve agent mode confirmations from desktop notifications [vscode#251621](https://github.com/microsoft/vscode/issues/251621) @bpasero
- [ ] :hand: Remove all hard-coded styles with variables [vscode#248725](https://github.com/microsoft/vscode/issues/248725) @mrleemurray
- [ ] Improve rendering of prompt file usage in Chat [vscode#253014](https://github.com/microsoft/vscode/issues/253014) @aeschli @justschen
- [ ] Support Copilot Chat in web [vscode#245860](https://github.com/microsoft/vscode/issues/245860) @bpasero
- [ ] :muscle: Explore anchored quick widget for mouse interactions to attach context [vscode#238095](https://github.com/microsoft/vscode/issues/238095) @TylerLeonhardt
- [ ] Suggest to user to move app to `/Applications` on startup [vscode#213909](https://github.com/microsoft/vscode/issues/213909) @deepak1556
- [ ] :muscle: Opt-in to LLM-based approval [vscode#253267](https://github.com/microsoft/vscode/issues/253267) @Tyriar
- [ ] :muscle: Explore offering inline completions in the chat input box [vscode#255818](https://github.com/microsoft/vscode/issues/255818) @aiday-mar
- [ ] :muscle: Explore rendering unaccepted files in SCM [vscode#254456](https://github.com/microsoft/vscode/issues/254456 ) @aiday-mar @lszomoru
- [ ] STest cache explorer [vscode#255803](https://github.com/microsoft/vscode/issues/255803) @joaomoreno
- [ ] Explore moving notebook tools into core [vscode#260234](https://github.com/microsoft/vscode/issues/260234) @DonJayamanne @amunger
- [ ] :muscle: Improve width of ToC, and overall the width of a docs page that's available [vscode-docs#8485](https://github.com/microsoft/vscode-docs/issues/8485) @hawkticehurst
- [ ] Explore Builtin create pull request tool / integration in Copilot Chat [vscode#255387](https://github.com/microsoft/vscode/issues/255387) @alexr00
- [ ] :muscle: Support generating `copilot-setup-steps.yml` [vscode#260225](https://github.com/microsoft/vscode/issues/260225) @osortega
- [ ] :runner: Terminal tool UX refresh [vscode#257468](https://github.com/microsoft/vscode/issues/257468) @Tyriar @jo-oikawa
- [ ] Improve how the terminal tool deals with multiple terminals [vscode#253263](https://github.com/microsoft/vscode/issues/257468) @Tyriar
- [ ] :muscle: Re-routing of calls to terminal tool to appropriate native tools [vscode#253884](https://github.com/microsoft/vscode/issues/253884) @Tyriar
- [ ] Explore layouts for Chat session + Multi File Diff [vscode#260226](https://github.com/microsoft/vscode/issues/260226) @joshspicer
- [ ] Build "Diagnose with AI" flow for Python Environment Extension [vscode-python-environments#592](https://github.com/microsoft/vscode-python-environments/issues/592) @eleanorjboyd
- [ ] :runner: Support Mermaid diagram rendering in Chat [vscode-copilot-release#7440](https://github.com/microsoft/vscode-copilot-release/issues/7440) @mjbvz


---
# DOCUMENT_SOURCE: vscode_insiders::iteration-plan_277757
- **CANONICAL_URL**: https://github.com/microsoft/vscode/issues/277757
- **RAW_SOURCE_URL**: https://github.com/microsoft/vscode/issues/277757
- **SHA256_FINGERPRINT**: `01f228c810b1f6d4b96e10c1ef718c4f1d648e9de012ba05213e3d122b0e962e`
- **LAST_VERIFIED_UTC**: 2026-11-03T19:17:08.633751+00:00
---

# VS Code Insiders Roadmap: Iteration Plan for November 2025
- **Issue Number**: #277757
- **Category**: `iteration-plan`
- **State**: closed
- **Source Issue**: https://github.com/microsoft/vscode/issues/277757

This plan captures our work in **November 2025**. This is a 4-week iteration. We will ship in **early December**.

## Endgame
- **December 1, 2025**: Endgame begins
- **December 5, 2025**: Endgame done

The endgame details for this iteration are tracked [here](https://github.com/microsoft/vscode/issues?q=is%3Aissue+label%3Aendgame-plan+milestone%3A%22November+2025%22).

## Plan Items

Below is a summary of the top level plan items.

Legend of annotations:

| Mark                 | Description                                       |
| -------------------- | ------------------------------------------------- |
| :runner:             | work in progress                                  |
| :hand:               | blocked task                                      |
| :muscle:             | stretch goal for this iteration                   |
| :red_circle:         | missing issue reference                           |
| :large_blue_circle:  | more investigation required to remove uncertainty |
| :black_circle:       | under discussion within the team                  |
| :black_large_square: | a large work item, larger than one iteration      |

### Accessibility
- [x] Accessibility issues, see [query](https://github.com/microsoft/vscode/issues?q=is%3Aopen+is%3Aissue+label%3Aaccessibility+milestone%3A%22November+2025%22) @meganrogge **team**

### Workbench
- [ ] :runner: Glob matching should be case insensitive [vscode#10633](https://github.com/microsoft/vscode/issues/10633) @dmitrivMS
- [ ] :runner: Investigate improvements for simple browser [vscode#277298](https://github.com/microsoft/vscode/issues/277298) @kycutler @jruales
- [ ] :runner: Support in-context Quick Pick interactions [vscode#238095](https://github.com/microsoft/vscode/issues/238095) @lszomoru @joaomoreno

### Code Editor
- [ ] :runner: Allow configuring font family, font size and line height via syntactic tokens [vscode#263545](https://github.com/microsoft/vscode/issues/263545) @aiday-mar

### Languages
#### Python
- [ ] :runner: Roll out Python Environments Extension as bundled by default with the Python Extension [vscode-python-environments#190](https://github.com/microsoft/vscode-python-environments/issues/190) @eleanorjboyd
    - [x] Create setting to toggle using `uv` for venvs and support new `uv` specific environment tag from PET [vscode-python-environments#938](https://github.com/microsoft/vscode-python-environments/issues/938) @eleanorjboyd

### Terminal
- [ ] :runner: Ramp up on terminal-process @anthonykim1
    - [ ] :hand: :runner: Investigate issues integrating conpty on Windows 25H2 [vscode#243584](https://github.com/microsoft/vscode/issues/243584), [vscode#241978](https://github.com/microsoft/vscode/issues/241978) [vscode#274372](https://github.com/microsoft/vscode/issues/274372) @anthonykim1 @Tyriar
    - [ ] :runner: Investigate issues around cwd and remotes [vscode#272892](https://github.com/microsoft/vscode/issues/272892) @anthonykim1 @Tyriar
- [x] Bugs in terminal links: [query](https://github.com/microsoft/vscode/issues?q=is%3Aissue%20state%3Aopen%20assignee%3Aanthonykim1%20milestone%3A%22November%202025%22%20label%3Aterminal-links) @anthonykim1

### API
- [x] API proposals: [query](https://github.com/microsoft/vscode/issues?q=is%3Aissue+is%3Aopen+milestone%3A%22November+2025%22+label%3A%22api-proposal%22) @mjbvz @alexr00
- [x] API finalization: [query](https://github.com/microsoft/vscode/issues?q=is%3Aissue+is%3Aopen+milestone%3A%22November+2025%22+label%3A%22api-finalization%22) @mjbvz @alexr00

### AI
#### Chat
- [ ] :runner: Chat: Support contributable chat context resources [vscode#271104](https://github.com/microsoft/vscode/issues/271104) @alexr00
- [ ] :runner: Chat: Improve model management UI [vscode#270143](https://github.com/microsoft/vscode/issues/270143) @sandy081
- [x] Linkification improvements: improve file path links with precise line anchors [vscode#276767](https://github.com/microsoft/vscode/issues/276767) @vijayupadya
- [x] Redesign prompt area responsive layout to reduce clutter [vscode#272502](https://github.com/microsoft/vscode/issues/272502) @unthinkmedia
- [ ] :runner: Polish thinking token rendering [vscode#257104](https://github.com/microsoft/vscode/issues/257104) @justschen @karthiknadig @jo-oikawa
- [ ] :runner: Explore minimal presentation of tools [vscode#273444](https://github.com/microsoft/vscode/issues/273444) @jo-oikawa @tyriar @meganrogge @justschen
- [x] Support Entra to authenticate to Azure models [vscode#270234](https://github.com/microsoft/vscode/issues/270234) @eleanorjboyd
- [x] Improve life cycle management [vscode#277318](https://github.com/microsoft/vscode/issues/277318) @roblourens @connor4312
- [ ] :runner: Show terminal inside chat view [vscode#257468](https://github.com/microsoft/vscode/issues/257468) @meganrogge
- [ ] :muscle: Revisit terminal tool running background terminals UX [vscode#274550](https://github.com/microsoft/vscode/issues/274550) @Tyriar

#### MCP
- [x] Adding directory support for MCP resources [vscode#262368](https://github.com/microsoft/vscode/issues/262368) @dileepyavan
- [x] Enable support for Http/Https based MCP resources [vscode#259253](https://github.com/microsoft/vscode/issues/259253) @dileepyavan

#### Prompt, Instruction and Mode Files
- [x] Align tool names with GitHub custom agents [vscode#272734](https://github.com/microsoft/vscode/issues/272734) @pwang347 @aeschli
- [x] Adopt GitHub API to discover Enterprise/Organization custom agent modes [vscode#274341](https://github.com/microsoft/vscode/issues/274341) @pwang347 @aeschli
- [ ] :hand: Support GitHub's organization custom instructions [vscode#276636](https://github.com/microsoft/vscode/issues/276636) @pwang347 @aeschli
- [x] ⁠Explore support for infer property [vscode#277431](https://github.com/microsoft/vscode/issues/277431) @aeschli @pwang347
- [ ] :muscle: Investigate for code-execution (see Claude skills) [vscode#277433](https://github.com/microsoft/vscode/issues/277433) @aeschli @pwang347

#### Inline Chat
- [ ] :runner: Inline Chat V2 for notebooks improvement [vscode#259903](https://github.com/microsoft/vscode/issues/259903) @amunger
- [ ] :runner: Allow connecting the new UI with the older backend [vscode#278054](https://github.com/microsoft/vscode/issues/278054) @jrieken
- [ ] :runner: Improve inline chat editing [vscode#278057](https://github.com/microsoft/vscode/issues/278057) @jrieken

#### NES / Completions
- [x] NES at distance in the same file [vscode#277816](https://github.com/microsoft/vscode/issues/277816) @benibenj @hediet @mrleemurray
- [x] Explore rendering cross-file next edits [vscode#271133](https://github.com/microsoft/vscode/issues/271133) @benibenj @hediet @mrleemurray
- [x] Render NES / Completions model information in the status bar [vscode#277826](https://github.com/microsoft/vscode/issues/277826) @hediet
- [x] Explore invoking semantic rename with NES [vscode#277818](https://github.com/microsoft/vscode/issues/277818) @dbaeumer
- [x] Revive TypeScript context provider experiment [vscode#255373](https://github.com/microsoft/vscode-internalbacklog/issues/10579) @dbaeumer
- [x] Include diagnostics in NES prompts [vscode#277809](https://github.com/microsoft/vscode/issues/277809) @benibenj @ulugbekna
- [x] Register a single `InlineCompletionItemProvider` [vscode#277831](https://github.com/microsoft/vscode/issues/277831) @hediet @benibenj @chrmarti
- [ ] :muscle: Allow running simulation tests that include the completions model [vscode#280344](https://github.com/microsoft/vscode/issues/280344) @ulugbekna @benibenj

#### Agents
- [x] Chat Sessions: Support single view [vscode#270945](https://github.com/microsoft/vscode/issues/270945) @bpasero @osortega @eli-w-king
- [x] Agent Sessions UX/UI Improvements [vscode#277524](https://github.com/microsoft/vscode/issues/277524) @eli-w-king @bpasero @jo-oikawa @mrleemurray @hawkticehurst
- [x] Improve delegation between foreground/background/cloud agents [vscode#277313](https://github.com/microsoft/vscode/issues/277313) @joshspicer
- [x] Delegating plan mode to background [vscode#278484](https://github.com/microsoft/vscode/issues/278484#issuecomment-3560845119) @joshspicer @unthinkmedia
- [ ] :runner: GH Coding Agent (aka Padawan) integration improvements [vscode#278921](https://github.com/microsoft/vscode/issues/278921) @osortega
- [x] GH Copilot CLI sdk upgrade and improvements [vscode#277312](https://github.com/microsoft/vscode/issues/277312) @DonJayamanne @rebornix
- [x] Support running CLI agent sessions in background [vscode#278922](https://github.com/microsoft/vscode/issues/278922) @DonJayamanne @osortega
- [x] Chat session provider/editor api [vscode#256396](https://github.com/microsoft/vscode/pull/256396) @mjbvz @roblourens
- [ ] :runner: Sandboxing terminal while running commands through agent [vscode#277286](https://github.com/microsoft/vscode/issues/277286) @dileepyavan
- [x] Explore git worktree support for agents [vscode#268219](https://github.com/microsoft/vscode/issues/268219) @lszomoru

#### Code Review
- [x] Investigate why local copilot code review is slow [vscode#276974](https://github.com/microsoft/vscode/issues/276974) @benvillalobos

### Electron
- [x] Support a better Windows update flow [vscode#249239](https://github.com/microsoft/vscode/issues/249239) @deepak1556

### Engineering
- [ ] :runner: Engineering: ESM restore support for ASAR [vscode#228064](https://github.com/microsoft/vscode/issues/228064) @deepak1556
- [x] Explore leveraging Playwright MCP to "record a demo" as part of pull request review [vscode#272529](https://github.com/microsoft/vscode/issues/272529) @TylerLeonhardt

### Documentation
- [ ] :runner: Test-driven development user guide [vscode-docs#8951](https://github.com/microsoft/vscode-docs/issues/8951) @ntrogh @digitarald
- [ ] :muscle: Working with large codebases user guide [vscode-docs#8932](https://github.com/microsoft/vscode-docs/pull/8932) @digitarald @ntrogh
- [x] Refresh Source Control overview [vscode-docs#8964](https://github.com/microsoft/vscode-docs/issues/8964) @ntrogh
- [x] Investigate automatically generating Insiders release notes using AI based on PRs [vscode-docs#9071](https://github.com/microsoft/vscode-docs/issues/9071) @ntrogh

---
### Deferred
- [ ] Link MCP servers with Marketplace extensions [vscode#271138](https://github.com/microsoft/vscode/issues/271138) @sandy081
- [ ] Improve open editor handoff for Plan agent [vscode#277432](https://github.com/microsoft/vscode/issues/277432) @aeschli @pwang347
- [ ] Improve the speed for import NES suggestions [vscode#277811](https://github.com/microsoft/vscode/issues/277811) @benibenj @dbaeumer
- [ ] Port the Completions model prompt to use `@vscode/prompt-tsx` [vscode#277829](https://github.com/microsoft/vscode/issues/277829) @dbaeumer
- [ ] Adopt `ICompletionsFetchService` for completions [vscode#277830](https://github.com/microsoft/vscode/issues/277830) @chrmarti @ulugbekna
- [ ] Explore task-oriented workflow for chat/agent sessions [vscode-pr#8076](https://github.com/microsoft/vscode-pull-request-github/issues/8076) @mjbvz
- [ ] Upgrade tree sitter wasm to latest tree sitter version [vscode#274547](https://github.com/microsoft/vscode/issues/274547) @alexr00
- [ ] Explore layouts for Chat session + Multi File Diff [vscode#260226](https://github.com/microsoft/vscode/issues/260226) @joshspicer
- [ ] Update Profiles UI to include AI features [vscode#270130](https://github.com/microsoft/vscode/issues/270130) @eli-w-king
- [ ] :runner: Explore Optimistic Next Edit Suggestions [vscode-copilot-chat#222](https://github.com/microsoft/vscode-copilot-chat/pull/222) @chrmarti


---
# DOCUMENT_SOURCE: vscode_insiders::iteration-plan_284547
- **CANONICAL_URL**: https://github.com/microsoft/vscode/issues/284547
- **RAW_SOURCE_URL**: https://github.com/microsoft/vscode/issues/284547
- **SHA256_FINGERPRINT**: `d51977322fde3358c921842fce157c2c4c60d192a29cda289769c9afa565a792`
- **LAST_VERIFIED_UTC**: 2026-10-21T19:55:00.162395+00:00
---

# VS Code Insiders Roadmap: Release Schedule 12/19/2025 - 01/05/2026
- **Issue Number**: #284547
- **Category**: `iteration-plan`
- **State**: closed
- **Source Issue**: https://github.com/microsoft/vscode/issues/284547

Thank you for a great 2025!

We don't plan to release Insider or Stable builds between December 19, 2025  and January 5, 2026. We will monitor incoming issues and reconsider if needed.


---
# DOCUMENT_SOURCE: vscode_insiders::iteration-plan_286040
- **CANONICAL_URL**: https://github.com/microsoft/vscode/issues/286040
- **RAW_SOURCE_URL**: https://github.com/microsoft/vscode/issues/286040
- **SHA256_FINGERPRINT**: `0a18aeb6ef4e5740b1fd3a103b9c86e50866c9aa48589dd496d35d9de56550d9`
- **LAST_VERIFIED_UTC**: 2026-10-21T19:55:00.162395+00:00
---

# VS Code Insiders Roadmap: Iteration Plan for January 2026
- **Issue Number**: #286040
- **Category**: `iteration-plan`
- **State**: closed
- **Source Issue**: https://github.com/microsoft/vscode/issues/286040

This plan captures our work in **January 2026**. This is a 4-week iteration. We will ship in **early February**.

## Endgame
- **January 26, 2026**: Endgame begins
- **January 30, 2026**: Endgame done

The endgame details for this iteration are tracked [here](https://github.com/microsoft/vscode/issues?q=is%3Aissue+label%3Aendgame-plan+milestone%3A%22January+2026%22).

## Plan Items

Below is a summary of the top level plan items.

Legend of annotations:

| Mark                 | Description                                       |
| -------------------- | ------------------------------------------------- |
| :runner:             | work in progress                                  |
| :hand:               | blocked task                                      |
| :muscle:             | stretch goal for this iteration                   |
| :red_circle:         | missing issue reference                           |
| :large_blue_circle:  | more investigation required to remove uncertainty |
| :black_circle:       | under discussion within the team                  |
| :black_large_square: | a large work item, larger than one iteration      |

### Accessibility
- [x] Accessibility issues, see [query](https://github.com/microsoft/vscode/issues?q=is%3Aopen+is%3Aissue+label%3Aaccessibility+milestone%3A%22January+2026%22) @meganrogge **team**

### Workbench
- [x] Glob matching should be case insensitive [vscode#10633](https://github.com/microsoft/vscode/issues/10633) @dmitrivMS
- [x] Investigate improvements for Simple Browser [vscode#277298](https://github.com/microsoft/vscode/issues/277298) @kycutler @jruales @unthinkmedia
- [x] Integrated Browser V1 [vscode#286579](https://github.com/microsoft/vscode/issues/286579) @kycutler @jruales @unthinkmedia
- [x] Rollout Windows 11 Explorer context menu item to Stable [vscode#204696](https://github.com/microsoft/vscode/issues/204696) @deepak1556
- [x] Rollout improved Windows update flow to Stable [vscode#281963](https://github.com/microsoft/vscode/issues/281963) @deepak1556
- [ ] :runner: Support in-context Quick Pick interactions [vscode#238095](https://github.com/microsoft/vscode/issues/238095) @lszomoru @tylerleonhardt
- [ ] :runner: Portable mode improvements @dmitrivMS
- [ ] :runner: Metered network connections support @dmitrivMS
- [ ] :runner: Update UI improvements @dmitrivMS

### Code Editor
- [x] Hover on keyboard modifier should trigger instantly [vscode#276558](https://github.com/microsoft/vscode/issues/276558) @benvillalobos
- [x] Fix important self host issues with experimental GPU acceleration [project](https://github.com/orgs/microsoft/projects/1367/views/1) @tyriar
- [ ] :runner: Allow configuring font family, font size and line height via syntactic tokens [vscode#263545](https://github.com/microsoft/vscode/issues/263545) @aiday-mar

### Languages
#### Python
- [x] Use environment extension api when executing Python code and file [vscode-python#25687](https://github.com/microsoft/vscode-python/issues/25687) @anthonykim1
    - [x] Create terminal api does not return activated terminal for command type [vscode-python-environments#1078](https://github.com/microsoft/vscode-python-environments/issues/1078) @anthonykim1
    - [x] Ctrl+c immeditately issued upon run, execution cancelled by activation command [vscode-python-environments#640](https://github.com/microsoft/vscode-python-environments/issues/640) @anthonykim1
- [ ] :runner: Various bug fixes for Python Environments Extension [vscode-python-environments-query](https://github.com/microsoft/vscode-python-environments/issues?q=is%3Aissue%20state%3Aopen%20label%3Abug%20label%3Aimportant) @eleanorjboyd

### Terminal
- [x] Remove winpty support [node-pty#842](https://github.com/microsoft/node-pty/issues/842) [vscode#284519](https://github.com/microsoft/vscode/issues/284519) @anthonykim1
- [x] Implement kitty keyboard protocol [vscode#286809](https://github.com/microsoft/vscode/issues/286809) @tyriar
- [x] Implement win32 input mode [vscode#286896](https://github.com/microsoft/vscode/issues/286896) @tyriar
- [ ] :hand: :runner: Conpty issues @anthonykim1
    - [ ] Ship newer version of conpty [vscode#224488](https://github.com/microsoft/vscode/issues/224488) @anthonykim1 @Tyriar
    - [ ] Issues from conpty on Windows 25H2 [vscode#243584](https://github.com/microsoft/vscode/issues/243584), [vscode#241978](https://github.com/microsoft/vscode/issues/241978) [vscode#274372](https://github.com/microsoft/vscode/issues/274372) @anthonykim1 @Tyriar
- [ ] :runner: Implement kitty graphics protocol [vscode#286141](https://github.com/microsoft/vscode/issues/286141) @anthonykim1

### API
- [x] API proposals: [query](https://github.com/microsoft/vscode/issues?q=is%3Aissue+is%3Aopen+milestone%3A%22January+2026%22+label%3A%22api-proposal%22) @mjbvz @alexr00
- [x] API finalization: [query](https://github.com/microsoft/vscode/issues?q=is%3Aissue+is%3Aopen+milestone%3A%22January+2026%22+label%3A%22api-finalization%22) @mjbvz @alexr00

### Source Control
- [ ] :runner: Git: Support setup steps for new worktrees [vscode#276834](https://github.com/microsoft/vscode/issues/276834) @lszomoru

### AI
#### Chat
- [x] Allow creating new sessions from chat input [vscode#284091](https://github.com/microsoft/vscode/issues/284091) @benibenj
- [x] Chat: Improve model management UI [vscode#270143](https://github.com/microsoft/vscode/issues/270143) @sandy081
- [x] Address chat performance problems for longer chats [vscode#286610](https://github.com/microsoft/vscode/issues/286610) @roblourens @connor4312
- [x] Render progress as tool calls stream in [vscode#278640](https://github.com/microsoft/vscode/pull/278640) @lramos15
- [x] Enable mermaid support by default [vscode#271372](https://github.com/microsoft/vscode/issues/271372) @mjbvz
- [x] Improve terminal inside chat view [vscode#257468](https://github.com/microsoft/vscode/issues/257468) @meganrogge
- [x] Unify changes in the 'working set' area across agent session types [vscode#278654](https://github.com/microsoft/vscode/issues/278654) @connor4312 @lostintangent
- [x] Support tool approval in a hover [vscode#280617](https://github.com/microsoft/vscode/issues/280617) @connor4312
- [ ] :runner: Polish Agent Sessions UI [query](https://github.com/microsoft/vscode/issues?q=is%3Aissue%20state%3Aopen%20assignee%3Abpasero%20label%3Achat-agents-view) @bpasero @lostintangent
- [ ] :runner: Chat: Support contributable chat context resources [vscode#271104](https://github.com/microsoft/vscode/issues/271104) @alexr00
- [ ] :runner: Improve chat response rendering [query](https://github.com/microsoft/vscode/issues/275215) @justschen @jo-oikawa @hawkticehurst
- [ ] :runner: Chat Sessions Controller API @mjbvz [vscode#276243](https://github.com/microsoft/vscode/issues/276243)
- [ ] :runner: Revisit terminal tool running background terminals UX [vscode#274550](https://github.com/microsoft/vscode/issues/274550) @Tyriar

#### MCP
- [x] Support MCP registry url property [vscode#278398](https://github.com/microsoft/vscode/issues/278398) @sandy081
- [x] Explore supporting MCP apps [vscode#260218](https://github.com/microsoft/vscode/issues/260218) @connor4312

#### Inline Chat
- [x] Make inline chat more discoverable [vscode#287105](https://github.com/microsoft/vscode/issues/287105) @jrieken

#### NES / Completions
- [x] Improve the speed for import NES suggestions [vscode#277811](https://github.com/microsoft/vscode/issues/277811) @benibenj @dbaeumer
- [x] Improve rendering of inline completions in small edits scenarios (single characters, punctuation) [vscode#284517](https://github.com/microsoft/vscode/issues/284517) @benibenj
- [x] Prefer NES/completions over word suggestions [vscode#284076](https://github.com/microsoft/vscode/issues/284076) @benibenj
- [x] Add support for diagnostics to the inline completion prompt [vscode#277829](https://github.com/microsoft/vscode/issues/277829) @dbaeumer
- [x] Suggest semantic renames when editing an identifier [vscode#289124](https://github.com/microsoft/vscode/issues/289124)@dbaeumer
- [x] Add support for patch-based model response format [vscode#287115](https://github.com/microsoft/vscode/issues/287115) @ulugbekna @vkrd
- [x] Adopt `ICompletionsFetchService` for completions [vscode#277830](https://github.com/microsoft/vscode/issues/277830) @ulugbekna
- [ ] :muscle: Allow running simulation tests that include the completions model [vscode#280344](https://github.com/microsoft/vscode/issues/280344) @ulugbekna @benibenj

#### Agents
- [x] Suggest to install GHPRI from Cloud agent sessions [vscode#286168](https://github.com/microsoft/vscode/issues/286168) @alexr00
- [x] Support model-specific tools and tool descriptions [vscode#277472](https://github.com/microsoft/vscode/issues/277472) @connor4312 @bhavyaus
- [x] Support model / 3rd party agents in Cloud Agents [vscode#286170](https://github.com/microsoft/vscode/issues/286170) @joshspicer
- [x] Polish background agent session UX [vscode#287043](https://github.com/microsoft/vscode/issues/287043) @lszomoru @rebornix **team**
- [x] Sandboxing terminal while running commands through agent [vscode#277286](https://github.com/microsoft/vscode/issues/277286) @dileepyavan
- [ ] :runner: Support for Claude Agent [vscode#266962](https://github.com/microsoft/vscode/issues/266962) @TylerLeonhardt
- [ ] :runner: Support repo picker for cloud agents and polish empty workspace experience [vscode#286020](https://github.com/microsoft/vscode/issues/286020) @osortega @rebornix
- [ ] :runner: CLI integration improvements (custom-agent/model/tools) [vscode#286028](https://github.com/microsoft/vscode/issues/286028) @DonJayamanne

#### Prompt/Instruction Files and Custom Agents
- [x] Allow parallel subagent execution [vscode#274630](https://github.com/microsoft/vscode/issues/274630) @roblourens
- [x] Improve custom agents [vscode#286237](https://github.com/microsoft/vscode/issues/286237) @aeschli @pwang347 @digitarald
- [x] Improve skill lookup [vscode#286238](https://github.com/microsoft/vscode/issues/286238) @aeschli @pwang347
- [x] Provide skill lookup debugging [vscode#286239](https://github.com/microsoft/vscode/issues/286239) @aeschli @pwang347
- [x] Support GitHub's organization custom instructions [vscode#276636](https://github.com/microsoft/vscode/issues/276636) @pwang347 @aeschli
- [ ] :muscle: Improve open editor handoff for Plan agent [vscode#277432](https://github.com/microsoft/vscode/issues/277432) @aeschli @pwang347

#### Code Review
- [ ] :muscle: Notify user when CCR no-ops [vscode#277286](https://github.com/microsoft/vscode/issues/276240) @benvillalobos
- [ ] :muscle: Add `Chat: Code Review` command [vscode#276977](https://github.com/microsoft/vscode/issues/276977) @benvillalobos

### Engineering
- [x] Consume codicons from npm [vscode#283823](https://github.com/microsoft/vscode/issues/283823) @alexr00
- [x] Explore distributing .dmg for macOS arm64 [vscode#265849](https://github.com/microsoft/vscode/issues/265849) @deepak1556

### Documentation
- [x] Test-driven development user guide [vscode-docs#8951](https://github.com/microsoft/vscode-docs/issues/8951) @ntrogh @digitarald
- [x] Refactor Enterprise article into separate articles [vscode-docs#9132]([url](https://github.com/microsoft/vscode-docs/issues/9132)) @ntrogh @joshspicer
- [ ] :muscle: Working with large codebases user guide [vscode-docs#8932](https://github.com/microsoft/vscode-docs/pull/8932) @digitarald @ntrogh

---
### Deferred
- [ ] Register a single inline completions provider to vscode's API [vscode#287116](https://github.com/microsoft/vscode/issues/287116) @ulugbekna
- [ ] Archive handling for background/cloud sessions [vscode#286171](https://github.com/microsoft/vscode/issues/286171) @joshspicer
- [ ] Explore layouts for Chat session + Multi File Diff [vscode#260226](https://github.com/microsoft/vscode/issues/260226) @joshspicer
- [ ] Update Profiles UI to include AI features [vscode#270130](https://github.com/microsoft/vscode/issues/270130) @eli-w-king
- [ ] Engineering: ESM restore support for ASAR [vscode#228064](https://github.com/microsoft/vscode/issues/228064) @deepak1556
- [ ] Explore task-oriented workflow for chat/agent sessions [vscode-pr#8076](https://github.com/microsoft/vscode-pull-request-github/issues/8076) @mjbvz
- [ ] Exploration: Support runtime experimentation [vscode#286162](https://github.com/microsoft/vscode/issues/286162) @deepak1556
- [ ] Refine chat motion rendering [vscode#287175](https://github.com/microsoft/vscode/issues/287175) @hawkticehurst @justchen @roblourens


---
# DOCUMENT_SOURCE: vscode_insiders::iteration-plan_293855
- **CANONICAL_URL**: https://github.com/microsoft/vscode/issues/293855
- **RAW_SOURCE_URL**: https://github.com/microsoft/vscode/issues/293855
- **SHA256_FINGERPRINT**: `fb5520d1b9a0127f5c4c11d1b43d2226400a5b5618a9f23af13f7b31a0d854fc`
- **LAST_VERIFIED_UTC**: 2026-10-21T19:55:00.159456+00:00
---

# VS Code Insiders Roadmap: Iteration Plan for February 2026
- **Issue Number**: #293855
- **Category**: `iteration-plan`
- **State**: closed
- **Source Issue**: https://github.com/microsoft/vscode/issues/293855

This plan captures our work in **February 2026**. This is a 4-week iteration. We will ship in **early March**.

## Endgame
- **February 23, 2026**: Endgame begins
- **February 27, 2026**: Endgame done

The endgame details for this iteration are tracked [here](https://github.com/microsoft/vscode/issues?q=is%3Aissue+label%3Aendgame-plan+milestone%3A%22February+2026%22).

## Plan Items

Below is a summary of the top level plan items.

> [!IMPORTANT]
> We're experimenting with changing the structure of the plan. This is work in progress. What you see below is a fragment of the plan.

Legend of annotations:

| Mark                 | Description                                       |
| -------------------- | ------------------------------------------------- |
| :runner:             | work in progress                                  |
| :hand:               | blocked task                                      |
| :muscle:             | stretch goal for this iteration                   |
| :red_circle:         | missing issue reference                           |

### Accessibility
- [x] Accessibility issues, see [query](https://github.com/microsoft/vscode/issues?q=is%3Aopen+is%3Aissue+label%3Aaccessibility+milestone%3A%22February+2026%22) @meganrogge **team**

### Workbench
- [x] Support in-context Quick Pick interactions [vscode#238095](https://github.com/microsoft/vscode/issues/238095) @lszomoru @tylerleonhardt
- [x] Metered network connections support [vscode#103451](https://github.com/microsoft/vscode/issues/103451) @dmitrivMS
- [x] Update UI improvements [vscode#277330](https://github.com/microsoft/vscode/issues/277330) @dmitrivMS
- [x] Update progress indicator on Windows [vscode#293872](https://github.com/microsoft/vscode/issues/293872) @dmitrivMS
- [x] Fix double update issue on Windows [vscode#268531](https://github.com/microsoft/vscode/issues/268531) @dmitrivMS
- [ ] :muscle: Title bar update UI [vscode#293891](https://github.com/microsoft/vscode/issues/293891) @dmitrivMS

### Code Editor
- [ ] :runner: Allow configuring font family, font size and line height via syntactic tokens [vscode#263545](https://github.com/microsoft/vscode/issues/263545) @aiday-mar

### Languages
#### Python
- [ ] :runner: Ship Python Environments Extension to 100% of users and handle various bug fixes [vscode-python-environments-query](https://github.com/microsoft/vscode-python-environments/issues?q=is%3Aissue%20state%3Aopen%20label%3Abug%20label%3Aimportant) @eleanorjboyd

### Terminal
| Theme | Description | Owners |
|-------|-------------|--------|
| 🖥️ Terminal Profiles | Elevate AI CLI Terminal Profiles | @meganrogge |
| 🖼️ Terminal Image Support | Kitty graphics protocol MVP | @anthonykim1 |
| 🪟 Terminal Windows Experience | Ship newer conpty and fix Windows 25H2 issues | @anthonykim1 @Tyriar |
| 🖥️ External Terminal Experience | Enhance multi-root external terminal experience, Ghostty compatibility | @anthonykim1

    - [ ] :runner: :hand: Conpty issues @anthonykim1
    - [ ] Ship newer version of conpty [vscode#224488](https://github.com/microsoft/vscode/issues/224488) @anthonykim1 @Tyriar
    - [ ] Issues from conpty on Windows 25H2 [vscode#243584](https://github.com/microsoft/vscode/issues/243584), [vscode#241978](https://github.com/microsoft/vscode/issues/241978) [vscode#274372](https://github.com/microsoft/vscode/issues/274372) @anthonykim1 @Tyriar
    - [ ] :runner: :muscle: Implement kitty graphics protocol [vscode#286141](https://github.com/microsoft/vscode/issues/286141) @anthonykim1

### API
- [x] API proposals: [query](https://github.com/microsoft/vscode/issues?q=is%3Aissue+is%3Aopen+milestone%3A%22February+2026%22+label%3A%22api-proposal%22) @mjbvz @alexr00
- [x] API finalization: [query](https://github.com/microsoft/vscode/issues?q=is%3Aissue+is%3Aopen+milestone%3A%22February+2026%22+label%3A%22api-finalization%22) @mjbvz @alexr00

### Source Control
- [ ] :runner: Git: Support setup steps for new worktrees [vscode#276834](https://github.com/microsoft/vscode/issues/276834) @lszomoru

### AI
#### Chat
- [ ] :runner: Polish Agent Sessions UI [query](https://github.com/microsoft/vscode/issues?q=is%3Aissue%20state%3Aopen%20assignee%3Abpasero%20label%3Achat-agents-view) @bpasero @lostintangent
- [ ] :runner: Chat: Support contributable chat context resources [vscode#271104](https://github.com/microsoft/vscode/issues/271104) @alexr00
- [ ] :runner: Improve chat response rendering [query](https://github.com/microsoft/vscode/issues/275215) @justschen @jo-oikawa @hawkticehurst
- [ ] :runner: Chat Sessions Controller API @mjbvz [vscode#276243](https://github.com/microsoft/vscode/issues/276243)
- [ ] :runner: Revisit terminal tool running background terminals UX [vscode#274550](https://github.com/microsoft/vscode/issues/274550) @Tyriar
- [ ] Tips Feature @meganrogge @sbatten

    - [ ] Make tips contextual [vscode#290019](https://github.com/microsoft/vscode/issues/290019) @meganrogge
    - [ ] Enable devs to easily add tips via a showcase label and pipeline [vscode-engineering#1777](https://github.com/microsoft/vscode-engineering/issues/1777) @meganrogge
    - [ ] Add context menu actions like dismiss and don't show again [vscode#293507](https://github.com/microsoft/vscode/issues/293507) @meganrogge
    - [ ] Experiment with location [vscode-internalbacklog#6646](https://github.com/microsoft/vscode-internalbacklog/issues/6646) @meganrogge
    - [ ] Consider using tips for new model announcements [vscode#293526](https://github.com/microsoft/vscode/issues/293526) @meganrogge

- [ ] Model picker improvements [vscode#6754](https://github.com/microsoft/vscode/issues/293875) @sandy081

#### MCP
- None.

#### Inline Chat
- None.

#### NES / Completions
- None.

#### Agents
- [ ] :runner: Support for Claude Agent [vscode#266962](https://github.com/microsoft/vscode/issues/266962) @TylerLeonhardt

#### Prompt/Instruction Files and Custom Agents
- [ ] :muscle: Improve open editor handoff for Plan agent [vscode#277432](https://github.com/microsoft/vscode/issues/277432) @aeschli @pwang347

#### Code Review
- [ ] :muscle: Notify user when CCR no-ops [vscode#277286](https://github.com/microsoft/vscode/issues/276240) @benvillalobos
- [ ] :muscle: Add `Chat: Code Review` command [vscode#276977](https://github.com/microsoft/vscode/issues/276977) @benvillalobos

### Documentation
- [ ] :muscle: Working with large codebases user guide [vscode-docs#8932](https://github.com/microsoft/vscode-docs/pull/8932) @digitarald @ntrogh
- [x] Best practices for working with agents in VS Code [vscode-docs#8581](https://github.com/microsoft/vscode-docs/issues/8581) @ntrogh
- [x] Refresh AI customization docs [vscode-docs#9344](https://github.com/microsoft/vscode-docs/issues/9344) @ntrogh
- [ ] :runner: Add guide for developer-adjacent roles to leverage AI features [vscode-docs#9345](https://github.com/microsoft/vscode-docs/issues/9345) @ntrogh @digitarald

### Engineering
- [x] Use esbuild to transpile and bundle VS Code @jrieken

---
### Deferred
- [ ] Explore layouts for Chat session + Multi File Diff [vscode#260226](https://github.com/microsoft/vscode/issues/260226) @joshspicer
- [ ] Update Profiles UI to include AI features [vscode#270130](https://github.com/microsoft/vscode/issues/270130) @eli-w-king
- [ ] Refine chat motion rendering [vscode#287175](https://github.com/microsoft/vscode/issues/287175) @hawkticehurst @justchen @roblourens


---
# DOCUMENT_SOURCE: web::github_changelog_copilot_rss
- **CANONICAL_URL**: https://github.blog/changelog/label/copilot/feed/
- **RAW_SOURCE_URL**: https://github.blog/changelog/label/copilot/feed/
- **SHA256_FINGERPRINT**: `c97f6270e2baa01f363fed157c79670a03a2da4eb98d8028cee9eec1bb8a06ee`
- **LAST_VERIFIED_UTC**: 2026-12-19T04:31:05.002448+00:00
---

# GitHub Copilot Official Changelog Feed

## GitHub Copilot models deprecated on December 18, 2026
- **Date**: Fri, 18 Dec 2026 19:18:01 +0000
- **URL**: https://blog.github.com/changelog/2026-12-18-github-copilot-models-deprecated-on-december-18-2026/

As of today, December 18, 2026, we have deprecated the following models across all GitHub Copilot experiences (including Copilot Chat, inline edits, ask and agent modes, and code completions).
The post GitHub Copilot models deprecated on December 18, 2026 appeared first on The GitHub Blog .

## GitHub Apps now trust Actions workflows as credentials
- **Date**: Fri, 18 Dec 2026 19:13:01 +0000
- **URL**: https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/

As part of our continued efforts to strengthen GitHub Actions security, GitHub Apps introduced workload federation support for GitHub Actions workflows, now in public preview. A trusted workflow can...
The post GitHub Apps now trust Actions workflows as credentials appeared first on The GitHub Blog .

## Gemini Helium in GitHub Copilot
- **Date**: Fri, 18 Dec 2026 18:58:43 +0000
- **URL**: https://blog.github.com/changelog/2026-12-18-gemini-helium-in-github-copilot/

Google's Gemini Helium is now generally available in GitHub Copilot. Its intended use includes agentic coding, working through a task using a sequence of tool calls. Try it for tool-assisted, multist...
The post Gemini Helium in GitHub Copilot appeared first on The GitHub Blog .

## AI Scan adds alerts for weak and classical cryptography
- **Date**: Fri, 18 Dec 2026 13:37:18 +0000
- **URL**: https://blog.github.com/changelog/2026-12-18-ai-scan-support-for-cryptographic-strength-and-pqc-migration-alerts-public-previ/

You can now use AI Scan for repositories in GitHub code scanning to spot weak cryptography and prepare for a move to post-quantum cryptography (PQC).
The post AI Scan adds alerts for weak and classical cryptography appeared first on The GitHub Blog .

## Separate policy for Copilot in GitHub Mobile
- **Date**: Fri, 18 Dec 2026 13:32:36 +0000
- **URL**: https://blog.github.com/changelog/2026-12-18-standalone-policy-for-copilot-in-github-mobile-ga/

You can now control whether your teams can use GitHub Copilot in GitHub Mobile from an enterprise setting. The policy is generally available.
The post Separate policy for Copilot in GitHub Mobile appeared first on The GitHub Blog .

## Corrected VS Code agent counts in Copilot usage metrics
- **Date**: Fri, 18 Dec 2026 00:58:37 +0000
- **URL**: https://blog.github.com/changelog/2026-12-17-corrected-vs-code-agent-counts-in-copilot-usage-metrics/

We fixed a bug in Copilot usage metrics that counted Copilot agent activity in Visual Studio Code twice. Your developers' actual Copilot usage hasn't changed. Only how it's counted has.
The post Corrected VS Code agent counts in Copilot usage metrics appeared first on The GitHub Blog .

## GitHub Copilot app versions now available in the usage metrics API
- **Date**: Fri, 18 Dec 2026 00:46:43 +0000
- **URL**: https://blog.github.com/changelog/2026-12-17-copilot-app-versions-now-available-in-the-usage-metrics-api-ga/

You can now see the latest Copilot app version recorded for each user in per-user Copilot usage metrics reports.
The post GitHub Copilot app versions now available in the usage metrics API appeared first on The GitHub Blog .

## List GitHub Code Quality findings with the GitHub MCP server
- **Date**: Thu, 17 Dec 2026 21:38:38 +0000
- **URL**: https://blog.github.com/changelog/2026-12-17-list-github-code-quality-findings-with-the-github-mcp-server/

The GitHub MCP server now includes a list_code_quality_findings tool, so your AI agents can find and triage GitHub Code Quality findings in a repository without you looking up finding numbers first.
The post List GitHub Code Quality findings with the GitHub MCP server appeared first on The GitHub Blog .

## Rerun checks and manage reviews from pull request Overview
- **Date**: Thu, 17 Dec 2026 20:17:50 +0000
- **URL**: https://blog.github.com/changelog/2026-12-17-pull-request-overview-page-improvements-public-preview/

You can now rerun failed checks and manage reviews more easily from the new pull request Overview page.
The post Rerun checks and manage reviews from pull request Overview appeared first on The GitHub Blog .

## Customize GitHub Copilot in the cloud with dotfiles
- **Date**: Thu, 17 Dec 2026 17:45:23 +0000
- **URL**: https://blog.github.com/changelog/2026-12-17-sync-your-copilot-customizations-to-the-cloud-with-dotfiles/

You can now bring your personal skills, custom agents, and custom instructions into Copilot in the cloud by pushing them to your dotfiles repository. Your customizations follow you across cloud sessi...
The post Customize GitHub Copilot in the cloud with dotfiles appeared first on The GitHub Blog .
