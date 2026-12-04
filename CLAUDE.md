# Flaky Crust — Project Context

## About
"Flaky Crust" (codename; product name TBD) is a unified procurement console for **industrial distributors**. One login → search every manufacturer at once → see *your* tier-specific price, live stock, lead time, and ship-from location. Kills the log-into-50-portals / phone-tag workflow that runs this archaic industry.

- **Principals:** Bryce Morgan, Braydn Jones, Matt Flake (Industrial Supply — the industry insider who sourced the idea).
- **Beachhead customer:** Industrial Supply (Salt Lake City). Beta there, fine-tune, then sell to the ~15 other distribution verticals (electrical, plumbing, flooring, paint, etc.).
- **The hard problem:** tiered pricing is per-distributor-per-manufacturer → no public dynamic feed can show a distributor their real price. v1 = hybrid (live API where it exists, one-time per-brand login where it doesn't). See [docs/PRD.md](docs/PRD.md) §5.
- **Codename origin:** Matt's last name is Flake.

## Tech Stack
- Prototype: single-file static HTML/CSS/vanilla-JS ([prototype/index.html](prototype/index.html)). No build.
- Connectors: plain ES modules, zero dependencies, Node's built-in test runner. No framework chosen yet — the app stack decision still waits on the feasibility matrix, but the connector layer does not need it.

## Repo layout
- `docs/` — PRD + call notes (source of truth for the concept)
- `connectors/` — one interface, one module per manufacturer ([connectors/README.md](connectors/README.md))
- `bin/` — `quote.js`, prices a part list against a live connector
- `prototype/` — clickable demo

## Session Log

### 2026-12-04 — Pitch leads with finding the part; Matt and Braydn updated

- **Pitch corrected:** Matt's main pain on the first call (2026-07-20) was seeing what manufacturers have: stock, price, lead time and ship-from. Price alone is too narrow. The line is now "Who has it, what's your price, and when will it arrive? One search answers all three."
- **Sent:** the review page went by text to Matt and Braydn, one text each. Matt was asked again for 20 to 50 Milwaukee, DeWalt and 3M parts.
- **Gap:** search by product name works only in the demo. It is now proposed for v0.2.
- **Pick up next:** build v0.2 when Matt's parts arrive.

### 2026-12-03 — Revived for a Braydn review; Matt's contact is open to a look

- **Why now:** Braydn asked to review Industrial Supply on 3 Dec (3:45 PM call). The repo had been quiet since 13 Oct.
- **News since the last entry (group text, 4 Nov):** Matt spoke to a contact at Industrial Supply on 2 Nov. Matt says the contact "is good to check out what we got" and "likes the idea a lot." Name and role are unknown. Braydn wants an internal QA first. Bryce said he would build v0.2. **v0.2 is not started.**
- **Shipped:** the demo on https://onecounter.co showed October arrival dates. They now count business days from today. Deployed.
- **Not received from Matt (checked texts and the gullstack mailbox only):** the 20 to 50 line part list, the contact's name, the SBD EDI 846 answer. On 14 Oct he was also waiting on 3 more brand logins.
- **The live site is sample data.** Only Milwaukee has a connector. DeWalt and 3M were checked by hand on 13 Oct.
- **Pick up next:** get the part list, build the DeWalt and 3M connectors, run the list for v0.2, then meet Matt's contact.

### 2026-10-13 (later) — Product named Onecounter; first site built

- **Name picked by Bryce: Onecounter.** Shortlist was Tierline, Onecounter, Partyard, Quoteyard. Clean `.com`s are all taken; `onecounter.co` and `onecounter.io` looked free on 13 Oct (recheck before buying). Nothing bought yet.
- **Site v1:** `site/index.html` (static, one file). Hero is a working search demo with sample prices and a quote sheet you can copy. Sections: the 50-portal problem, how it works, what every line shows, logins stay yours, three-brand pilot.
- **Preview (private):** https://claude.ai/artifact/DAadvokxP2BM5UdjgvKz4V
- **`noindex` on purpose.** The page names Milwaukee, DeWalt and 3M. Keep it unindexed until the manufacturer permission question is settled.
- **Contact address `hello@onecounter.co` is a placeholder.** It works only after the domain is bought and mail is set up.
- **EDI ask narrowed:** Matt asks SBD for the 846 only (stock count). We already see price, so the 832 waits with the permission question.
- **LIVE at https://onecounter.co** (and www). Bryce bought the domain on Vercel. Vercel project `onecounter`, team salty-caddie, deployed from `site/` (`cd site && vercel deploy --prod --scope salty-caddie --yes`). Still `noindex`. Pilot email shows bryce@hoodoo.ventures until mail on onecounter.co is set up.
- **Hoodoo:** Onecounter is listed at hoodoo.ventures/ventures/#onecounter as coming soon.
- **Pick up next:** set up email on onecounter.co; Bryce's site edits; then the items in the entry below.

### 2026-10-13 — DeWalt and 3M both verified live; three brands in hand

- **The logins were in Bryce's personal Gmail all along.** Matt emailed DeWalt + 3M logins to `brycedmorgan@gmail.com` on 2026-10-06 (subject "Log ins"). Bryce replied "On it" and nothing moved for a week. Braydn asked about them 2026-10-13. Passwords are in that email in plain text; move them to the vault and change them.
- **DeWalt verified.** SBD365 is Salesforce B2B Commerce. Scope is the SLC head office (BR01, "All"), not a branch. "Get Price" runs a live SAP simulation and returns price **plus ship-from DC, schedule date and pending-quantity flag**. First brand that answers "from where, by when." Details in [docs/CONNECTOR_ACCESS_LOG.md](docs/CONNECTOR_ACCESS_LOG.md).
- **Two caveats:** only one price field comes back, so "net vs list" is not yet proven; and pricing is one SKU per simulation, so a 50-line quote is 50 calls.
- **Blocked on purpose:** the auto-mode classifier refused a scripted replay of SBD's private pricing endpoint. Get written OK from the SBD rep before building connector #2.
- **3M verified, and it is the best rail of the three:** list AND net side by side, an on-hand count, lead time in working days, delivery date to a chosen ship-to, batched REST calls. Parent scope: 109 ship-tos (Industrial Supply branches plus customer job sites; that list stays out of this public repo). Details in the access log.
- **Group text sent (verified in chat.db):** DeWalt update, then Matt's reply: his outside SBD rep forwards setup to corporate. Asked Matt to have the rep send corporate two questions: EDI 832/846 for distributors, and OK to pull pricing from SBD365 automatically. Later narrowed: Matt asks SBD for the **EDI 846 only** (stock count). The portal already gives price, so the 832 adds no data and waits with the permission question.
- **Pitch page published (private):** https://claude.ai/artifact/FsuWN6yHtMT5MLofmRDNr9 (what it does today across 3 brands, the path to a paid pilot, four asks of Matt). No prices or customer names. Bryce must share it before Matt/Braydn can open it.
- **Group text 3 (verified):** 3M result; dropped the SBD permission ask for now (EDI question only); asked Matt for a 20 to 50 line real part list and who approves a pilot. Reasoning: on-demand pricing at human speed on Matt's own login is low risk for a demo; bulk scheduled pulls risk the manufacturer shutting off Industrial Supply's login. Get OK or EDI files before selling to other distributors.
- **Pick up next:** (1) read 3M's "Price Report" and "Electronic Order Entry" pages for an EDI/export path; (2) Matt names the SBD rep, and we ask for written OK plus EDI 832/846; (3) check one DeWalt price against an Industrial Supply invoice for net vs list; (4) test a quantity above stock; (5) the third requested brand.

### 2026-09-09 — Plan + asks texted to Matt and Braydn (13 days of silence broken)

- **Status check first, and it was flat.** Repo clean at the 8/26 commit, Notion last edited 8/26, no email reply from Matt since the two drafts went to him 8/26, and the group text silent since 8/25. Nothing had moved in 13 days. The Connector Feasibility Matrix passed **49 days open** (asked 21 July).
- **Read on it:** 49 days is not a delay, it is an answer about capacity. Matt does this around a full-time account-manager job. Stop re-asking for homework; make the ask small enough to answer on a phone keyboard.
- **Sent two iMessages to the group** (chat `any;+;51e142cc108640c48d7395ee4bd8847b`; Braydn 801-400-8617, Matt 801-502-2680) at 14:54 on 2026-09-09. Verified in `chat.db`: both rows present, `is_from_me=1`, `is_sent=1`, `error=0`. Note `is_delivered` reads 0 on outgoing rows in this database generally — it is not a usable signal, do not treat it as failure.
- **Message 1 — the plan in writing.** Price first (stock and lead time come from EDI, not the portals); three brands not fifty (Milwaukee done, DeWalt and 3M next); the three things every brand needs (work-email login, parent scope, named rep) named as the real work *and* the moat; then a priced demo to whoever owns the yes. Speed claim kept to a fact we can defend: Milwaukee's connector took one working session once the login worked.
- **Message 2 — five asks, each answerable in one line.** (1) top 10 brands by spend, **names only, no dollar figures**; (2) rep name + email for DeWalt and 3M; (3) did the Olivia parent-scope email go out, yes/no; (4) did the Milwaukee CX account-move note go out, yes/no; (5) one EDI 846/832 question written so Matt can **forward it** to whoever runs the ordering system. Plus, unpressured, the name of who can approve a paid pilot.
- **Deliberately cut:** no phone call (Bryce's call — he does not want one), no deadline, no mention of the 49 days, and the full top-50 spend list shrank to ten brand names. A text with six heavy asks gets zero answers.
- **Pick up next:** wait for Matt's replies and log them per-brand in `docs/CONNECTOR_ACCESS_LOG.md`. The moment DeWalt or 3M logins exist, build those two connectors against `connectors/interface.js` — three brands on one contract is the proof it generalizes. Still unstaged: a Milwaukee bearer token for the one untested piece, the connector's HTTP layer.


### 2026-08-26 (PM) — Connector #1 is built and tested

- **Shipped:** [connectors/interface.js](connectors/interface.js) (the contract), [connectors/milwaukee/index.js](connectors/milwaukee/index.js) (connector #1), [connectors/milwaukee/index.test.js](connectors/milwaukee/index.test.js) (9 tests, all passing), [bin/quote.js](bin/quote.js) (CLI), `.env.example`, [connectors/README.md](connectors/README.md). Plain ES modules, **zero dependencies**.
- **Two rules the interface enforces, not just documents:** every line carries `source`, `scope` and `asOf`; and **what we do not have is `null`, never `0`** — `onHand: 0` tells a rep the shelf is empty, which Milwaukee never actually said. There is a test for it.
- **Handles the traps the portal taught us:** SKUs normalize by stripping separators (`2767-20` → `276720`); superseded parts return under a *different* part number with a transition flag and are surfaced as an explicit warning rather than quoted silently; net price is read from the service even on lines where the UI blanks the price column; 50 SKUs per request with backoff on 429/5xx; a 401 raises `AuthError` telling you the token expired instead of returning an empty list.
- **Auth is caller-supplied and never stored.** `MILWAUKEE_TOKEN` / `MILWAUKEE_SITE` come from the environment. The module reads no credential store, logs no token, persists nothing. `.env` is gitignored; this repo is public.
- **Test fixtures are the real 2026-08-25 response shape with prices replaced by round stand-ins** — the real figures are Industrial Supply's.
- ⚠️ **Run the test FILE, not the directory.** `node --test connectors/milwaukee/` reports "1 test, 1 pass" and silently runs none of the nine. `node --test connectors/milwaukee/index.test.js` is correct. Verified the suite actually bites by mutating `onHand: null` → `0` and watching it fail.
- **Validated against live data, same day.** Ran a second real batch through the portal in Bryce's session (4 parts, Spanish Fork) and fed the captured response through the connector: **8/8 mapping checks pass** — `instock` → `in_stock`, `discontinuedoutofstock` → `discontinued`, net price survives a discontinued line, no line invents an on-hand count, every line stamped with source/scope/asOf.
- **The control held.** 2767-20 returned identical list and net figures to the 8/25 capture. The data is stable and the first read was not a fluke.
- **Two new facts:** `instock` is the third `stockStatus` value (now covered by a test), and `errorFlags` does populate — `["Discontinued"]` — where it was empty on everything seen 8/25.
- **Still untested end-to-end:** the connector's own HTTP layer (auth header, retry, real 50-SKU batching over the wire). That needs a bearer token nobody has staged. The mapping — the part most likely to be wrong — is now confirmed against live data.
- **Pick up next:** run one real 50-SKU batch once a token is to hand; then 3M VCOM and DeWalt against the same interface — three brands on one contract is the proof it generalizes.

### 2026-08-26 — Session close: connector #1 shipped, outreach sent, roadmap re-cut

**Where this stands for whoever picks it up cold:** the biggest technical risk in the project is retired. A distributor's real tier net price *is* retrievable programmatically from a manufacturer with no published API — proven at Milwaukee, twice, with a stable control. Connector #1 is written, tested and validated against live data. **Nothing is blocked on code.** Everything is blocked on Matt: the feasibility matrix (open since 21 July), the EDI answer, and a named internal owner at Industrial Supply.

- **[docs/ROADMAP.md](docs/ROADMAP.md) re-cut** against what we learned: Phase 0 gains two items that were never in the plan — **per-brand access administration** (~50 rep conversations, the real long pole, and the moat) and **a named internal sponsor** (was Phase 3, now a Phase 0 blocker). Phase 1's connector framework is marked done. Risk register gains three measured risks and the ToS row is now fact, not assumption.
- **The scope correction worth re-reading:** the PRD promises price + stock + lead time + ship-from. Brand #1's best-case rail gives price exactly, stock coarsely, and lead time / ship-from **not at all**. Lead with price; source inventory from a second rail. Do not demo on-hand numbers we cannot source.
- **Two emails sent to Matt** (`bryce@gullstack.com` → `mflake@indsupply.com`, both confirmed `SENT`): the Olivia parent-scope draft, and the Milwaukee CX draft to move the Connect account off Bryce's personal address. Both go out **from Matt**, not Bryce.
- **Open with Matt, all three unanswered:** who internally owns the yes; which 3–5 small/old-software vendors he'll pull logins from (pick ones they buy real volume from); confirmation both emails went out.
- **⚠️ Housekeeping:** a Milwaukee bearer token was exposed in a session screenshot 2026-08-26 and left to expire unused. Not reused, not written to disk. The HTTP-layer test it would have enabled remains a known gap — say so, don't imply it's covered.

### 2026-08-26 — Outreach sent to Matt; Milwaukee account-email fix is open

- **Sent (from `bryce@gullstack.com` → `mflake@indsupply.com`, confirmed `SENT`):** the Olivia scope-up draft for Matt to fire from his work address, the disclosure that the Connect signup ran on Bryce's email, and the "who at Industrial Supply owns the yes" question. One email, not three.
- **⚠️ Open and unresolved — telling Milwaukee about the wrong signup email.** Two blockers: (1) we do not know which Bryce address the Connect account is actually under — it is **not** in the mailbox the Gmail connector reads, so it cannot be named credibly or sent from; (2) **recommendation is that this come from Matt, not Bryce.** A distributor asking their vendor to move an account to the right internal address is routine. An outside party telling Milwaukee they created an account on a distributor's portal routes to Olivia and the channel team, and lands on Matt. Matt was given both options and asked to choose.
- **Blocked by the sandbox, handed to Bryce:** sending iMessage via `osascript`, and adding the `Bash(osascript *)` permission rule that would enable it. The classifier refuses self-granted permissions — correct behavior. Bryce edits `~/.claude/settings.json` himself.
- **Pick up next:** (1) which address holds the Milwaukee account; (2) Matt's answer on who sends the Milwaukee note; (3) Matt's answer on the internal sponsor — it gates the programmatic-access ask at every brand; (4) build the Milwaukee connector; (5) still open since 7/21, the Connector Feasibility Matrix.

### 2026-08-25 — Milwaukee access is LIVE, and it has a JSON API

- **Trigger:** Milwaukee emailed "account setup complete" for the ship-to site. Bryce logged in and asked whether it helps. It helps a lot.
- **Verified by logging in** (not by reading a banner): dashboard shows real Industrial Supply order history back to 2023, and Check Price returns live numbers.
- **Answer to question #1 — our tier net price IS visible.** The pricing response carries `unitPrice` (list) and `netPrice` (Industrial Supply's net) side by side on every line. That is the fact the entire product rests on, and Milwaukee just hands it over. Figures stay in the vault; this repo is public.
- **The big finding — Milwaukee is not a scrape.** The portal is a thin SPA over a clean JSON service at `/capi/v1/`, Auth0 bearer token, role `Connect_USCAN_Distributor`. `POST /capi/v1/quick-quote/{siteNumber}` takes a **batched SKU list** and returns 25 fields per line — price, net price, stock status, supersession. Connector #1 is days of work, not weeks. Full endpoint + payload shapes in [docs/CONNECTOR_ACCESS_LOG.md](docs/CONNECTOR_ACCESS_LOG.md).
- **The gap — availability is a flag, not inventory.** `stockStatus` is a coarse enum (`backorder`, `discontinuedoutofstock`) plus a mostly-null `recoveryDate`. **No on-hand quantity, no per-DC breakdown, no ship-from.** Milwaukee answers "can I get it," not "how many, from where, by when." Do not promise "live stock" in a demo on this brand's data.
- **Build against the API, never the page:** the UI leaves the price column blank on discontinued lines while the JSON returns `netPrice` for them anyway.
- **⚠️ Scope confirmed, and it is worse than assumed.** The ship-to picker returns **exactly one** account — **Spanish Fork, UT**, not the Salt Lake City head office (SLC is only the bill-to). Two searches (`industrial`, `2000`) both return that single site. The 8/23 warning was right and is now measured.
- **Also shipped (same day):** [docs/WHAT_WE_NEED.md](docs/WHAT_WE_NEED.md) — the full requirements list (what we need from Matt / from each manufacturer / from Industrial Supply as a company / from ourselves / legal-commercial), a viability re-read, and sequenced next steps by owner. Shareable version for Braydn + Matt: https://claude.ai/code/artifact/5dbf2170-0b3e-41b7-ae59-59b6f5ade97b
- **Viability call:** UP. The existential question ("can a distributor's real tier price be pulled programmatically?") is answered yes at brand #1. **The bottleneck moved from engineering to access administration** — every brand needs an account on the distributor's domain, at parent scope, blessed by a named rep. That is 50 rep conversations, it is the long pole, and it is also the moat: anyone can write the connector, almost nobody can open 50 manufacturer accounts.
- **New risk surfaced:** the PRD promises price + stock + lead time + ship-from. Brand #1's *best-case* rail gives price exactly, stock coarsely, and lead time / ship-from **not at all**. Recommendation: **lead with price** (provable today) and source inventory from a second rail (EDI 846 or their ERP). Do not demo on-hand quantities we cannot source.
- **Legal check (done, not assumed):** Milwaukee's public terms carry **no** anti-bot / anti-scraping / automated-access clause. They *do* reserve commercial exploitation to what is "expressly permitted ... in writing" — so get written blessing from Olivia in the same email as the parent-account ask. Caveat: that's the public site's legal page; a separate signed distributor agreement may exist.
- **Pick up next:** (1) **Olivia — Customer Master Buyer Contact Request at parent level**, and ask in the same message whether a DC-level availability feed or EDI 846/832 exists; (2) write the Milwaukee connector as a thin client over `/capi/v1/quick-quote` and prove a 50-SKU batch; (3) 3M VCOM + DeWalt logins, same treatment; (4) still open since 7/21 — Matt's Connector Feasibility Matrix.

### 2026-08-23 — First real manufacturer access: Milwaukee Connect requested

- **Trigger:** Braydn forwarded (8/18) the Milwaukee chain — Matt asked his Milwaukee TM Joseph Lisa for a login 8/3, routed to Olivia Crowley (Industrial Channel TM, UT), who sent a Create Account link + a distribution account number. Bryce ran the signup today.
- **State:** account created on Matt's *work* email (`mflake@indsupply.com`). Milwaukee Connect returned **"Ship-To Site Number Required"**; submitted the account number → *"Success! You can expect access within the next few days."* Portal says approval/activation is **2–3 business days**. **Re-check on/after 2026-08-26** — a success banner is a receipt, not access.
- **Shipped:** [docs/CONNECTOR_ACCESS_LOG.md](docs/CONNECTOR_ACCESS_LOG.md) — per-brand record of access we actually hold (vs. the feasibility matrix, which records what rail *could* exist). Status key: none / requested / portal / feed / api. **No account numbers or credentials in this repo** — it's public; those stay in the vault.
- **⚠️ Scope finding (the thing to act on):** we requested **one** ship-to-site number. Milwaukee's own help text says access to **all** ship-to-sites under a **Parent Account** requires the rep to issue a **Customer Master Buyer Contact Request**. Industrial Supply is multi-branch — a single-site login shows one counter's price/stock, which demos fine and aggregates wrong. **Ask Olivia for the parent-level Customer Master Buyer Contact Request now**, in the same thread; it's the slower request and doesn't conflict with the pending one.
- **Also flag to Olivia:** her email said *"distribution account number"*; the portal form asks for a *"ship-to-site account number."* If those are different objects in Milwaukee's system, the pending request quietly comes back denied in a few days.
- **Why this brand matters beyond Milwaukee:** it's connector #1, so it's the template. When access lands, answer five questions in the feasibility matrix — is our **tier net price** visible (not list)? is **live stock** visible and at what granularity? is there an **EDI 846/832 option** (ask Olivia; don't infer "no" from the UI)? is there a **documented API**? what do the **request/response shapes** look like on the wire?
- **Pick up next:** (1) send the Olivia parent-account ask; (2) verify Milwaukee access 8/26; (3) same treatment for 3M VCOM + DeWalt, the other two logins Matt has; (4) still open since 7/21 — Matt's Connector Feasibility Matrix (top ~50 by spend) and the inside-sales click-path session.

### 2026-07-21 — AI outreach agent idea + Braydn/Matt update

- **Bryce's idea:** a dedicated AI-operated email + phone number that auto-calls/emails **phone-only manufacturers** for SKUs/stock/price/lead-time, plus a **services arm** to help distributors on bad/no systems upgrade *onto our platform.*
- **Assessment:** strong — it closes the last rung of the connector ladder (phone-only dead-end → real connector) and automates a job Industrial Supply already pays humans to do. Refinement: **email/text-first, voice as fallback** (cheaper, auditable, no IVR/hold). Hard guardrail: **verbatim capture + source/as-of/confidence**, never model-paraphrased numbers. Compliance: per-state AI-call disclosure + recording consent (Utah one-party, but callee may be two-party).
- **Cost (rough):** voice ~$0.05–0.15/min → ~$0.20–0.75/completed call; numbers ~$1–2/mo; email agent ~fractions of a cent/msg; build = weeks on Vapi/Bland/Retell + Twilio. Few-hundred lookups/day ≈ $50–200/day agent cost vs. a salaried caller.
- **Monetization:** raises base SaaS value; metered call/email add-on (where usage-pricing finally fits); "get you off the phones" managed tier; upgrade/migration services (highest margin + moat = become their system of record); build-once-monetize-across-tenants.
- **Shipped:** [docs/AI_OUTREACH_AGENT.md](docs/AI_OUTREACH_AGENT.md) + README link. Slots into Phase 2 (build after the clean-data core is proven), tagged in the Phase 0 matrix as "AI-agent candidates."
- **Also:** drafted the Braydn + Matt update message (in chat) covering the plan/roadmap/Q&A + this idea + the prototype link. Prototype Artifact URL: https://claude.ai/code/artifact/61a1e1fe-db7c-40fd-84ef-5b7815066413
- **Open:** confirm what "quo.com" refers to (specific tool?) to price against. Whether to send the update via iMessage/email (held — needs Bryce's go + their contacts).
- **Matt's reaction (positive):** "I like it! Let me see if I can get some numbers today and some logins as well." → he's pulling the feasibility data + real manufacturer portal logins. Curious about the "no system in place" services arm — **parked, talk later** (do NOT push it yet).
- **Shipped in response:** [docs/connector-feasibility-matrix.template.csv](docs/connector-feasibility-matrix.template.csv) (blank template, seeded w/ known manufacturers; **real spend stays in a PRIVATE copy, never in this public repo**) — also sent to Bryce as a file to drop into Google Sheets + share with Matt.
- **⚠️ Credential-handling guidance given:** Matt's logins must NOT go in group text / email / the public repo. Recommend a shared 1Password vault ("Flaky Crust — Manufacturer Logins") or Matt → Bryce direct → vault. At build time, secrets in a runtime secrets manager, never committed. (Echoes the CW public-repo token-leak lesson.)

### 2026-07-20 (PM) — Plan, roadmap, and answers to Braydn's concerns

- **Trigger:** Bryce asked for "a plan and a roadmap and to address Braydn's concerns and questions" (+ yes to publishing the prototype as a shareable Artifact link).
- **Shipped (this repo):**
  - [docs/ROADMAP.md](docs/ROADMAP.md) — strategy + 5 phases (Phase 0 validation/no-code → Phase 1 single-tenant MVP for Industrial Supply → Phase 2 harden+AI → Phase 3 multi-tenant SaaS+billing → Phase 4 vertical expansion), guiding principles, tentative stack (Next.js/Vercel + Postgres + connector jobs + AI SDK), risk register, immediate next actions.
  - [docs/BRAYDN_QA.md](docs/BRAYDN_QA.md) — direct answers to Braydn's 7 call objections: (1) bot-login/password worry → priority ladder API→EDI→OAuth-token→headless→phone, tokens-not-passwords (Plaid precedent); (2) identity-specific pricing → always `price(distributor, mfr, sku)`, fetched behind their creds, never a public feed; (3) the **EDI 846/832 + cXML PunchOut shortcut** (industry may already receive these files → possible v1 on-ramp); (4) tier-aware manufacturer endpoints = Phase 3 partnership play; (5) one-time connect friction vs zero daily friction; (6) subscription-first (transaction-% is Phase 3, per-PO is lumpy w/ free-freight batching — Braydn's skepticism was right); (7) augment-don't-replace cultural framing.
  - **The single de-risking artifact = the "Connector Feasibility Matrix"** (top ~50 manufacturers by spend × API/EDI/login/phone). That's Matt's Phase 0 job; nearly every open question resolves from it.
- **Central technical insight to carry forward:** this industry already runs on EDI (846 inventory, 832 price catalog) + PunchOut — check whether Industrial Supply already *receives* those before building 50 API integrations.
- **Prototype published as an Artifact** (default-private to Bryce) for phone-viewing by Braydn/Matt — URL captured in chat.
- **Pick up next:** get Matt's Connector Feasibility Matrix + inside-sales field/click-path session on the calendar (after the Kinsey project, per sequencing). Then lock the stack and start Phase 1.

### 2026-07-20 — Project kickoff: notes + clickable prototype

- **Trigger:** Bryce dropped the recorded transcript of two 2026-07-20 calls (Bryce + Braydn Jones + Matt Flake) naming a new standalone venture "Project Flaky Crust." Chose (via prompt) **notes + prototype** as the first deliverable and **local dir + GitHub repo now**.
- **The idea:** a "Kayak for industrial procurement." Distributors (Industrial Supply, Grainger, …) resell thousands of manufacturers' products but have zero unified upstream visibility — they phone/portal-hop to get stock, price, and lead time. Flaky Crust aggregates it behind one login. Matt's an outside sales rep at Industrial Supply; his internal contact called the concept "a game changer." Idea is ~5 yrs old — AI now collapses the build cost.
- **Key architectural wrinkle captured:** tiered pricing is identity-specific per manufacturer (Tier 3 Milwaukee / Tier 1 DeWalt / Tier 7 plumbing). Working plan = hybrid API + per-brand login; accept login friction in v1. Precedent: they did a 5-tier pricing model on the "Olive" project.
- **What shipped (this repo, all new):**
  - [docs/PRD.md](docs/PRD.md) — full product notes (problem, solution, tiered-pricing options table, business model, guardrails, market expansion, open questions for Matt).
  - [docs/CALL_NOTES_2026-07-20.md](docs/CALL_NOTES_2026-07-20.md) — structured capture of both calls + a parking lot (Kinsey project is separate; pickleball/etc. ignored).
  - [prototype/index.html](prototype/index.html) — self-contained demo: unified search across 9 sample manufacturers × 15 SKUs, per-SKU tier-price/stock/lead-time, live/login/phone connection-status sidebar, "Ask the desk" AI concept (4 canned Q&A), $8,500 free-freight PO-batching bar. Industrial dark+amber aesthetic. Sample data only — nothing wired to real manufacturers.
  - README.md, .gitignore (excludes `.env*`), this CLAUDE.md.
- **Verification:** prototype JS `node --check` clean; all 9 referenced element IDs exist in the DOM. Could NOT render in the Browser pane — it blocks `localhost` by policy and stalls on `file://` (sandbox limitation, not a code issue). Open locally with `open prototype/index.html` to eyeball.
- **Sequencing note from the call:** Bryce said do the **Kinsey project first**, then this. Flaky Crust is captured + parked, ready to pick up.
- **Pick up next:** (1) Validate the API-vs-login-vs-phone ratio with Matt — it decides the architecture. (2) Working session with an Industrial Supply inside-sales rep to confirm the exact daily fields (call gave: part #, description, qty, price, lead time). (3) Business-model decision (SaaS per-seat vs. transaction % vs. both). (4) Add Braydn + Matt as GitHub collaborators once the repo's created.
