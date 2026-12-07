# CleanApp Issue Reporter

CleanApp helps you report a problem you observed, such as an app error, an accessibility barrier, or a pothole. Claude shows the draft before you approve submission. Reports submitted from Claude are always private and send no notices. CleanApp returns a private receipt you can use to check the decision and next action. You can also search existing public reports.

The plugin has two parts:

- `.mcp.json` connects to CleanApp's private reporting endpoint at `https://live.cleanapp.io/openai/mcp/claude` over Streamable HTTP.
- `skills/report` describes how to prepare a draft, submit it after approval, and track the receipt.

No account or API key is needed. See the [CleanApp documentation](https://www.cleanapp.io/agents) and [privacy policy](https://live.cleanapp.io/openai/privacy). Contact support at [info@cleanapp.io](mailto:info@cleanapp.io).

## Install

### Claude Code

After installing the directory plugin, run `/cleanapp-issue-reporter:report` to start a report about an observation you can describe.

To add the connector directly:

```bash
claude mcp add --transport http cleanapp https://live.cleanapp.io/openai/mcp/claude
```

### Claude on the web, desktop and mobile

Add CleanApp from Claude's directory when the listing is available. You can also add it as a custom connector:

1. Open **Customize > Connectors**.
2. Choose **+ Add**, then **Add custom connector**.
3. Name it `CleanApp` and enter `https://live.cleanapp.io/openai/mcp/claude`.
4. For authentication choose **No sign in**, then **Add**.

Team and Enterprise owners add it once under **Organization settings > Connectors** (**Add > Custom > Web**); members then connect it from **Customize > Connectors**.

## Try it in Claude

- “Open CleanApp.” This opens the interactive panel.
- “Search CleanApp for public reports about potholes.” This searches existing reports. Coverage varies by location.
- “Help me preview a CleanApp report about a real problem I observed. Keep it private, disable notices, and stop at the preview.” Claude asks for the location or affected site and what happened. Use your own observation.
- “Check the status of my CleanApp report using this private tracking token.” Use the token from an earlier report with Claude in a private chat.

If Claude cannot find CleanApp's tools, check that the connector is enabled for the chat and that the MCP URL above matches your setup. Use the opening or search prompt to check connectivity. CleanApp accepts reports about real observations only.

## Data and approval

Each tool sends its inputs to CleanApp's MCP server. Search sends your query and filters. A preview sends the observation and the relevant details you provide for that report. Submission sends the approved draft token, and a status check sends your private tracking token. Provide only the details needed for the requested task.

Review the exact draft before approving submission. Approved drafts go to CleanApp for private analysis. The Claude connector disables publication and notices for every report. Submitted records have no automatic deletion deadline. See the privacy policy for data handling and deletion requests.

## What a receipt means

A private receipt confirms intake. Analysis can return a decision, a reason, and a next action. A receipt does not establish that the problem was fixed.

## Maintaining

Validate before each release, and increment `version` in `.claude-plugin/plugin.json` so installed copies update:

```bash
claude plugin validate --strict .
```
