Open **Connections & settings**, then choose the service you want to configure. Save and check access for each connection separately.

| Service | What to enter |
| --- | --- |
| AI provider | Select an available provider and model. Sign in on the provider’s page when offered, or enter its API credential in Settings. Model availability depends on your account. |
| GitHub | Enter an API or organization URL and repository names or links. Public repositories can be read without a token. Private repositories need a token scoped to the required repositories and operations. |
| Jira | Enter the Jira site URL and a token. Jira Cloud may also require your account email. Use project keys when restricting access to selected projects. |
| Jenkins | Enter the controller URL, account ID, and API token. Add job paths if you want to restrict what AiMate can read. Use `folder/job` for nested jobs. |

A green badge means the check passed, orange means partial access, and red means a check failed. Open connection details to see which target needs attention.

Keep credentials in Settings. Give each token the minimum access required. When change proposals are enabled, external changes still require confirmation.

[Getting started](Getting-started) · [Workflows and troubleshooting](Workflows-and-troubleshooting)