# GLLmolfar MCP server — an SEO crawler for AI agents

GLLmolfar is a desktop SEO crawler for Windows and Mac. It runs a **local MCP server**, so Claude Code, Claude Desktop, Codex or any MCP client can crawl a site, read the fix list, check a page live, compare crawls and read Search Console data — from the agent, while the app does the crawling on your computer.

- Website and download: https://www.getlooploop.com/gllmolfar/ai-agents
- MCP tool reference: https://www.getlooploop.com/gllmolfar/docs/mcp-tools
- 23 agent skills (checklists for audits, AI readiness, content, links): https://www.getlooploop.com/skills

> This repository holds setup notes for the MCP server. GLLmolfar itself is a free preview app (closed source); download it from the website.

## What the agent can do

More than 40 tools, grouped by job:

| Group | Tools |
| --- | --- |
| Crawls | `start_crawl`, `wait_for_crawl`, `pause_crawl`, `resume_crawl`, `stop_crawl`, `diagnose_crawl`, `list_crawls`, `open_crawl`, `get_status`, `get_history`, `compare_crawls` |
| Findings and fixes | `get_overview`, `get_fixes`, `get_fix_urls`, `explain_fix`, `create_jira_task`, `find_risky_content`, `get_ai_readiness` |
| Pages and meaning | `get_pages`, `count_pages`, `audit_url`, `semantic_search`, `get_topics`, `get_link_plan`, `get_cannibalization`, `measure_text` |
| Google data | `get_search_console`, `get_ai_visibility`, `get_search_watch`, `get_traffic_diagnosis` |
| Reports and schedules | `list_reports`, `get_report`, `save_report`, `list_schedules`, `save_schedule`, `run_schedule`, `delete_schedule` |
| Reverse prompts | `reverse_prompts_read`, `reverse_prompts_build`, `reverse_prompts_get`, `reverse_prompts_list` |
| With your own model | `plan_fixes`, `write_content`, `write_social`, `run_prompt_column` |

In chats that render MCP Apps (for example Claude), fourteen tools answer as interactive cards: site health, page check, AI visibility, Search Console, traffic diagnosis and more. Other agents get the same data as JSON.

## Connect your agent

1. Install GLLmolfar from the website and sign in.
2. Open **Settings › AI agents (MCP)**, switch the server on and save.
3. Open **Help › Connect an AI agent**, pick your agent and press **Connect**. The app writes a `gllmolfar` entry into that agent's settings (and keeps a backup of the old file).

To set it up by hand, use **Set up by hand** in the same dialog and copy the block for your agent:

- **Claude Code** — one `claude mcp add` command with the HTTP address and token.
- **Codex** — a `[mcp_servers.gllmolfar]` entry in `~/.codex/config.toml` that starts the app's bridge (no token to paste).
- **Hermes, Antigravity, Grok Build, OpenCode, OpenClaw** — the same bridge, in each agent's own config file.
- **Any other MCP client** — Streamable HTTP at `http://127.0.0.1:47863/mcp` (the dialog shows the port if it differs) with an `Authorization: Bearer <token>` header, or the bridge command for clients that start servers themselves.

## Privacy and safety

- The server listens on `127.0.0.1` only, is off until you switch it on, and every request needs a token. Requests from web pages are refused.
- Crawls run in the app on your computer; crawl data stays in local storage.
- The agent asks before it changes code or crawls a site that is not yours, and states how many model calls a job takes before it runs one.

## Try it

After connecting, ask your agent:

- "Crawl example.com and tell me the three fixes that matter most."
- "Check https://example.com/pricing live: is it indexable, and can AI bots read it?"
- "Compare my last two crawls and tell me what got worse."

## Links

- Website: https://www.getlooploop.com/gllmolfar
- For AI agents: https://www.getlooploop.com/gllmolfar/ai-agents
- Docs: https://www.getlooploop.com/gllmolfar/docs
- How the chat cards were built (MCP Apps): https://www.getlooploop.com/notes/how-we-put-gllmolfars-cards-in-the-chat-a-local-mcp-server-and-mcp-apps
