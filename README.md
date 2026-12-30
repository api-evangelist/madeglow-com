# Made Glow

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

Made Glow is a Florida beauty booking marketplace that connects consumers with independent, state-license-checked hair, nails, makeup, skincare, lash and brow professionals. Customers describe a look or upload a reference photo and Glow AI suggests matching pros, with booking and payment handled in the Android app (iOS coming soon). For developers and AI agents it publishes API docs, an llms.txt, an AGENTS.md, an agent kit on GitHub and a consumer MCP server listed in the MCP Registry as made-glow-consumer.

**Areas:** Company · Beauty · Booking · Marketplace · Consumer · Salon Services · AI Matching · MCP · Florida

## Made Glow on APIs.io

Everything profiled for Made Glow is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/madeglow-com/](https://apis.io/providers/madeglow-com/)** — or go straight to one of the APIs or properties below.

### APIs (14)

- [Made Glow Admin API](https://apis.io/apis/madeglow-com/madeglow-com-admin-api/) — Internal endpoints gated by `x-admin-secret`. Broadcast pushes, send test emails/pushes, list pending Pros.
- [Made Glow AI API](https://apis.io/apis/madeglow-com/madeglow-com-ai-api/) — AI matchmaking + ranked Pro search. Public endpoints — used by both the mobile app and the website command bar.
- [Made Glow Auth API](https://apis.io/apis/madeglow-com/madeglow-com-auth-api/) — Cloudflare Turnstile verification. Pre-flighted before sensitive auth actions (magic-link send, etc.).
- [Made Glow Bookings API](https://apis.io/apis/madeglow-com/madeglow-com-bookings-api/) — Booking lifecycle. Status transitions go through `/bookings/:id/advance-status`.
- [Made Glow Checkout API](https://apis.io/apis/madeglow-com/madeglow-com-checkout-api/) — Stripe payment flows — PaymentIntents, Connect-account creation, and Checkout Sessions.
- [Made Glow Discovery API](https://apis.io/apis/madeglow-com/madeglow-com-discovery-api/) — Public, no auth.
- [Made Glow Maps API](https://apis.io/apis/madeglow-com/madeglow-com-maps-api/) — Server-side Google Maps proxy. Keeps `MAPS_API_KEY` off the client and KV-caches results for cost control.
- [Made Glow MCP API](https://apis.io/apis/madeglow-com/madeglow-com-mcp-api/) — Model Context Protocol servers.
- [Made Glow Notifications API](https://apis.io/apis/madeglow-com/madeglow-com-notifications-api/) — Push token registration and transactional push fan-out.
- [Made Glow Pro API](https://apis.io/apis/madeglow-com/madeglow-com-pro-api/) — The Pro API from Made Glow, for pro.
- [Made Glow Pro signup API](https://apis.io/apis/madeglow-com/madeglow-com-pro-signup-api/) — Beauty Pro onboarding wizard. Each step persists a slice of the application; `/pros/submit` flips status to `pending_review`.
- [Made Glow Uploads API](https://apis.io/apis/madeglow-com/madeglow-com-uploads-api/) — Two-step R2 upload flow — `/uploads/sign` mints a one-shot URL; the client then PUTs raw bytes to `/uploads/put`.
- [Made Glow Webhooks API](https://apis.io/apis/madeglow-com/madeglow-com-webhooks-api/) — Inbound webhooks from Stripe and Checkr. Signature-verified.
- [Made Glow Operational API](https://apis.io/apis/madeglow-com/madeglow-com-operational-api/) — The Operational API from Made Glow, for operational.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Made Glow Agentic Access](https://apis.io/agentic-access/madeglow-com/madeglow-com-agentic-access/)

#### JSON Schema (10)

The data models the API reads and writes.

- [BroadcastAudience](https://apis.io/schemas/madeglow-com/madeglow-com-broadcast-audience/)
- [CheckoutSession](https://apis.io/schemas/madeglow-com/madeglow-com-checkout-session/)
- [JsonRpcRequest](https://apis.io/schemas/madeglow-com/madeglow-com-json-rpc-request/)
- [NlwebAskRequest](https://apis.io/schemas/madeglow-com/madeglow-com-nlweb-ask-request/)
- [NlwebAskResponse](https://apis.io/schemas/madeglow-com/madeglow-com-nlweb-ask-response/)
- [PaymentIntent](https://apis.io/schemas/madeglow-com/madeglow-com-payment-intent/)
- [ProApplication](https://apis.io/schemas/madeglow-com/madeglow-com-pro-application/)
- [PublicPro](https://apis.io/schemas/madeglow-com/madeglow-com-public-pro/)
- [SearchParams](https://apis.io/schemas/madeglow-com/madeglow-com-search-params/)
- [SearchResult](https://apis.io/schemas/madeglow-com/madeglow-com-search-result/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Madeglow Com Context](https://apis.io/jsonld/madeglow-com/madeglow-com-context/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [Made Glow Public Overlay](https://apis.io/overlays/madeglow-com/madeglow-com-public-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Made Glow API Rules](https://apis.io/rules/madeglow-com/madeglow-com-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Made Glow Authentication](https://apis.io/security/madeglow-com/madeglow-com-authentication/)
- [Made Glow Domain Security](https://apis.io/security/madeglow-com/madeglow-com-domain-security/)
- [Made Glow Vulnerability Disclosure](https://apis.io/security/madeglow-com/madeglow-com-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Made Glow Scopes](https://apis.io/scopes/madeglow-com/madeglow-com-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Made Glow Plans Pricing](https://apis.io/plans/madeglow-com/madeglow-com-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Made Glow Rate Limits](https://apis.io/rate-limits/madeglow-com/madeglow-com-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://madeglow.com/)
- [Documentation](https://madeglow.com/docs)
- [Getting started](https://madeglow.com/mcp)
- [API reference](https://madeglow.com/api-docs)
- [Support](https://madeglow.com/docs)
- [Blog](https://madeglow.com/blog)
- [Security](https://madeglow.com/legal/responsible-disclosure)
- [Terms of service](https://madeglow.com/terms)
- [Privacy policy](https://madeglow.com/privacy)
- [GitHub](https://github.com/MadeGlow)

## API Evangelist rating

**Kin Score 69.0** — exemplar · rubric 0.42.1 · scored 2026-12-29

| Facet | Score |
|---|---|
| Discoverability | 83.3 |
| Contract quality | 69.8 |
| Contract governance | 79.1 |
| Operational transparency | 47.1 |
| Developer ergonomics | 78.4 |
| Access clarity | 40.0 |

**Agent readiness 73.0** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | unknown |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | served (partial credit) |
| Idempotency | verified |
| Error Semantics | verified |
| OpenAPI Examples | partial |
| Rate Limit Signal | verified |
| Event Surface Described | — |
| Agent Skills | documented (partial credit) |
| Well Known Catalog | yes |
| Consent Identity | signal |
| Agent Card | conformant |
| Dry Run Mode | yes |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |
| Oss Agent Tooling | na |
| Cli | full |
| Oss License Coverage | na |
| Usage API | na |
| MCP Registry Listing | na |
| Model Metadata | na |

**Regulatory alignment 41.3** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/madeglow-com/](https://apis.io/providers/madeglow-com/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Made Glow: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/madeglow-com/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
