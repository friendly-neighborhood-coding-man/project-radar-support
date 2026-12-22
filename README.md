# ProjectRadar Privacy Notice

This notice covers the Codegeist preview of ProjectRadar for Jira. It does not cover local development builds.

**What the app processes.** When you request an analysis, ProjectRadar processes the public GitHub repository you enter and retrieves public repository information and selected files from GitHub. The Dependency Watch demo reads a fixed list of public files from GitHub. Public repository material may contain contributor information published on GitHub. The preview does not request access to private repositories or request direct Jira issue read/write API permissions. When you choose **Review Jira issue draft**, the app passes the current Jira project identifier and the proposed issue title and description (including public evidence links) to Jira’s native issue-creation dialog. You can review and edit these fields. Jira creates an issue under your own permissions only if you select **Create**; ProjectRadar does not submit issues automatically. If an issue is created, Jira stores it in the selected space under that site's access controls and Atlassian’s policies.

**Where processing happens.** The app runs on Atlassian Forge and sends requests to GitHub to retrieve public material. This preview does not send data to OpenAI, GitHub Copilot, or any other model provider.

**Storage and logs.** ProjectRadar does not persist repository inputs or analysis results in an app database. Atlassian Forge may retain operational logs and metrics under its own policies. [Atlassian Privacy Policy](https://www.atlassian.com/legal/privacy-policy)

**Questions and privacy requests.** Use the ProjectRadar support repository’s GitHub Issues page for general questions or to request a private follow-up. Issues are public. Do not post API tokens, private repository URLs, Jira data, or other personal or confidential information there.\n