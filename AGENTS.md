# Klaracase skills for coding agents

This repository holds two agent skills and a Claude Code plugin for Klaracase. Klaracase holds
German court decisions and German statutes, linked by a resolved citation graph. It covers
German law only.

## Which skill answers what

- `skills/klaracase-citation-check/SKILL.md`: the user pastes a German legal text and asks
  whether its citations are real or traceable. Runs a citation check and reports one of seven
  verdicts per citation.
- `skills/klaracase-german-legal-research/SKILL.md`: the user asks what German courts decided,
  or for the text of a decision or a statute. Search, read, follow citations.

Read the matching SKILL.md before you call a Klaracase tool. Details are in each skill's
`references/` folder.

## Connect

- MCP server (streamable HTTP): `https://klaracase.de/mcp`
- REST base URL: `https://klaracase.de/api/v1`
- Token page: https://klaracase.de/settings/api-tokens. The same Bearer token works on MCP and
  on REST. Keep it in `KLARACASE_API_TOKEN`. Never write it into a file.
- Docs: https://klaracase.de/docs, https://klaracase.de/docs/mcp, https://klaracase.de/docs/api

## Credits

- Free tools: `check_german_law_coverage`, `list_german_law_search_filters`, `get_german_statute_current_text` (within the daily statute allowance), uploads and read-backs.
- `search_german_court_decisions`, `search_german_law_for_legal_question`: 1 credit each.
- `get_german_court_decision`: 2 credits. `get_german_case_citations`: 3 credits. `export_german_court_decisions`: 1 credit per decision (up to 10 for 10 decisions).
- `verify_german_legal_citations`: `max(5, ceil(characters / 10,000))` credits (5 credits up to 50,000 characters; 5 credits at the 20,000-character MCP/REST cap).
- A repeat of the same call in the same credit period costs 0.
- Credits renew per paid billing period for subscribers; Free starter credits are granted once for 30 days and do not renew. Unused credits do not roll over.
- A new verified account gets 100 free starter credits once, valid for 30 days.

## The one rule

Cite only what a tool returned. Name every Aktenzeichen and norm from a tool result. A file
number that no tool returned has no source in Klaracase, so do not add one from memory.

## Not legal advice

Klaracase is a research tool. It gives no legal advice and does not replace a lawyer's review.

## Official SDKs

REST clients for Node, Python, PHP, Go and Rust live in the Klaracase GitHub organization
(`klaracase`, <https://github.com/klaracase>). Agents that need tools should use the MCP server.
