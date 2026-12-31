# Tagmaps

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Tagmaps is a privacy-control and release-testing platform for Google Tag Manager. It checks every GTM container version against privacy rules (consent, CMP, GPC and regional policies such as GDPR, CCPA, UK GDPR and LGPD) before publish, scans live websites to inventory tags, vendors and requests, and lets only compliant changes go live. Developers can automate it through the Customer API v1 (documented with an OpenAPI 3.1 specification), a CLI, and a hosted remote MCP server for AI assistants.

**Areas:** Company · Privacy · Compliance · Google Tag Manager · Consent Management · Website Scanning · Tag Management · MCP

## Tagmaps on APIs.io

Everything profiled for Tagmaps is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/tagmaps-io/](https://apis.io/providers/tagmaps-io/)** — or go straight to one of the APIs or properties below.

### APIs (8)

- [Tagmaps Hosted Remote MCP Server](https://apis.io/apis/tagmaps-io/hosted-remote-mcp/) — Hosted Remote MCP server that connects AI assistants (Claude, ChatGPT, Cursor and others) to Tagmaps workflows, with OAuth browser sign-in; a public MCP…
- [Tagmaps GTM Controller API](https://apis.io/apis/tagmaps-io/tagmaps-io-gtm-controller-api/) — Read-only Google Tag Manager Controller connections, candidate runs, and publish audits.
- [Tagmaps Identity API](https://apis.io/apis/tagmaps-io/tagmaps-io-identity-api/) — Inspect the authenticated API key and bound tenant context.
- [Tagmaps Results API](https://apis.io/apis/tagmaps-io/tagmaps-io-results-api/) — Read Run Results, detailed Findings, Fix Plans, Scan Inventories, and individual Test Results.
- [Tagmaps Runs API](https://apis.io/apis/tagmaps-io/tagmaps-io-runs-api/) — Estimate credit cost, start, and track asynchronous Test Plan Runs and Discovery Scans.
- [Tagmaps Test Plans API](https://apis.io/apis/tagmaps-io/tagmaps-io-test-plans-api/) — Discover, create, update, and delete Test Plans, Test Definitions, and Proxy Locations.
- [Tagmaps Usage API](https://apis.io/apis/tagmaps-io/tagmaps-io-usage-api/) — Inspect authoritative tenant Credit balance and usage.
- [Tagmaps Websites API](https://apis.io/apis/tagmaps-io/tagmaps-io-websites-api/) — Manage saved Websites and Test Plan assignments.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Tagmaps Agentic Access](https://apis.io/agentic-access/tagmaps-io/tagmaps-io-agentic-access/)

#### JSON Schema (6)

The data models the API reads and writes.

- [CallerIdentityResponse](https://apis.io/schemas/tagmaps-io/tagmaps-io-caller-identity-response/)
- [CreateTestPlanRequest](https://apis.io/schemas/tagmaps-io/tagmaps-io-create-test-plan-request/)
- [EstimateRunResponse](https://apis.io/schemas/tagmaps-io/tagmaps-io-estimate-run-response/)
- [RunFindingsResponse](https://apis.io/schemas/tagmaps-io/tagmaps-io-run-findings-response/)
- [UpdateTestPlanRequest](https://apis.io/schemas/tagmaps-io/tagmaps-io-update-test-plan-request/)
- [UsageResponse](https://apis.io/schemas/tagmaps-io/tagmaps-io-usage-response/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Tagmaps Io Context](https://apis.io/jsonld/tagmaps-io/tagmaps-io-context/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [Tagmaps Customer Api V1 Overlay](https://apis.io/overlays/tagmaps-io/tagmaps-io-customer-api-v1-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Tagmaps API Rules](https://apis.io/rules/tagmaps-io/tagmaps-io-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [Tagmaps Authentication](https://apis.io/security/tagmaps-io/tagmaps-io-authentication/)
- [Tagmaps Domain Security](https://apis.io/security/tagmaps-io/tagmaps-io-domain-security/)
- [Tagmaps Trust Center](https://apis.io/security/tagmaps-io/tagmaps-io-trust-center/)
- [Tagmaps Vulnerability Disclosure](https://apis.io/security/tagmaps-io/tagmaps-io-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Tagmaps Scopes](https://apis.io/scopes/tagmaps-io/tagmaps-io-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Tagmaps Plans Pricing](https://apis.io/plans/tagmaps-io/tagmaps-io-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Tagmaps Rate Limits](https://apis.io/rate-limits/tagmaps-io/tagmaps-io-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://tagmaps.io/)
- [Documentation](https://docs.tagmaps.io/)
- [Getting started](https://docs.tagmaps.io/getting-started/)
- [API reference](https://docs.tagmaps.io/api-and-cli/api-reference/)
- [Pricing](https://www.tagmaps.io/pricing)
- [Sign up](https://www.tagmaps.io/freetrial)
- [Support](https://www.tagmaps.io/contact)
- [Security](https://www.tagmaps.io/security)
- [Compliance](https://www.tagmaps.io/security)
- [Terms of service](https://www.tagmaps.io/tos)
- [Privacy policy](https://www.tagmaps.io/privacy)

## API Evangelist rating

**Kin Score 71.6** — exemplar · rubric 0.42.1 · scored 2026-12-31

| Facet | Score |
|---|---|
| Discoverability | 71.7 |
| Contract quality | 64.8 |
| Contract governance | 79.1 |
| Operational transparency | 35.2 |
| Developer ergonomics | 76.0 |
| Access clarity | 71.9 |

**Agent readiness 59.5** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | unknown |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | served (partial credit) |
| Idempotency | verified |
| Error Semantics | verified |
| OpenAPI Examples | — |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | — |
| Agent Skills | documented (partial credit) |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | partial |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |
| Oss Agent Tooling | na |
| Cli | full |
| Oss License Coverage | na |
| Usage API | yes |
| MCP Registry Listing | na |
| Model Metadata | na |

**Regulatory alignment 45.9** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/tagmaps-io/](https://apis.io/providers/tagmaps-io/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Tagmaps: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/tagmaps-io/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
