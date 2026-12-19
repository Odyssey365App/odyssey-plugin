# Odyssey60

![Odyssey60](assets/logo.png)

Use [Odyssey60](https://product.odyssey365.app/) to plan projects, look back on activity, and keep tables linked to the records behind them. The connector works with Claude, ChatGPT and Codex. Interactive screens require a host with MCP Apps support. Other clients can follow the same links to the [web app](https://odyssey60.odyssey365.app/).

## Skills

| Skill | What it does | Try |
|---|---|---|
| `odyssey-workspace` | Opens an interactive preview or the corresponding web destination. | "Show my Odyssey tables here." |
| `history-tables` | Reviews a period, checks sources and updates a table without duplicating existing entries. | "Summarize my training this month and add missing sessions to my log." |
| `board-builder` | Turns a conversation, plan, or meeting notes into a board: tasks go into lists, notes become cards laid out in a grid, grouped by sections. | "Put this launch plan on a new Odyssey board." |
| `board-briefing` | Reads a board and reports progress per section and list, what is stuck, and the next steps. Read-only unless you ask it to post the briefing. | "Where are we on my Website Redesign board?" |
| `board-lists` | Runs a project in its Lists view: sets up lists such as To do · Doing · Done, moves tasks between them, marks tasks complete, adds new or existing tasks to the right list, and takes items off. Boards that track progress with lists on the canvas still work. | "Set up To do / Doing / Done for my Launch project and move the three copy tasks to Done." |
| `board-mindmap` | Brainstorms as a mindmap on a board and turns chosen branches into tasks. | "Mindmap ideas for our spring campaign on my Marketing board." |

## Setup

1. Install the plugin.
2. Connect the **Odyssey** connector when prompted (in Claude: the plugin's **Connectors** tab) and
   sign in with your Odyssey account. You need an Odyssey account (iOS, Android,
   or the web).
3. Ask about one of your boards.

## The Odyssey connector

The bundled endpoint is `https://mcp-odyssey30-60.odyssey365.app/all`. Use `https://mcp-odyssey30-60.odyssey365.app/core` for a separate read-only connection. The connector signs you in through OAuth with PKCE and acts with the permissions of that account.

## Data and privacy

Odyssey365 operates the MCP server. It can read your personal records and boards shared with you. The full connection can also make requested changes. A board comment may notify members. Confirm destructive changes and posting before continuing.

The interactive view is delivered as a sandboxed MCP App. The read-only widget at `https://mcp-odyssey30-60.odyssey365.app` uses the same table, board and list components as Odyssey60. It receives a page of display data for the connected account, without an OAuth token. Search, filters, sorting and board view apply to the displayed page. A simple preview is available when a host blocks embedded content.

The dedicated web views at `https://odyssey60.odyssey365.app/embed/` use the web account. Supported paths end in `tables/`, `table/?id=…`, `todo/`, `memo/`, `projects/`, `project/?id=…` or `reports/`. The full web app may require a separate sign-in. Check the account before editing. A read-only MCP connection does not limit the permissions of a separately signed-in web session.

- Privacy policy: https://product.odyssey365.app/privacy-policy
- Terms of service: https://product.odyssey365.app/terms-of-service
- Support: https://product.odyssey365.app/contact

## License

MIT
