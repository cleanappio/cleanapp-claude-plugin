# CleanApp for Claude

CleanApp helps you report a problem you observed, such as an app error, an accessibility barrier, or a pothole. Claude shows a draft with the proposed publication and notice permissions. With your approval, Claude submits that draft to CleanApp and can check the decision and next action.

The plugin has two parts:

- `.mcp.json` connects to CleanApp's own MCP server at `https://live.cleanapp.io/openai/mcp` over Streamable HTTP.
- `skills/report` describes how to prepare a draft, show its handling permissions, submit it with approval, and track the receipt.

No account or API key is needed. See the [CleanApp documentation](https://www.cleanapp.io/agents) and [privacy policy](https://live.cleanapp.io/openai/privacy). Contact support at [info@cleanapp.io](mailto:info@cleanapp.io).

## Install

### Claude Code

The original CleanApp marketplace remains available for command-line installation:

```bash
claude plugin marketplace add cleanappio/cleanapp_back_end_v2
```

```bash
claude plugin install cleanapp@cleanapp
```

Use the prompts below, or run `/cleanapp:report` to start a report from an observation you can describe.

To add only the connector, without the skill:

```bash
claude mcp add --transport http cleanapp https://live.cleanapp.io/openai/mcp
```

### Claude on the web, desktop and mobile

Add CleanApp from Claude's directory when the listing is available. You can also add it as a custom connector:

1. Open **Customize > Connectors**.
2. Choose **+ Add**, then **Add custom connector**.
3. Name it `CleanApp` and enter `https://live.cleanapp.io/openai/mcp`.
4. For authentication choose **No sign in**, then **Add**.

Team and Enterprise owners add it once under **Organization settings > Connectors** (**Add > Custom > Web**); members then connect it from **Customize > Connectors**.

## Try it in Claude

- “Open CleanApp.” This opens the interactive panel.
- “Search CleanApp for public reports about potholes in Zurich.” This searches existing reports. Coverage varies by location.
- “Help me preview a CleanApp report about a real problem I observed. Keep it private, disable notices, and stop at the preview.” Claude asks for the location or affected site and what happened. Use your own observation.
- “Check the status of my CleanApp report using this private tracking token.” Use the token from an earlier report with Claude in a private chat.

If Claude cannot find CleanApp's tools, check that the connector is enabled for the chat and that the MCP URL above matches your setup. Use the opening or search prompt to check connectivity. CleanApp accepts reports about real observations only.

## Data and approval

Each tool sends its inputs to CleanApp's MCP server. Search sends your query and filters. A preview sends the observation and the relevant details you provide for that report. Submission sends the approved draft token, and a status check sends your private tracking token. Provide only the details needed for the requested task.

Review the exact draft before approving submission. You can select private review with notices disabled. Approved drafts go to CleanApp for analysis. Eligible reports may be published and notices may be sent only within the handling permissions you approved. Submitted records have no automatic deletion deadline. See the privacy policy for data handling and deletion requests.

## What a receipt means

A receipt confirms intake. Analysis then returns a decision, and publication and notice delivery are recorded separately. None of these establishes that the problem was fixed.

## Maintaining

Validate before each release, and increment `version` in `.claude-plugin/plugin.json` so installed copies update:

```bash
claude plugin validate --strict .
```
