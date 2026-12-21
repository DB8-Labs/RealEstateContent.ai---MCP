<h1><img src="assets/logo.png" alt="RealEstateContent.ai logo" width="36" align="top"> RealEstateContent.ai - MCP</h1>

Create and schedule real estate social media posts from your AI assistant. Connect your RealEstateContent.ai account
to use your saved brand, audience and content calendar. Ask for post ideas, plan a month of content, find gaps in your
calendar, and review and schedule posts across your connected social accounts.

This repository holds the public listing details for the hosted RealEstateContent.ai MCP server: this README, the
[MCP Registry entry](server.json) and the logo. The server is hosted by RealEstateContent.ai, so there is no server to
install or run.

## Connection

- **Server URL:** `https://mcp.realestatecontent.ai/mcp`
- **Transport:** Streamable HTTP
- **Sign-in:** OAuth through your browser, with your own RealEstateContent.ai account
- **Registry name:** `ai.realestatecontent/realestatecontent`

You'll need a RealEstateContent.ai account. To schedule posts, connect the social accounts you want to post to inside
RealEstateContent.ai first. [See plans](https://www.realestatecontent.ai/pricing-table/).

## Setup

### VS Code (GitHub Copilot)

[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Server-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=realestatecontent&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.realestatecontent.ai%2Fmcp%22%7D)

Or, in a Copilot chat session, run **Chat: Open Customizations**, select **MCP Servers**, then **Add Server** and choose
HTTP. Enter `https://mcp.realestatecontent.ai/mcp`, choose where to save it, and sign in to your RealEstateContent.ai
account when your browser opens.

Or add it to `~/.copilot/mcp-config.json` (for all your workspaces) or `.mcp.json` at your workspace root:

```json
{
  "mcpServers": {
    "realestatecontent": {
      "type": "http",
      "url": "https://mcp.realestatecontent.ai/mcp",
      "tools": ["*"]
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http realestatecontent https://mcp.realestatecontent.ai/mcp
```

Then open `/mcp` in Claude Code and choose Authenticate to sign in through your browser.

### Codex CLI

```bash
codex mcp add realestatecontent --url https://mcp.realestatecontent.ai/mcp
codex mcp login realestatecontent
```

### OpenClaw

Install the RealEstateContent.ai [OpenClaw package](openclaw.plugin.json) from ClawHub. Requires OpenClaw 2026.11.10 or
later.

```bash
openclaw plugins install clawhub:@realestatecontent/realestatecontent
```

Then open **RealEstateContent.ai** under **Plugins** in OpenClaw's Settings and choose **Sign in**. Sign in from Settings
on the machine that runs your OpenClaw Gateway.

### ChatGPT and Claude

Install RealEstateContent.ai from the [ChatGPT plugin listing](https://chatgpt.com/plugins/plugin_asdk_app_6ad79ff03d588191a18bc5b6380c92bc?q=realestatecontent.ai)
or the [Claude directory](https://claude.ai/directory/realestatecontent-ai), and connect your account when prompted.

### Other MCP clients

Add `https://mcp.realestatecontent.ai/mcp` as a remote Streamable HTTP server. Your client must support the server's
OAuth sign-in: follow its sign-in prompts, then discover the available tools. MCP support alone doesn't guarantee
access, and some web-based clients aren't supported yet. If yours can't connect,
[contact us](https://www.realestatecontent.ai/contact/).

More setup guides for each assistant: [realestatecontent.ai/mcp](https://www.realestatecontent.ai/mcp/).

## Usage

Once connected, start with a simple request and check the results look right before asking for changes:

- "Show me my brand, connected social accounts and open days in my calendar."
- "Plan a week of social posts about my local market."
- "Make a carousel of tips for first-time buyers for next Tuesday."

A typical session goes: read your brand, accounts and calendar; agree on a plan; build the posts; review them and
adjust captions; then schedule only the posts you approve. Scheduling publishes to your connected social accounts, so
the assistant should only schedule after you ask it to.

## Tools

| Tool | What it does |
|---|---|
| `list_available_tools` | Lists the tools available right now. A good first connection check. |
| `get_my_brand` | Your brand, personas, timezone and default posting time, and whether posts can be built yet. |
| `get_my_accounts` | Each social platform and whether your connected account there is usable. |
| `get_calendar` | How many posts you already have on each day of a month, per platform. |
| `get_planning_brief` | What to research before suggesting topics, and the topics already on your calendar. |
| `get_topic_brief` | What to look into for one topic in your market. |
| `show_plan` | Shows a proposed posting plan for you to review. |
| `build_posts` | Builds the posts from a plan you approved. Nothing is published at this step. |
| `get_built_posts` | Reads a short preview of the posts a build made. |
| `show_built_posts` | Shows the built posts in full: every slide, the caption, platform, date and time. |
| `save_caption` | Changes a built post's caption to exactly the text you approve. |
| `schedule_posts` | Schedules approved posts to publish on your connected accounts. |

Interactive previews depend on your client. The server's own tool descriptions are always current.

## Data and security

- You sign in on RealEstateContent.ai's own sign-in page, so your assistant never sees your password.
- The assistant works only with the account you signed in with: your brand, connected accounts, calendar and the posts it builds.
- It reads before it changes anything. The only changes it can make are building posts, changing a built post's caption, and scheduling posts you approve.
- To stop access, remove or disconnect RealEstateContent.ai in your assistant's connector or MCP settings.
- See our [privacy policy](https://www.realestatecontent.ai/privacy/) and [terms of service](https://www.realestatecontent.ai/terms/).

## Support

Questions and setup help: support@realestatecontent.ai or [realestatecontent.ai/contact](https://www.realestatecontent.ai/contact/).

## License

The files in this repository are under the [MIT License](LICENSE). The RealEstateContent.ai name and logo are trademarks
of Modsave Inc. and are not covered by that license. The server's source code is private; this repository contains no
product code.
