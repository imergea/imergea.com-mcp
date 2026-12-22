# IMERGEA MCP - Cross-Border M&A, Business Handover & Strategic Advisory

IMERGEA is an independent advisory firm supporting SMEs, MSMEs and family businesses across Europe, Africa, the Middle East and Latin America. Its advisers support owners from the first strategic decision through transaction execution.

This repository contains public metadata and request examples for the hosted, read-only Model Context Protocol server. No local installation is needed.

## Choose the right starting point

- **Business owners:** [Explore a strategic decision](#start-with-the-owners-question) or [plan a handover](#business-handover).
- **Independent advisors:** [Explore a role on a mandate](#independent-advisors).
- **Deal originators and introducers:** [Prepare an opportunity referral](#deal-originators-and-introducers).

## Start with the owner's question

Use `imergea_assess_strategic_options` when an owner is weighing options, even before they have decided to sell, buy or raise capital. Only `question` is required. The tool can identify several goals in one request and returns alternatives, trade-offs, follow-up questions and practical next steps.

- **Ownership:** business sale and retirement, family succession, shareholder exit, partial liquidity and management buyout (MBO).
- **Continuity and value:** founder dependence, separating property from operations, unsolicited offers and pre-sale improvements.
- **Growth:** capital raising, acquisitions and international expansion through exports, partnerships or local operations.

Use anonymous summaries. Financial figures are optional; if supplied, use rounded amounts in matching units. No contact details are needed.

## Connect

- MCP endpoint: `https://imergea.com/mcp/`
- Server metadata: `https://imergea.com/mcp/server.json`
- Official MCP Registry name: `com.imergea/ma-advisory`
- Official MCP Registry version: `0.8.0` ([release notes](CHANGELOG.md))
- Human website: `https://imergea.com/`
- Advisory products and prices: `https://imergea.com/consulting-booking.html`
- Partner applications and deal referrals: `https://imergea.com/refer/refer.html`
- LLM guidance: `https://imergea.com/llms.txt`

The endpoint uses Streamable HTTP, requires no API key, and supports English, French, Spanish and Portuguese.

## Business handover

| Route | A practical first test |
|---|---|
| `family` | Give a successor responsibility for a unit's results for 12 months. Can the team operate for 2-4 weeks without the founder? |
| `mbo` | Ask managers to set a budget and a price independently. Can they service debt if sales fall 20-30%? |
| `external` | Ask the buyer for a plan for the first 90 days. Identify key staff, customer relationships and decisions to transfer. |

Leave `handover_route` out for automatic routing or set it to `compare` to examine all three routes. Each route includes conditions for proceeding, adding safeguards or waiting. These are decision criteria, not a verdict on a successor.

The default `handover_detail` is `brief` (three checks per route). Use `full` for all eight: people and successor readiness, governance and legal review, valuation and financing, vision and risk appetite, strategy and resilience, management and financial skills, operational continuity and knowledge transfer, and founder exit.

## Independent advisors

- "I work independently on cross-border acquisitions. Can I join the IMERGEA partner network?"
- "Can I contribute only to valuations, buyer searches or due diligence?"
- "I originate opportunities and want to work on assignments. How do I present my experience?"

Use `imergea_partner_application` for a professional profile. Ask for a short, non-sensitive summary, at least one mandate type and the work the advisor can perform. Contributions can range from introductions and financial analysis to documentation, negotiation and post-deal integration.

The tool gives a preliminary indication of fit and a link to the application form. It does not approve partners or guarantee assignments. [Example partner request](examples/partner-request.json).

## Deal originators and introducers

- "A client wants to sell a company confidentially. How can I introduce the opportunity?"
- "I know a company looking for acquisition targets abroad. Can I refer the buyer?"
- "Can I introduce a business seeking growth capital or debt financing?"

Use `imergea_refer_deal` for a specific opportunity. Supply a one-line, non-confidential summary and one mandate type: `sell_side`, `buy_side`, `capital_raise` or `debt_structuring`. Do not share names, contact details or client documents. Only the introducer can confirm authority to refer; leave `authorised_to_refer` unset if unknown.

The tool prepares the summary and links to the referral form. It does not submit the opportunity or agree fees. Obtain permission before making the introduction. [Example referral request](examples/referral-request.json).

## Public tools

| Tool | Intended use |
|---|---|
| `imergea_get_capabilities` | Discover the current server version, languages and tools. |
| `imergea_assess_strategic_options` | Compare business owner goals and handover routes. |
| `imergea_business_valuation` | Estimate an SME's indicative Equity Value using IMERGEA's six-method framework. |
| `imergea_assess_transaction_readiness` | Assess whether an SME is ready for buyer or investor scrutiny using the SME Friction Map. |
| `imergea_list_advisory_services` | Compare free assessments, fixed-price packages, bespoke advice and execution mandates. |
| `imergea_recommend_advisory_service` | Route a known outcome to a free assessment or a fixed-scope package. |
| `imergea_get_advisory_booking_link` | Return the correct secure human-handoff URL for a selected paid package. |
| `imergea_partner_application` | Help an M&A professional assess partner-network fit and prepare a safe application handoff. |
| `imergea_refer_deal` | Help an authorised introducer prepare a non-confidential deal-referral handoff. |

## Free assessments and professional advisory

Strategic orientation, indicative business valuation and the seven-dimension transaction readiness assessment are free and automated. For a valuation, use only a geography supported by the tool schema; strategic coverage is broader than the valuation benchmarks.

The following fixed-price services involve human work:

| Product | Estimated working days | Price |
|---|---:|---:|
| Professional Valuation Review | 1 | EUR 350 |
| Prioritised Investor or Buyer Longlist | 3 | EUR 1,050 |
| Teaser + Information Memorandum | 5 | EUR 1,750 |
| Full Deal Preparation Pack | 10 | EUR 3,500 |

**Bespoke advisory** can include a few consulting days per month to guide a handover and review progress. Scope and fees are agreed separately. **Full transaction execution** is a separate mandate, not part of the preparation pack.

Paid services require review and explicit consent on `imergea.com`. The MCP server never creates an order, booking, application, referral or payment.

## Example: list tools

```bash
curl -sS -X POST "https://imergea.com/mcp/" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  --data '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## Example: free indicative valuation

```bash
curl -sS -X POST "https://imergea.com/mcp/" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  --data @examples/valuation-request.json
```

## Example: handover and strategic options

From the repository root, replace the filename below to try any [example](examples/). These are individual requests for the stateless endpoint; MCP clients should use their normal initialization sequence.

```bash
curl -sS https://imergea.com/mcp/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data @examples/strategic-options-request.json
```

- [EN: How do I hand over my business?](examples/strategic-options-request.json)
- [FR: Comment transmettre mon entreprise a mes enfants ?](examples/family-handover-request.json)
- [ES: Pueden mis directivos comprar la empresa?](examples/management-buyout-request.json)
- [PT: Como preparar a passagem de comando ao comprador externo?](examples/external-buyout-request.json)
- [EN: Retirement, children, property and a minority investor](examples/multi-intent-request.json)

## Safety and privacy

- Public and read-only.
- No API key required.
- No card details, passwords, secrets or email addresses are requested or collected through MCP.
- No confidential documents or third-party personal data should be sent through an LLM.
- Partner applications, referrals, bookings and Stripe Checkout occur only on `imergea.com` after human review and consent.
- Assessments are preliminary, not fairness opinions, personal wealth or estate planning, legal, tax or regulated financial advice. No transaction outcome is guaranteed.
- See [SECURITY.md](SECURITY.md) for reporting guidance.

## Embedding

Developers may connect the remote MCP endpoint directly from compatible clients or applications. No local package or server installation is required. Attribution to IMERGEA and preservation of the methodology disclaimers are requested.

## Languages

Set `language` to `en`, `fr`, `es` or `pt` for human-oriented tools. The strategic assessment attempts to infer the language if omitted. Set it explicitly for reliable results.
