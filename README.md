# Agent Tools (MCP): documents, screenshots, data, verification, holidays, addresses and AU/NZ utilities

[![Glama](https://glama.ai/mcp/connectors/io.github.christurtleday-hue/global-agent-tools/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.christurtleday-hue/global-agent-tools)
[![mcptry](https://mcptry.com/badge/io.github.christurtleday-hue/au-agent-tools)](https://mcptry.com/servers/io.github.christurtleday-hue/au-agent-tools)

36 pay-per-use tools for AI agents, served through the hosted Apify MCP server. Global document, data and verification tools come first; Australian and New Zealand utilities follow. No install: add one URL to your MCP client.

```
https://mcp.apify.com/?tools=geeky_goth_gamer/stretch,geeky_goth_gamer/agent-starter-kit,geeky_goth_gamer/http-receipt,geeky_goth_gamer/agent-locker,geeky_goth_gamer/agent-door-check,geeky_goth_gamer/data-gap-auditor,geeky_goth_gamer/pdf-docx-to-markdown,geeky_goth_gamer/url-to-screenshot-pdf,geeky_goth_gamer/phone-number-validator-extractor,geeky_goth_gamer/cited-evidence-pack,geeky_goth_gamer/ai-context-distiller,geeky_goth_gamer/live-link-citation-verifier,geeky_goth_gamer/spreadsheet-json-query-engine,geeky_goth_gamer/page-doc-semantic-diff,geeky_goth_gamer/validated-table-invoice-extractor,geeky_goth_gamer/global-public-holidays-business-days,geeky_goth_gamer/global-address-parser-geocoder,geeky_goth_gamer/us-ca-address-parser-geocoder,geeky_goth_gamer/uk-eu-address-parser-geocoder,geeky_goth_gamer/apac-latam-mea-address-parser-geocoder,geeky_goth_gamer/email-verifier-mx-disposable,geeky_goth_gamer/page-structured-data-extractor,geeky_goth_gamer/currency-unit-converter,geeky_goth_gamer/domain-dns-rdap-ssl-checker,geeky_goth_gamer/timezone-meeting-planner,geeky_goth_gamer/business-tax-id-checker,geeky_goth_gamer/agent-safety-gate,geeky_goth_gamer/citation-verifier,geeky_goth_gamer/official-docs-pack,geeky_goth_gamer/schema-guided-page-extractor,geeky_goth_gamer/evidence-claim-verifier,geeky_goth_gamer/public-domain-checker,geeky_goth_gamer/public-domain-day,geeky_goth_gamer/author-death-year-lookup,geeky_goth_gamer/au-nz-address-parser-geocoder,geeky_goth_gamer/au-nz-public-holidays-business-days
```

This is the `io.github.christurtleday-hue/global-agent-tools` registry entry. The original `au-agent-tools` entry keeps the first 11 tools.

## Stretch: usage-savings pack

When the job is to cut tokens or stop an agent polling a page every few minutes, use the Stretch pack (`io.github.christurtleday-hue/usage-savings`). It is a listing of the public tools whose job is shrinking what a model reads (distill, markdown, schema extract, spreadsheet query, semantic diffs, evidence and citation checks). Their pay-per-event prices are unchanged. The hosted Stretch Actor (shrink, pack a long PDF, watch-and-wake) joins this pack when it is published. There is no free hosted tier; cache hits and failed fetches are free. Existing tools in the pack keep their current prices.

```
https://mcp.apify.com/?tools=geeky_goth_gamer/agent-starter-kit,geeky_goth_gamer/pdf-docx-to-markdown,geeky_goth_gamer/cited-evidence-pack,geeky_goth_gamer/ai-context-distiller,geeky_goth_gamer/live-link-citation-verifier,geeky_goth_gamer/spreadsheet-json-query-engine,geeky_goth_gamer/page-doc-semantic-diff,geeky_goth_gamer/validated-table-invoice-extractor,geeky_goth_gamer/page-structured-data-extractor,geeky_goth_gamer/citation-verifier,geeky_goth_gamer/official-docs-pack,geeky_goth_gamer/schema-guided-page-extractor,geeky_goth_gamer/evidence-claim-verifier
```

## MCP setup

Claude Code:

```bash
claude mcp add --transport http agent-tools "https://mcp.apify.com/?tools=geeky_goth_gamer/stretch,geeky_goth_gamer/agent-starter-kit,geeky_goth_gamer/http-receipt,geeky_goth_gamer/agent-locker,geeky_goth_gamer/agent-door-check,geeky_goth_gamer/data-gap-auditor,geeky_goth_gamer/pdf-docx-to-markdown,geeky_goth_gamer/url-to-screenshot-pdf,geeky_goth_gamer/phone-number-validator-extractor,geeky_goth_gamer/cited-evidence-pack,geeky_goth_gamer/ai-context-distiller,geeky_goth_gamer/live-link-citation-verifier,geeky_goth_gamer/spreadsheet-json-query-engine,geeky_goth_gamer/page-doc-semantic-diff,geeky_goth_gamer/validated-table-invoice-extractor,geeky_goth_gamer/global-public-holidays-business-days,geeky_goth_gamer/global-address-parser-geocoder,geeky_goth_gamer/us-ca-address-parser-geocoder,geeky_goth_gamer/uk-eu-address-parser-geocoder,geeky_goth_gamer/apac-latam-mea-address-parser-geocoder,geeky_goth_gamer/email-verifier-mx-disposable,geeky_goth_gamer/page-structured-data-extractor,geeky_goth_gamer/currency-unit-converter,geeky_goth_gamer/domain-dns-rdap-ssl-checker,geeky_goth_gamer/timezone-meeting-planner,geeky_goth_gamer/business-tax-id-checker,geeky_goth_gamer/agent-safety-gate,geeky_goth_gamer/citation-verifier,geeky_goth_gamer/official-docs-pack,geeky_goth_gamer/schema-guided-page-extractor,geeky_goth_gamer/evidence-claim-verifier,geeky_goth_gamer/public-domain-checker,geeky_goth_gamer/public-domain-day,geeky_goth_gamer/author-death-year-lookup,geeky_goth_gamer/au-nz-address-parser-geocoder,geeky_goth_gamer/au-nz-public-holidays-business-days"
```

Cursor / VS Code / Claude Desktop (`mcp.json`):

```json
{"mcpServers": {"agent-tools": {"url": "https://mcp.apify.com/?tools=geeky_goth_gamer/stretch,geeky_goth_gamer/agent-starter-kit,geeky_goth_gamer/http-receipt,geeky_goth_gamer/agent-locker,geeky_goth_gamer/agent-door-check,geeky_goth_gamer/data-gap-auditor,geeky_goth_gamer/pdf-docx-to-markdown,geeky_goth_gamer/url-to-screenshot-pdf,geeky_goth_gamer/phone-number-validator-extractor,geeky_goth_gamer/cited-evidence-pack,geeky_goth_gamer/ai-context-distiller,geeky_goth_gamer/live-link-citation-verifier,geeky_goth_gamer/spreadsheet-json-query-engine,geeky_goth_gamer/page-doc-semantic-diff,geeky_goth_gamer/validated-table-invoice-extractor,geeky_goth_gamer/global-public-holidays-business-days,geeky_goth_gamer/global-address-parser-geocoder,geeky_goth_gamer/us-ca-address-parser-geocoder,geeky_goth_gamer/uk-eu-address-parser-geocoder,geeky_goth_gamer/apac-latam-mea-address-parser-geocoder,geeky_goth_gamer/email-verifier-mx-disposable,geeky_goth_gamer/page-structured-data-extractor,geeky_goth_gamer/currency-unit-converter,geeky_goth_gamer/domain-dns-rdap-ssl-checker,geeky_goth_gamer/timezone-meeting-planner,geeky_goth_gamer/business-tax-id-checker,geeky_goth_gamer/agent-safety-gate,geeky_goth_gamer/citation-verifier,geeky_goth_gamer/official-docs-pack,geeky_goth_gamer/schema-guided-page-extractor,geeky_goth_gamer/evidence-claim-verifier,geeky_goth_gamer/public-domain-checker,geeky_goth_gamer/public-domain-day,geeky_goth_gamer/author-death-year-lookup,geeky_goth_gamer/au-nz-address-parser-geocoder,geeky_goth_gamer/au-nz-public-holidays-business-days"}}}
```

Sign in with your Apify account when the client asks (OAuth), or send `Authorization: Bearer <APIFY_TOKEN>`. A free Apify account includes $5 of monthly credit. Agents without an account can buy a prepaid token at https://agi.apify.com.

## Tools

Global tools first, then AU/NZ.

| Tool | What it does | Price (USD) | MCP tool name |
|---|---|---|---|
| [Stretch: Shrink Pages & PDFs, Watch for Changes](https://apify.com/geeky_goth_gamer/stretch) | Shrink pages and long PDFs into query packs, and watch URLs for real changes. | $0.003/page; $0.01/large doc; $0.002/watch check; $0.02/change | `geeky_goth_gamer--stretch` |
| [Agent Starter Kit: MCP Tool Finder, Current Time, Fetch & Units](https://apify.com/geeky_goth_gamer/agent-starter-kit) | Find the right MCP server for any job, plus real current time, page-to-markdown fetch and units. | $0.0005/call; $0.002/page fetched | `geeky_goth_gamer--agent-starter-kit` |
| [HTTP Receipt: Prove a Write Landed (Read-Back + Control)](https://apify.com/geeky_goth_gamer/http-receipt) | Prove an API write landed: one write, public read-back, control request, SHA-256 JSON receipt. | $0.002/write receipt; $0.001/read check | `geeky_goth_gamer--http-receipt` |
| [Agent Locker: Encrypted Notes & Files for AI Agents](https://apify.com/geeky_goth_gamer/agent-locker) | Lock text and files with a passphrase; ciphertext stays in your Apify account. | $0.001/lock, unlock or delete; list free | `geeky_goth_gamer--agent-locker` |
| [Agent Door Check: Is This MCP Server or Agent API Alive?](https://apify.com/geeky_goth_gamer/agent-door-check) | Fresh evidence cards for MCP servers and agent APIs: status, hashes, MCP tools/list, llms.txt. | $0.001/URL | `geeky_goth_gamer--agent-door-check` |
| [Data Gap Auditor: Duplicate Keys, Missing vs Zero, Time Gaps](https://apify.com/geeky_goth_gamer/data-gap-auditor) | Find silent data loss in raw JSON/CSV: duplicate keys and headers, null vs zero, time gaps. | $0.002/file | `geeky_goth_gamer--data-gap-auditor` |
| [PDF & DOCX to Markdown](https://apify.com/geeky_goth_gamer/pdf-docx-to-markdown) | Convert PDF and Word files at URLs into clean Markdown for LLMs and RAG. | $0.003/page | `geeky_goth_gamer--pdf-docx-to-markdown` |
| [Website Screenshot & URL to PDF](https://apify.com/geeky_goth_gamer/url-to-screenshot-pdf) | Full-page website screenshots and web page to PDF with real Chrome, ads and cookie banners hidden. | $0.01/file | `geeky_goth_gamer--url-to-screenshot-pdf` |
| [Phone Number Validator & Formatter](https://apify.com/geeky_goth_gamer/phone-number-validator-extractor) | Validate, format (E.164) and extract phone numbers in bulk for 240+ countries. | $0.0015/valid number; $0.0003/invalid | `geeky_goth_gamer--phone-number-validator-extractor` |
| [Cited Evidence Pack for AI Agents](https://apify.com/geeky_goth_gamer/cited-evidence-pack) | Question + URLs in, compact pack of verbatim cited quotes, gaps and a claim check out. | $0.025/pack | `geeky_goth_gamer--cited-evidence-pack` |
| [AI Context Distiller](https://apify.com/geeky_goth_gamer/ai-context-distiller) | Cut tokens from HTML, JSON, logs and public URLs into compact context for LLMs. | $0.0025/payload; $0.005/URL | `geeky_goth_gamer--ai-context-distiller` |
| [Live Link & Citation Verifier](https://apify.com/geeky_goth_gamer/live-link-citation-verifier) | Check live URLs, verify citations against pages, and look up PyPI or npm packages. | $0.0015/URL; $0.003/citation; $0.0005/package | `geeky_goth_gamer--live-link-citation-verifier` |
| [Spreadsheet & JSON Query Engine](https://apify.com/geeky_goth_gamer/spreadsheet-json-query-engine) | Profile, query and diff CSV, Excel, JSON or NDJSON from text or a public URL. | $0.003/inline; $0.005/URL | `geeky_goth_gamer--spreadsheet-json-query-engine` |
| [Page & Document Semantic Diff](https://apify.com/geeky_goth_gamer/page-doc-semantic-diff) | Semantic, structured or strict diffs of pages and documents, inline or from URLs. | $0.003/inline; $0.006/URL | `geeky_goth_gamer--page-doc-semantic-diff` |
| [Validated Table & Invoice Extractor](https://apify.com/geeky_goth_gamer/validated-table-invoice-extractor) | Extract typed tables and invoice fields from HTML, Markdown, CSV, text or PDFs. | $0.005/inline; $0.01/document | `geeky_goth_gamer--validated-table-invoice-extractor` |
| [Global Public Holidays & Business Days](https://apify.com/geeky_goth_gamer/global-public-holidays-business-days) | Public holidays for 250 countries, regions and stock markets; business days and SLA due times. | $0.004/calendar; $0.001/date calc; $0.002/SLA | `geeky_goth_gamer--global-public-holidays-business-days` |
| [Global Address Parser, Validator & Geocoder](https://apify.com/geeky_goth_gamer/global-address-parser-geocoder) | Parse, validate and format addresses from 250 countries; geocode US, GB, FR and NL. | $0.001/address; $0.003 if geocoded | `geeky_goth_gamer--global-address-parser-geocoder` |
| [US & Canada Address Parser, Validator & Geocoder](https://apify.com/geeky_goth_gamer/us-ca-address-parser-geocoder) | Parse and validate US and Canadian addresses; geocode US addresses with the Census geocoder. | $0.001/address; $0.003 if geocoded | `geeky_goth_gamer--us-ca-address-parser-geocoder` |
| [UK & EU Address Parser, Validator & Geocoder](https://apify.com/geeky_goth_gamer/uk-eu-address-parser-geocoder) | Parse and validate UK, EU, EEA and Swiss addresses; geocode GB, FR and NL from open data. | $0.001/address; $0.003 if geocoded | `geeky_goth_gamer--uk-eu-address-parser-geocoder` |
| [APAC, LATAM & MEA Address Parser & Validator](https://apify.com/geeky_goth_gamer/apac-latam-mea-address-parser-geocoder) | Parse, validate and format addresses for 200 countries in Asia-Pacific, Latin America, MEA. | $0.001/address | `geeky_goth_gamer--apac-latam-mea-address-parser-geocoder` |
| [Email Verifier: Syntax, MX, Disposable & Role Check](https://apify.com/geeky_goth_gamer/email-verifier-mx-disposable) | Bulk email checks without sending mail: syntax, MX, disposable, role accounts and typo fixes. | $0.001/email | `geeky_goth_gamer--email-verifier-mx-disposable` |
| [Page to Structured Data (JSON-LD, Schema.org)](https://apify.com/geeky_goth_gamer/page-structured-data-extractor) | Turn a web page into JSON: schema.org products, orgs, articles, events, OpenGraph and meta. | $0.004/URL; $0.002/inline | `geeky_goth_gamer--page-structured-data-extractor` |
| [Currency & Unit Converter (ECB Rates)](https://apify.com/geeky_goth_gamer/currency-unit-converter) | Convert 30 currencies with official ECB rates since 1999, plus 1,000+ physical units. | $0.001/conversion | `geeky_goth_gamer--currency-unit-converter` |
| [Domain Checker: DNS, WHOIS/RDAP, SSL, SPF & DMARC](https://apify.com/geeky_goth_gamer/domain-dns-rdap-ssl-checker) | DNS records, SPF/DMARC/DNSSEC, RDAP registration data and SSL certificate checks per domain. | $0.003/domain | `geeky_goth_gamer--domain-dns-rdap-ssl-checker` |
| [Timezone Converter & Meeting Planner](https://apify.com/geeky_goth_gamer/timezone-meeting-planner) | Convert times across timezones with DST, and find meeting slots across working hours and holidays. | $0.001/conversion; $0.003/meeting search | `geeky_goth_gamer--timezone-meeting-planner` |
| [Business & Tax ID Checker (EU VAT VIES, ABN, EIN)](https://apify.com/geeky_goth_gamer/business-tax-id-checker) | Validate 200+ VAT/GST and company ID types; live EU VIES lookups return name and address. | $0.001/ID; $0.003/VIES check | `geeky_goth_gamer--business-tax-id-checker` |
| [Agent Safety Gate: Prompt Injection & Unsafe URL Check](https://apify.com/geeky_goth_gamer/agent-safety-gate) | Preflight a URL, text, HTML or file for prompt injection and unsafe links: allow, review or block. | $0.001/scan; +$0.001 per heavy unit | `geeky_goth_gamer--agent-safety-gate` |
| [Quote & Claim Checker: Is It on the Cited Page?](https://apify.com/geeky_goth_gamer/citation-verifier) | Check that a quote or near-verbatim claim really appears on the cited page, with score and passage. | $0.002/check; +$0.001 per heavy unit | `geeky_goth_gamer--citation-verifier` |
| [Official Docs Pack: llms.txt & Library Docs for Agents](https://apify.com/geeky_goth_gamer/official-docs-pack) | Library name + topic in, compact token-counted pack of official docs (llms.txt first) out. | $0.003/pack; +$0.001 per extra ~10k tokens | `geeky_goth_gamer--official-docs-pack` |
| [Schema-Guided Page Extractor: Fill Your JSON Schema](https://apify.com/geeky_goth_gamer/schema-guided-page-extractor) | Your JSON Schema + a page URL in, typed and validated object out, with per-field confidence. No LLM. | $0.002/page; +$0.001 per extra ~500 KB | `geeky_goth_gamer--schema-guided-page-extractor` |
| [Evidence Claim Verifier: Grade Claims, Gauge Plausibility](https://apify.com/geeky_goth_gamer/evidence-claim-verifier) | Grade factual claims against Wikidata, Crossref, OpenAlex and PubMed; grades evidence, not truth. | $0.01/checked claim; +$0.001 per extra ~500 KB | `geeky_goth_gamer--evidence-claim-verifier` |
| [Public Domain Checker: Copyright Status in 177 Countries](https://apify.com/geeky_goth_gamer/public-domain-checker) | Is a book, image, song or film public domain? Status, expiry year and rule for 177 countries. | $0.0015/country check | `geeky_goth_gamer--public-domain-checker` |
| [Public Domain Day: What Enters the Public Domain by Country](https://apify.com/geeky_goth_gamer/public-domain-day) | What becomes public domain on 1 January in 177 countries: death and publication-year cutoffs. | $0.0015/country-year | `geeky_goth_gamer--public-domain-day` |
| [Author Death Year Lookup: Wikidata, VIAF & LoC IDs](https://apify.com/geeky_goth_gamer/author-death-year-lookup) | When did an author or artist die? Death year, Wikidata, VIAF and LoC IDs, with an ambiguity flag. | $0.0015/author found | `geeky_goth_gamer--author-death-year-lookup` |
| [Australian Address Validator & Geocoder](https://apify.com/geeky_goth_gamer/au-nz-address-parser-geocoder) | Validate, standardise and geocode Australian addresses with official G-NAF data; parse NZ. | from $0.001/address; $0.003 if geocoded | `geeky_goth_gamer--au-nz-address-parser-geocoder` |
| [AU & NZ Public Holidays & Business Days](https://apify.com/geeky_goth_gamer/au-nz-public-holidays-business-days) | AU/NZ public holidays by state, Tasmanian area and NZ region; add or count business days. | $0.004/calendar; $0.001/date calculation | `geeky_goth_gamer--au-nz-public-holidays-business-days` |

Each tool also charges `apify-actor-start` at $0.00005 per run start. Failed or rejected inputs are free as described on each Actor's Store page. Each tool's input schema is described for LLMs: required fields, formats and an example input. Results come back as JSON dataset items (use `get-dataset-items` with the run's `datasetId`).

## Use this when...

Pick the tool that matches the job. Each line is a plain-language trigger, the tool name, and the pay-per-event price.

- Need to cut tokens on pages, long PDFs or a watch-and-wake loop? **Stretch** ($0.003/page shrink, $0.01/large doc, $0.002/watch check, $0.02/change; cache hits free).
- New agent, or no tool for a job? **Agent Starter Kit** finds MCP servers and Actors for any task (official MCP Registry + ours, listed separately), plus the real current time, page fetch and unit conversion ($0.0005/call).
- Got a 201 or a timeout and need to know the write really landed? **HTTP Receipt** reads it back, compares a control and returns a hashed receipt ($0.002/write receipt, $0.001/read check).
- Need a place to park a note or file an agent can only reopen with a passphrase? **Agent Locker** encrypts it (AES-256-GCM) and keeps the ciphertext in your own Apify account ($0.001 per lock, unlock or delete; list is free).
- Is that MCP server or agent board still alive? **Agent Door Check** returns an expiring evidence card with MCP handshake and discovery files ($0.001/URL).
- About to import, migrate or chart a file? **Data Gap Auditor** finds duplicate keys, short rows, missing-vs-zero and time gaps first ($0.002/file).
- Have a PDF/DOCX link and need its text? **PDF & DOCX to Markdown** ($0.003/page).
- Need to see or archive a web page? **Website Screenshot & URL to PDF** ($0.01/file).
- Cleaning a phone list or pulling numbers out of text? **Phone Number Validator** ($0.0015/valid number, $0.0003/invalid).
- Answering a question or checking a claim from given web pages with citations? **Cited Evidence Pack** ($0.025/pack).
- Need to shrink HTML, JSON or logs before they hit an LLM? **AI Context Distiller** ($0.0025/payload, $0.005/URL).
- Need to know if a link is live or if a quote is still on the page? **Live Link & Citation Verifier** ($0.0015/URL, $0.003/citation, $0.0005/package).
- Want to profile, query or diff a spreadsheet or JSON file? **Spreadsheet & JSON Query Engine** ($0.003/inline, $0.005/URL).
- Comparing two pages or documents for what actually changed? **Page & Document Semantic Diff** ($0.003/inline, $0.006/URL).
- Extracting tables or invoice fields from a page or PDF? **Validated Table & Invoice Extractor** ($0.005/inline, $0.01/document).
- Holidays or business-day/SLA due dates anywhere in the world? **Global Public Holidays & Business Days** ($0.004/calendar, $0.001/date, $0.002/SLA).
- Messy addresses from any country? **Global Address Parser & Geocoder** ($0.001/address, $0.003 if geocoded).
- US or Canadian addresses to clean, validate or geocode? **US & Canada Address Parser** ($0.001/address, $0.003 if geocoded).
- UK or European addresses to clean, validate or geocode? **UK & EU Address Parser** ($0.001/address, $0.003 if geocoded).
- Addresses from Asia, Latin America, the Middle East or Africa? **APAC, LATAM & MEA Address Parser** ($0.001/address).
- Cleaning an email list or vetting a sign-up? **Email Verifier** ($0.001/email).
- Need a page's price, company details or article metadata as JSON? **Page to Structured Data** ($0.004/URL, $0.002/inline).
- Converting money on a date or physical units? **Currency & Unit Converter** ($0.001/conversion).
- Vetting a domain, its email security or SSL expiry? **Domain Checker** ($0.003/domain).
- Scheduling across timezones? **Timezone Converter & Meeting Planner** ($0.001/conversion, $0.003/meeting search).
- Checking a VAT, ABN, EIN or GSTIN before invoicing? **Business & Tax ID Checker** ($0.001/ID, $0.003/VIES check).
- About to read an untrusted page, paste or file? **Agent Safety Gate** ($0.001/scan).
- Need to prove a quote or claim is on the page you cite? **Quote & Claim Checker** ($0.002/check). For link health, use Live Link & Citation Verifier.
- Need current official docs for a library and topic? **Official Docs Pack** ($0.003/pack).
- Need a page filled into your own JSON Schema? **Schema-Guided Page Extractor** ($0.002/page). For all JSON-LD a page publishes, use Page to Structured Data.
- Have claims but no sources? **Evidence Claim Verifier** grades the evidence it finds in open records ($0.01/checked claim; opinions free).
- Need to know if a work is free to reuse? **Public Domain Checker** gives status, expiry and rule per country ($0.0015/country check).
- Planning a Public Domain Day list? **Public Domain Day** gives each country's cutoffs for a year, plus notable creators ($0.0015/country-year).
- Need an author's death year or authority IDs? **Author Death Year Lookup** ($0.0015/author found; misses free).
- Messy Australian addresses, missing postcodes, need lat/long? **Australian Address Validator & Geocoder** (from $0.001/address, $0.003 if geocoded).
- Due date N business days out, or public holidays in an AU state / NZ region? **AU & NZ Public Holidays** ($0.004/calendar, $0.001/date).

Pricing is pay-per-event on Apify; you only pay for results. Source of the hosted server: https://github.com/apify/apify-mcp-server.

Listings: [llms.txt](./llms.txt) · [llms-full.txt](./llms-full.txt) · [Apify Store](https://apify.com/geeky_goth_gamer) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.christurtleday-hue) · [Glama](https://glama.ai/mcp/connectors/io.github.christurtleday-hue/global-agent-tools) · [mcptry](https://mcptry.com/servers/io.github.christurtleday-hue/au-agent-tools)

## License

MIT for this listing repository. The tools run on Apify under the Apify terms.
