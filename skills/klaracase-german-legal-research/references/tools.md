# Klaracase MCP tools

MCP server: `https://klaracase.de/mcp`. Full guide: https://klaracase.de/docs/mcp/tools-guide

Prices are in credits. One charge applies per operation, organization, subject and credit period. A repeat in the same credit period reports `cost: 0`, on MCP or REST. Read `credits.cost` in the answer for what a call took. Credits renew per paid billing period for subscribers; Free starter credits are granted once for 30 days and do not renew. Unused credits do not roll over.

| Tool | Arguments (required in bold) | Caps and defaults | Credits | Token ability |
| --- | --- | --- | --- | --- |
| `search_german_court_decisions` | **`query`**, `court`, `branch`, `document_type`, `cited_norm`, `cited_statutes`, `date_from`, `date_to`, `mode`, `limit`, `page`, `bridge` | `query` 2 to 500 characters (longer is rejected). `limit` default 20 and hard cap 20. `page` 1 to 10. `cited_statutes` up to 5. `mode` `keyword`, `semantic` or `hybrid` (default). `bridge` default true. | 1 per distinct query and filter set; paging is free | `search` |
| `search_german_law_for_legal_question` | **`query`**, `types`, `jurisdiction`, `court`, `branch`, `document_type`, `cited_norm`, `cited_statutes`, `date_from`, `date_to`, `mode`, `limit`, `bridge` | Same `query` rule. `types` is any subset of `laws`, `decisions`, `guidance` (default all three). `limit` is per section, default 5, hard cap 10. No `page`. `jurisdiction` (`DE`, `EU`, `XI`) filters the laws section only. The court filters apply to the decisions section only. No filter axis narrows `guidance`. | 1 per distinct query | `search` |
| `get_german_court_decision` | **`id`** (UUID, Aktenzeichen or ECLI), `max_chars`, `rn_from`, `rn_to`, `section`, `court`, `date` | `max_chars` default 40,000, minimum 500. `section` is one of Tenor, Leitsatz, Tatbestand, Gründe (case-insensitive). `court` and `date` disambiguate an Aktenzeichen. | 2 per decision per credit period; any slice of it again is free | `read` |
| `get_german_statute_current_text` | **`reference`** (one citation such as "§ 535 BGB" or "Art. 6 DSGVO"), `jurisdiction`, `as_of` | One norm per call, up to 120 characters. A range is refused with `range_not_supported`. Optional `as_of` (`YYYY-MM-DD`) reads the text as held on that day; an unheld historical version is refused with `historical_version_unavailable`. `jurisdiction` is `DE` or `EU`. | free (within daily statute allowance) | `read` |
| `get_german_bmf_and_tax_guidance` | **`reference`** (BMF letter citation, BStBl/BAnz cite, guidance set anchor such as "R 4.2 EStR", or UUID), `section`, `max_chars` | `max_chars` default 40,000, minimum 500. `section` reads one anchor inside a set named whole (e.g. "R 4.5" or "Abschn. 3.1"). A set named without a section returns its table of contents free. | 1 per letter or section per credit period (set index free) | `read` |
| `get_german_case_citations` | **`id`**, `direction`, `depth`, `court`, `date`, `page` | `direction` is `outgoing`, `incoming` or `both` (default). `depth` is 1 (default) or 2. Depth 2 serves at most 50 neighbours. `page` 1 to 20 with 25 neighbours per page and direction, depth 1 only. | 3 per call | `graph` |
| `export_german_court_decisions` | **`ids`**, `include_citations`, `full_text`, `max_chars` | `ids` 1 to 10 (UUID or Aktenzeichen), most important first. `include_citations` default true. `full_text` default false. `max_chars` 500 to 200,000, default 60,000, a ceiling and not a guarantee. | 1 per decision (up to 10) | `datapackage` |
| `create_research_room` | **`question`**, `sources`, `name`, `connections`, `order`, `groups`, `curate`, `confirmed` | `question` 3 to 500 chars; 1 to 40 `sources` (at least one decision), up to 120 `connections`, up to 12 `groups`. Call first with `confirmed: false` (default) for a free preview; call with `confirmed: true` only after user confirmation. | preview free; included plan allowance, then 10 per room | `datapackage` |
| `show_german_law_sources` | **`sources`** | Renders interactive source cards in MCP hosts for cited decision, norm and guidance ids (no REST twin). | free | `read` |
| `verify_german_legal_citations` | **`text`**, `reference_date` | `text` 50 to 20,000 characters. See the skill `klaracase-citation-check`. | `max(5, ceil(characters / 10,000))`: 5 up to 50,000 characters (5 at the 20,000 cap) | `citation-check` |
| `check_german_law_coverage` | `branch`, `top` | `top` default 20, maximum 100. The branch rollup is never capped. | free | `search` |
| `list_german_law_search_filters` | **`field`**, `type`, `norm`, `prefix` | `field` is `court_name`, `court_branch`, `document_type`, `jurisdiction`, `law_type`, `cited_norms`, `issuer`, `guidance_kind` or `subject_area`. `norm` is required with `cited_norms`. `type` is `decision` or `law` (omit for guidance fields). | free | `search` |

## Filter values

- `branch`: `ordentlich`, `verwaltung`, `sozial`, `arbeit`, `finanz`, `verfassung`, `patent`, `unbekannt`. A branch is a court jurisdiction, never a subject area.
- `document_type`: `Urteil`, `Beschluss`, `Verfügung`, `Sonstige`, `Gerichtsbescheid`, `Schlussanträge`.
- `cited_statutes`: `StGB`, `StPO`, `InsO`, `DSGVO`, `GDPR`, `BDSG`, `BauGB`, `BBauG`, `BauNVO`, `StVG`, `StVO`.
- Dates are `YYYY-MM-DD`. An inverted range is refused.

## Limits

- Rate limit: 60 requests per minute per token. Above that, the server returns JSON-RPC error -32000 (HTTP 429) with `data.retry_after_seconds`. Nothing ran.
- Daily volume caps (rows, documents and statutes, Europe/Berlin day): free 1,000 / 40 / 60, Starter 5,000 / 200 / 300, Professional 20,000 / 600 / 1,000, Enterprise 60,000 / 2,000 / 5,000. A reached row or document cap is refused with `volume_cap`; a reached daily statute allowance is refused with `statute_cap`.
- Free accounts get 100 starter credits once, valid for 30 days. Starter has 600 credits per credit period, Professional 2,500. The contract sets the Enterprise credits. Credits do not roll over. Plan prices are on https://klaracase.de/preise (German) and https://klaracase.de/en/preise (English).

## Area addresses

Preset filters per legal area are available at `https://klaracase.de/mcp/{key}`. Keys: `steuerrecht`, `arbeitsrecht`, `sozialrecht`, `verwaltungsrecht`, `verfassungsrecht`, `patent-markenrecht`, `strafrecht`, `insolvenzrecht`, `datenschutzrecht`, `baurecht`, `verkehrsrecht`.

## Clients that speak only stdio

Use the bridge `npx mcp-remote https://klaracase.de/mcp`.
