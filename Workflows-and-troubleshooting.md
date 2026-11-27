## Ask questions with sources

| Task | Example prompt |
| --- | --- |
| Review a pull request | “Review this PR for regressions. Cite the file and line for each finding and list checks you couldn’t run.” Include the full PR URL. |
| Investigate a build | “Read the linked Jenkins build. Find the first failing stage, cite the log, and separate confirmed facts from likely causes.” |
| Trace an issue | “Read this Jira issue. Follow the linked PR and build, then summarize what is verified and what remains open.” |

Use **Final PR review** where available to compare independent reports from a configured model panel. Review findings against the cited source and rerun any required checks before merging.

## Fix common setup issues

- **Local page won’t open.** Check that the launcher is running and open http://127.0.0.1:8765 on the same computer.
- **Connection check fails.** Recheck the service URL, credential scope, and VPN or proxy requirements. A missing private repository can also indicate insufficient access.
- **The AI model is unavailable.** Confirm the selected model is enabled for your account or choose another verified profile.
- **An answer cites incomplete evidence.** Reopen the linked source or build log, then ask AiMate to investigate the missing evidence.
- **Moving to another device.** Use the encrypted backup and restore workflow documented in the [project README](https://github.com/abhijitxroy/aimate#readme).

[Connections](Connections) · [Report an issue](https://github.com/abhijitxroy/aimate/issues) · [Wiki home](Home)