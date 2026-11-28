AiMate combines AI conversations, engineering investigations, and personal workspaces in a locally run app. This catalog was checked on 28 November 2026 against the installed application, development source, and AiMate To-dos. The public showcase uses sample data. Features in the local application depend on the installed build, configured services, and account permissions. [Public project](https://github.com/abhijitxroy/aimate) · [Audited feature branch](https://github.com/abhijitxroy/aimate/tree/070060fb85a2b80a76b195409fc13bd76092688d)

## Core features

| Feature | What you can do |
| --- | --- |
| AI chat and workspaces | Stream replies, inspect tool activity and source citations, stop generation, continue earlier conversations, and organize chats into projects, favorites, and archives. Export chats or start a temporary chat with separate history behavior. |
| Command output follow-ups | Paste terminal output to get an evidence-based conclusion, an optional result card, and copyable next commands or verification steps when needed. |
| Drafting and attachments | Use reusable prompts and templates, expand the composer, attach supported files, and analyze the text AiMate can extract within its limits. |
| GitHub, Jira, and Jenkins | Read repositories, pull requests, issues, and workflow runs in GitHub. Inspect issues, comments, and changelogs or search with JQL in Jira. Review Jenkins jobs, build results, and console logs. Available operations depend on connection scope. |
| Resumable investigations | Follow a ticket through its pull requests and builds. Save checkpoints with evidence coverage, timestamps, and fingerprints so you can revisit the investigation and identify changes or gaps. |
| Final Review | Have independently configured reviewers analyze a shared pull-request evidence packet. A lead consolidates their findings, shows where reviewers differ, and cites source locations where the evidence supports them. |
| Approved local Git evidence | Select repositories for local indexing and project-scoped recall. Evidence can point to a fixed commit and be refreshed when the underlying source changes. |
| Controlled service actions | Supported external changes require a confirmation step and leave an audit record. Available actions depend on the provider and credentials. |
| My Diary and To-dos | Keep diary entries and tasks alongside conversations. Set To-do priorities from P0 to P3 and track completion. |

[Connections](Connections) · [Workflows and troubleshooting](Workflows-and-troubleshooting)

## Cosmetic features and appearance

- Choose from Navy, Beige light, Alienware, Life, and Brown & gold, or import a custom JSON palette. Adjust the sidebar and choose Current or Wide conversation width.
- Read formatted replies with syntax highlighting, brighter connection and result status indicators, refreshed tables, and grouped progress details. Confidence, Accuracy, and Completion each have their own colored pill when an assessment is available. Expand the composer for longer drafts.
- Use the bottom-right controls to jump to the top or bottom of the conversation or open bookmarks for the current chat.
- Customize the Askbar heartbeat while AiMate prepares a reply. Change its color, restore the default, or turn it off. Animation respects reduced-motion preferences.

## Configuration and settings

- The wider Appearance and Settings dialogs are available in the verified local build. Appearance offers font family and size controls. Agrave Pro uses a locally installed copy when available.
- The local owner can open **To-do → Wiki feature scheduler** to enable a daily check, choose a time, and review its reports. It uses public commit history and the Wiki, with completed local feature To-dos shown as leads. AiMate must be running for scheduled checks.
- Configure provider routes for ChatGPT account access, Anthropic, Amazon Bedrock, OpenCode Bedrock, Gemini or Vertex, and optional local Ollama where supported. Choose a model manually or use an available routing preset. Provider choices and inference location depend on the route.
- Save Final Review profiles with two to six reviewers, a lead, and review scope. Configure GitHub, Jira, and Jenkins endpoints and credentials, then run connection checks before relying on live evidence.
- Manage local workspaces and sign-in settings. The documented local storage design uses SQLCipher and Windows-protected key storage. The local vault supports per-entry opt-in for AI use and encrypted backups for portability.
- Inspect reported or estimated model usage and cost where available. Provider billing and usage limits remain authoritative.

[Getting started](Getting-started) · [Connections](Connections) · [Audited repository documentation](https://github.com/abhijitxroy/aimate/tree/070060fb85a2b80a76b195409fc13bd76092688d)

## What stands out among current AI tools

The comparison is based on the linked vendor documentation as of 28 November 2026. It highlights combinations that the reviewed docs do not describe in the same form. Availability can vary by plan, preview, and connected tools.

- **Multiple reviewers using the same pinned evidence, with visible lead decisions.** Codex, GitHub Copilot, and Cursor Bugbot document automated pull-request review. AiMate's Final Review adds independently configured reviewers, a shared source packet, and a consolidation report that shows what the lead kept or omitted and where reviewers disagreed. [Codex GitHub review](https://learn.chatgpt.com/docs/third-party/github) · [GitHub Copilot code review](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review) · [Cursor Bugbot](https://cursor.com/docs/bugbot)
- **A resumable Jira → GitHub → Jenkins investigation with an evidence trail.** ChatGPT and Claude document connected apps and custom connectors. AiMate packages all three engineering sources into one workflow with saved checkpoints, coverage and freshness information, and confirmation before supported writes. [ChatGPT apps](https://help.openai.com/en/articles/11487775-connected-apps-in-chatgpt) · [Claude custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
- **Commit-pinned local evidence and personal work in the same app.** AiMate combines project-scoped local Git recall with diary and task tools, encrypted portability, and a per-entry choice about whether to make vault content available to AI. [AiMate source and documentation](https://github.com/abhijitxroy/aimate/tree/070060fb85a2b80a76b195409fc13bd76092688d)

## Validation in progress

| Status | Feature |
| --- | --- |
| Installed locally | Larger pull-request reviews split into bounded batches. Automated checks passed and live provider validation is pending. |
