# Klaracase skills for coding agents

These skills teach a coding agent to use klaracase. klaracase indexes and structures public German court decisions, federal statutes and German administrative tax guidance (BMF letters and guidance sets such as EStR, EStH, UStAE and AEAO) into a resolved Legal Discovery Graph for search and citation checks. It covers German law only.

Klaracase is a research tool. It finds and verifies sources. It gives no legal advice and does not replace a lawyer's review.

## What is inside

| Part | What it does |
| --- | --- |
| `skills/klaracase-citation-check` | Runs a citation check on a German legal text. It reports one of seven verdicts per citation and tells the agent how to read them. A `not_found` verdict means the citation was not found in the corpus. It is not a claim that the citation is fabricated. |
| `skills/klaracase-german-legal-research` | Searches and reads German case law, statutes and administrative tax guidance. It tells the agent which tool fits which question, how to phrase German queries, and how to cite only what a tool returned. |
| `.mcp.json` | Connects the Klaracase MCP server, `https://klaracase.de/mcp`. |
| `.claude-plugin/` | Packages both skills and the MCP connection as a Claude Code plugin. |
| `tools/anthropic-tools.json` | The eleven REST-backed Klaracase operations as Anthropic `tool_use` tool definitions, for agents that call the REST API. Built by `scripts/anthropic-tools.py`. |
| `AGENTS.md` | A short brief for any agent that reads `AGENTS.md`. |

Each skill has two ways to reach Klaracase. The MCP server is the main way. The REST API at `https://klaracase.de/api/v1` does the same with a token and `curl`.

## Install

### Claude Code

```bash
claude plugin marketplace add klaracase/skills
claude plugin install klaracase@klaracase
```

The Claude Code plugin adds both skills and the MCP connection. Run `/mcp` in Claude Code to sign in to Klaracase. You can also give a token (see "Credits and account").

### Codex, Cursor, Copilot, Gemini CLI, OpenCode

```bash
npx skills add klaracase/skills
```

This writes the skills to `.agents/skills/`. These agents read that folder. The `skills` command sends anonymous usage data. Set `DO_NOT_TRACK=1` to stop that.

You still need to connect the MCP server in your agent, or give the agent a token for REST. The server URL is `https://klaracase.de/mcp`. The same token works on both.

### A custom agent

1. Paste the text of a `SKILL.md` file into the system prompt of your agent. Load the files in `references/` when the skill asks for them.
2. Connect the MCP server `https://klaracase.de/mcp`, or let the agent call the REST API. For REST, `tools/anthropic-tools.json` holds ready tool definitions.

Official SDKs for Node, Python, PHP, Go and Rust: see the Klaracase GitHub organization.

## What is sent where

- The skills are plain text files. They send nothing.
- Tool arguments go to klaracase.de only. Search text is processed in the EU.
- `verify_german_legal_citations` saves each check in your Klaracase account. It deletes the input text after 90 days. It keeps the findings.
- The agent sends the text you give it to the model that runs your agent. That part depends on your agent, not on Klaracase.

Privacy policy: https://klaracase.de/privacy

## Credits and account

- Create a token at https://klaracase.de/settings/api-tokens. You need a login and a verified email. The token works on MCP and on REST. It is bound to the organization that is open when you create it.
- A new verified account gets 100 free starter credits once, valid for 30 days.
- `check_german_law_coverage`, `list_german_law_search_filters`, `show_german_law_sources` and `get_german_statute_current_text` (within the daily statute allowance) are free. `search_german_court_decisions`, `search_german_law_for_legal_question` and `get_german_bmf_and_tax_guidance` cost 1 credit (a guidance set without a section is free). `get_german_court_decision` costs 2. `get_german_case_citations` costs 3. `export_german_court_decisions` costs 1 credit per decision (up to 10 for 10 decisions). `create_research_room` previews free; saving uses the plan's included room allowance, then 10 credits per extra room. A citation check costs `max(5, ceil(characters / 10,000))` credits (5 credits up to 50,000 characters; 5 credits at the 20,000-character MCP/REST cap).
- The same call again in the same credit period costs 0.
- Credits renew per paid billing period for subscribers; Free starter credits are granted once for 30 days and do not renew. Unused credits do not roll over.

## Limits

- 60 requests per minute per token. Over that, the server answers 429 with the seconds to wait. Nothing runs.
- A citation check takes 50 to 20,000 characters through MCP and REST. Longer documents go to the Citation Check in the Klaracase web app.
- Daily caps depend on the plan. The free plan allows 1,000 rows, 40 documents and 60 statutes a day.

## Links

- Docs: https://klaracase.de/docs
- MCP tools: https://klaracase.de/docs/mcp
- REST API: https://klaracase.de/docs/api
- Support: https://klaracase.de/support

## License

MIT. Copyright (c) 2026 SPARQ VENTURES UG (haftungsbeschränkt).
