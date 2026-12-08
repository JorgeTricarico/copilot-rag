**MetaDescription**: Learn what is new in Visual Studio Code 1.150 (Insiders)

# Visual Studio Code 1.150

Follow us on [LinkedIn](https://www.linkedin.com/showcase/vs-code), [X](https://go.microsoft.com/fwlink/?LinkID=533687), [Bluesky](https://bsky.app/profile/vscode.dev), [Instagram](https://www.instagram.com/vscode)

---

_Last updated: December 7, 2026_

Welcome to the 1.150  release of Visual Studio Code.

Happy Coding!

---

## December 7, 2026

* Scheduled automations (Experimental) can run after idle periods when background execution is enabled. This does not wake a sleeping computer. *[#351673: Agent Host: start the agent host after idle, before a scheduled automation](https://github.com/microsoft/vscode/issues/351673)*

## December 5, 2026

* Prioritize sessions using `~/.copilot/inbox.md` with experimental, opt-in Inbox prioritization. *[#351830: Prioritize Inbox sessions with user-defined priorities in inbox.md](https://github.com/microsoft/vscode/issues/351830)*
* Add an experimental, opt-in feature that flags completed sessions whose last message needs your attention. *[#351829: Flag sessions whose last message needs the user with a decision model](https://github.com/microsoft/vscode/issues/351829)*
* Choose a custom **Snooze** date and time with a picker instead of typing a timestamp in experimental Inbox mode. *[#352026: Inbox mode: use a date and time picker for custom Snooze](https://github.com/microsoft/vscode/issues/352026)*
* Add support for additional custom agent properties in Copilot agent sessions. *[#325952: CopilotAH: support more custom agent properties](https://github.com/microsoft/vscode/issues/325952)*

## December 4, 2026

* Ask Copilot in the Agents window to check out a linked pull request from a locally cloned repository and move your current chat to it. *[#347221: Agents window: let the agent start a PR review session from a pull request link (e.g. `open_pr_session` tool)](https://github.com/microsoft/vscode/issues/347221)*
* Attach debug session snapshots to agent host chats to give agents context for troubleshooting. *[#351888: Add debug session context to agent host sessions](https://github.com/microsoft/vscode/issues/351888)*
* Add syntax highlighting for SHA-256 commit and object hashes in Git diffs and logs. *[#227281: Git - support for SHA256 repository](https://github.com/microsoft/vscode/issues/227281)*
* Extension authors can redirect external links to editor resources with the proposed `externalUriOpener` API, available only in Insiders extension-development mode. *[#351957: Allow ExternalUriOpener.canOpenExternalUri to resolve to a targetUri](https://github.com/microsoft/vscode/issues/351957)*

## December 3, 2026

* Start and stop MCP servers directly from your Copilot CLI user configuration file (`~/.copilot/mcp-config.json`) with **Start** and **Stop** CodeLens actions. *[#351686: Add MCP Start/Stop CodeLens actions to ~/.copilot/mcp-config.json](https://github.com/microsoft/vscode/issues/351686)*

## December 2, 2026

* Group typing into word-level undo steps in the experimental Markdown editor instead of undoing one character at a time. *[#328933: Markdown editor: Undo groups typing one character at a time](https://github.com/microsoft/vscode/issues/328933)*

## December 1, 2026

* Finalize `workspace.isAgentManaged` so extensions can detect agent-managed workspaces. *[#315776: Can extensions detect that they are running in the agents window](https://github.com/microsoft/vscode/issues/315776)*

## November 30, 2026

* Add support for filtering worktrees by machine in **Worktree Cleanup**. *[#349984: Allow filtering to remote machine in worktree cleanup page](https://github.com/microsoft/vscode/issues/349984)*
* Refresh the **Worktree Cleanup** list with **Refresh Worktrees** to clear completed cleanup entries. *[#349983: Allow refreshing the Worktree Cleanup Page](https://github.com/microsoft/vscode/issues/349983)*
* **Worktree Cleanup** explains background scheduling and shows overall removal progress. *[#349966: Woktree cleanup doesn't explain scheduling](https://github.com/microsoft/vscode/issues/349966)*

---

We really appreciate people trying our new features as soon as they are ready, so check back here often and learn what's new.

<a id="scroll-to-top" role="button" title="Scroll to top" aria-label="scroll to top" href="#"><span class="icon"></span></a>
<link rel="stylesheet" type="text/css" href="css/inproduct_releasenotes.css"/>
