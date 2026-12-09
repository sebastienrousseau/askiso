<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau <sebastienrousseau@users.noreply.github.com> -->
<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

<!--
Implementation plan, in the shape set by IMPLEMENTATION-PLAN-TEMPLATE.md
in sebastienrousseau/standards (one plan per product family, 14 sections,
fixed labels, the Engineering Scorecard and the REPO-STANDARD.md table).
The claude.ai artifact of the same title renders this file and is updated
in the same session.
-->

# askiso - Plan

**The engine is built and the alerts are at zero; proof in CI, the
repository-standard files, an honest deadline and distribution, not new message
families, stand between askiso and 10.**

This plan audits `sebastienrousseau/askiso` at `a613ee6` on 2026-12-09 (release
v0.0.8 of 2026-11-23; two pull requests, #26 and #29, merged since and not
released) against plan 1 ("AskISO Implementation Plan", 2026-11-29 at
`9441aaa`), which it replaces in the standard shape. Plan 1 scored 13 categories
at 6.2; mapped onto the five engineering categories it averaged 6.8, and the
fresh score is 6.8: the ten days since shipped hygiene (the ws advisory closed,
nine actions bumped, noreply authorship, a Glama manifest) and closed no work
package. The gap to 10 is the headline correctness claim resting on a manual run
(F16), the missing repository-standard files and packaging (F19 to F23), a Swift
date the code and site no longer match (F35), and near-zero adoption (F17).

| Field        | Value                                                                |
| ------------ | -------------------------------------------------------------------- |
| Status       | Accepted                                                             |
| As of        | 2026-12-09                                                           |
| Baseline     | `sebastienrousseau/askiso` at `a613ee6`, release v0.0.8 (2026-11-23) |
| Family       | askiso (lead; no other members)                                      |
| Owner        | Sebastien Rousseau                                                   |
| Next review  | 2027-01-08, or at the 0.0.9 release if sooner                        |
| Plan version | 2 (history in section 14)                                            |
| View         | <https://claude.ai/artifact/ReKCWBwGp281S16AbpHXfS>                  |

**Key Figures**

| Figure                            | Value                                                                                  | Source                                                                             |
| --------------------------------- | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Engineering average               | 6.8 / 10, unchanged from 6.8 (plan 1's 13 categories mapped onto the five, 2026-11-29) | section 5, scored 2026-12-09                                                       |
| Statement coverage                | 97.7% against a 97.5% floor, no catalogue installed                                    | `make cover` at `a613ee6`, 2026-12-09                                              |
| Pull requests merged since plan 1 | 2 (#26, #29), both hygiene; 0 work packages closed; neither released                   | `gh pr list --state merged --search "merged:>=2026-11-29"`, 2026-12-09             |
| Adoption                          | 1 star, 0 forks, 347 release-asset downloads in total, 8 views (3 unique) in 14 days   | `gh api repos/sebastienrousseau/askiso`, `/releases`, `/traffic/views`, 2026-12-09 |

**Engineering Scorecard**

| Category                      | Score   | Gap to 10 |
| ----------------------------- | ------- | --------- |
| Architecture and Features     | 7       | 3         |
| Performance and Resources     | 6       | 4         |
| Security and Supply Chain     | 8       | 2         |
| Verification and Reliability  | 7       | 3         |
| Product, DX and Observability | 6       | 4         |
| **Average**                   | **6.8** |           |

Scored by Claude on 2026-12-09 from the evidence below (was 6.2 over 13
categories on 2026-11-29, mapped to 7, n/a, 7.5, 8, 4.5, mean 6.8); not
re-scored by the maintainer.

## 1. Status

### Status on 2026-12-09

askiso is at v0.0.8 (2026-11-23). Since plan 1 (2026-11-29, at `9441aaa`) two
pull requests merged to `main` and neither is released: #26 moved every
published file to the noreply address and enabled GitHub private vulnerability
reporting, and #29 folded three Dependabot updates, closed the Scorecard
"Vulnerabilities" alert (ws GHSA-37g9-w4hg-h9qr, held off by an npm override)
and added `glama.json` with the Glama badge. No plan 1 work package closed.
Default-branch CI is green, there are no open alerts, issues or pull requests,
and govulncheck and `npm audit` find nothing. Three things are new for this
plan: Swift has set 12 June 2027 for the deferred SR2026 payments release
(Claimed, from search results), while `internal/rules/profiles.go:22-23` and the
README still say Swift "confirms new timing by December" (F35); the CHANGELOG's
`[Unreleased]` section is empty although six commits sit above v0.0.8 (F36); and
`GEMINI.md` states a SemVer policy that contradicts `CONTRIBUTING.md` (F37).
Next: release 0.0.9 with the deadline text corrected.

| Measure              | Value                                                                                                                                                                               | How It Was Measured                                                                                   |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Release              | v0.0.8, 2026-11-23T11:25:49Z, titled `askiso 0.0.8`; annotated tag                                                                                                                  | `gh release view --json tagName,publishedAt,name`; `git cat-file -t v0.0.8`, 2026-12-09               |
| Default branch CI    | Green at `a613ee6`: CI (Lint, Security, Test on three OSes, Fuzz, model and sanitizer verification), Docs Lint, Website, OpenSSF Scorecard; scheduled Scorecard green on 2026-12-07 | `gh run list --branch main --limit 12`; `gh run view 47317402604 --json jobs`, 2026-12-09             |
| Open alerts          | 0 Dependabot, 0 code scanning, 0 secret scanning                                                                                                                                    | `gh api "repos/sebastienrousseau/askiso/<kind>/alerts?state=open" --jq length`, 2026-12-09            |
| Open issues and PRs  | 0 and 0                                                                                                                                                                             | `gh issue list`, `gh pr list`, 2026-12-09                                                             |
| OpenSSF Scorecard    | 8.6 (run 2026-12-07T06:31:17Z at `a613ee6`): Code-Review 0, Contributors 0, CII-Best-Practices 2, Signed-Releases 8, Branch-Protection not scored, the other thirteen 10            | `curl -s https://api.securityscorecards.dev/projects/github.com/sebastienrousseau/askiso`, 2026-12-09 |
| Coverage             | 97.7% of statements against the 97.5% floor, on a machine with no catalogue (PR #29 reports 97.8% from `make ci`, Claimed)                                                          | `make cover` at `a613ee6`, 2026-12-09                                                                 |
| Unreleased on `main` | 6 commits: #26 (`8ed72eb`) and #29 (`b4dc627`, `795f980`, `ef58c23`) with their merges; `CHANGELOG.md` `[Unreleased]` is empty                                                      | `git log --oneline v0.0.8..origin/main`; `CHANGELOG.md:12`, 2026-12-09                                |
| Complexity baseline  | 432 functions over a ceiling, unchanged since 0.0.7; 23 non-test Go files over 500 lines                                                                                            | `grep -vc '^#' scripts/complexity-baseline.txt`; `wc -l`, at `a613ee6`                                |
| Vulnerabilities      | None in Go or npm dependencies                                                                                                                                                      | `go run golang.org/x/vuln/cmd/govulncheck@latest ./...`; `npm audit`, 2026-12-09                      |
| Local gate           | `go vet ./...` clean; `go test -count=1 ./...` 37 packages ok in 45 s                                                                                                               | run in the clone at `a613ee6`, go1.27.4, 2026-12-09                                                   |
| Adoption             | 1 star, 0 forks, 347 release-asset downloads (324 on 2026-11-29), 8 views from 3 visitors in 14 days                                                                                | `gh api repos/sebastienrousseau/askiso`, `/releases`, `/traffic/views`, 2026-12-09                    |
| Site                 | askiso.io HTTP 200, 2,865 URLs in the sitemap; home `<title>` still carries U+2014                                                                                                  | `curl https://askiso.io/`, `/sitemap.xml`, 2026-12-09                                                 |

| Item                                                                                                 | State                    | Evidence                                                                              | What Is Left                                      |
| ---------------------------------------------------------------------------------------------------- | ------------------------ | ------------------------------------------------------------------------------------- | ------------------------------------------------- |
| P0.1 Release 0.0.9                                                                                   | Next                     | #26, #29 merged 2026-12-04, not tagged                                                | CHANGELOG entry, P0.2, tag                        |
| P0.2 Deadline text matches Swift's date                                                              | Open                     | F35: `internal/rules/profiles.go:22-23`, `README.md:502-503`, `web/content/faq.md:32` | The whole item, after checking Swift's notice     |
| P0.3 Honest model timeouts in `ask` (WP-F09)                                                         | Open                     | `internal/ai/ai.go:483,534,540` unchanged                                             | The whole item                                    |
| P0.4 Title tone on the site (WP-BP3)                                                                 | Open                     | 9 `web/content` titles and the home `<title>` carry U+2014                            | The whole item                                    |
| P0.5 Catalogue-backed conformance in CI (WP-N1)                                                      | Blocked                  | D7 open; README "Development" still says not run in CI                                | The whole item                                    |
| P0.6 One versioning policy for agents and contributors                                               | Open                     | F37: `GEMINI.md` against `CONTRIBUTING.md:14`                                         | The whole item                                    |
| P0.7 to P0.11 (Anchor P0.1 to P0.5)                                                                  | Done                     | plan 1 section 1, re-checked at `a613ee6`                                             | Nothing                                           |
| P1.1 to P1.15 (plan 1's WP-C8, C2, C7, C6, C3, C5, P2.1, P4.1, B5.1, B5.2, P3.2, P4.2 and three new) | Open, Partial or Blocked | section 7                                                                             | See each item                                     |
| P1.20 to P1.41 (Anchor P1.1 to P4.4 and four plan 1 rows)                                            | 17 Done, 5 Partial       | plan 1 section 1; remainders carried by P1.7, P1.8, P1.14, P1.15, P1.6, P2.7          | See section 7                                     |
| P2.1 Distribution and distributed authority (WP-N4)                                                  | Partial                  | #29: `glama.json` and badge                                                           | Directory listings, Marketplace, the adoption job |
| P2.2 to P2.7 (WP-B1.2, B1.3, N5, B4.1, B4.2, BP1)                                                    | Blocked, Open or Partial | D1, D4, D5 open                                                                       | See each item                                     |
| P2.8, P2.9 (WP-BP2, WP-BP3b)                                                                         | Dropped                  | D2, decision D17 (D-M8)                                                               | Nothing unless D2 changes                         |

**Next:** 0.0.9. First task: P0.2, so the cbpr-2026 profile, README and site
name the date Swift has set; then the CHANGELOG entry and the tag (P0.1).

### Earlier Status

- 2026-11-29 (plan 1, at `9441aaa`, v0.0.8): the August engineering plan built;
  eight releases shipped; 13 categories averaged 6.2; next was M9 (WP-N1, WP-C8)
  while the owner settled D1 to D3.
- 2026-08-28 (The AskISO Build Plan): free-only launch chosen, pricing deferred.
- 2026-08-26 (AskIso Platform Blueprint): Phase 2 website shipped (2,850 pages,
  0 broken links of 128,528, 0 WCAG 2.2 issues, Claimed); no release tag yet.
- 2026-08-23 (Anchor Depth Sounding): audit of the Anchor working tree at commit
  zero: 10 GB tree, 19.8% of sampled messages valid, unpushable.

## 2. Decisions

### Open

| ID  | Question                                                                                 | Options                                                                                                                                                                                                                                                                | Recommendation                                                                                                                                           | Blocks           |
| --- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- |
| D1  | Does askiso ever charge, and for what?                                                   | A: free forever, no paid tier (what `web/content/index.md` "What it costs" promises); B: toolchain free forever, a paid Institution tier for memory, proof and support (private profiles, evidence packs, SLA) when a bank asks; C: Team and Enterprise SaaS tiers now | B, and reword the site so "free" covers the toolchain, not every future support contract; C contradicts the published commitment                         | P2.4, P2.5, P2.6 |
| D2  | Build a hosted answer engine (Workers AI behind AI Gateway, rate-limited)?               | A: no, keep `ask` offline and put model reasoning behind `askiso-mcp`; B: yes, with spend cap and per-visitor limit set before launch                                                                                                                                  | A: B breaks "there is no AskISO-operated service that receives your messages" (README Security) and makes askiso a processor                             | P2.8             |
| D3  | How is adoption counted?                                                                 | A: public signals only (release downloads, tap and bucket installs, Action usage found by code search, GitHub traffic); B: opt-in CLI telemetry; C: site analytics                                                                                                     | A: `web/content/legal.md` promises "No analytics, no cookies"; B and C break that trust                                                                  | P2.1             |
| D4  | Consolidate the ISO 20022 repositories around askiso?                                    | A: archive each satellite whose function askiso now covers, with a pointer README; B: merge as optional extras into their parents; C: leave them                                                                                                                       | A first for the `iso20022-*-mcp` repositories that overlap `askiso-mcp`, B for `pain001` and `bankstatementparser` extras, keep exact-match-domain sites | P2.2             |
| D5  | File the AskISO trade mark (UK and EU, classes 9 and 42)?                                | A: file now; B: file when a paid tier exists; C: never                                                                                                                                                                                                                 | A: the name is promoted and the filing is cheapest before anyone else uses it                                                                            | P2.3             |
| D6  | Build the `sepa`, `fednow`, `chaps` and `target2` rule profiles?                         | A: build all four; B: build `chaps` only (November 2027 enhanced data, UK owner); C: drop from the plan                                                                                                                                                                | B: one verifiable source per rule is the bar; CHAPS is dated and documented by the Bank of England                                                       | P1.7             |
| D7  | Run catalogue-backed suites in CI?                                                       | A: a CI job downloads the RA message sets at run time (no redistribution, nothing cached in a public artifact); B: a self-hosted runner holding the owner's catalogue; C: keep manual pre-tag runs                                                                     | A if the RA endpoint tolerates automation, else B                                                                                                        | P0.5             |
| D8  | Where do packaging recipes live, given `pkg/` already holds the Go SDK (`pkg/iso20022`)? | A: `pkg/<format>/` beside `pkg/iso20022`, as REPO-STANDARD.md names it; B: `packaging/<format>/`, with the deviation recorded in `docs/packaging.md`                                                                                                                   | B: Go tooling treats `pkg/` as importable code, and a PKGBUILD there confuses readers of the SDK path                                                    | P1.6             |
| D9  | How do the dated profiles follow Swift's revised SR2026 date?                            | A: edit the description text only; B: give `cbpr-2026` an effective date (2027-06-12) so findings are warnings before it and errors after, as `cbpr-2027` already does; C: rename the profile                                                                          | B: the CLI's verdict then changes on the date the network does, and CI pipelines keep passing until then                                                 | P0.2             |

### Made

Plan 1 numbered these D-M1 to D-M9; they keep those IDs in brackets.

| ID         | Decision                                                                                                                                   | Date                                           | Effect on the Plan                                                                                        |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| D10 (D-M1) | Ship the tool, not the catalogue: users download specifications from iso20022.org; askiso redistributes no ISO 20022 specification content | 2026-08-23                                     | Anchor P0.1 split; P1.2 importer; tier model (embedded index, user catalogue, optional reference archive) |
| D11 (D-M2) | Rename Anchor to AskISO; askiso.io is the front door                                                                                       | 2026-08-24 (repository created)                | All Anchor task IDs carry over under the new name                                                         |
| D12 (D-M3) | Launch free, with no accounts, no email gate and no payment                                                                                | 2026-08-28 (PR #3)                             | Blueprint Phase 4 revenue items wait on D1                                                                |
| D13 (D-M4) | Keep the 0.0.x increment policy (`v0.1.0` follows `v0.0.999`)                                                                              | 2026-11-29, `CONTRIBUTING.md:14-15`            | Anchor P0.5 "drop the v0.0.999 rule" Dropped; P0.6 aligns `GEMINI.md` with it                             |
| D14 (D-M5) | `catalog fetch` guides the download and never accepts the RA terms for the user                                                            | before 2026-11-23 (README "Known limitations") | Anchor P1.2 fetch spike closed                                                                            |
| D15 (D-M6) | External code sets are imported by the user, not embedded                                                                                  | before 2026-11-23 (README "Known limitations") | Anchor P2.3 sync-and-embed job Dropped                                                                    |
| D16 (D-M7) | Pure-Go XSD validation, libxml2 kept as the cross-check                                                                                    | 2026-08-23 (Depth Sounding decision 2)         | Built; `make differential`                                                                                |
| D17 (D-M8) | Not Stripe's information architecture: one sentence, solution pages only where something specific and true can be said                     | 2026-08-28                                     | P2.9 Dropped; no vertical pages for gaming, hospitality, media, retail                                    |
| D18 (D-M9) | Remove the C shared library; other languages call `askiso-server`                                                                          | 2026-11-23 (CHANGELOG 0.0.7)                   | No C-FFI satellite; the REPO-STANDARD.md C-FFI evaluation is answered                                     |

## 3. Snapshot

**What it does.** askiso answers, locally and without an account, whether an ISO
20022 or SWIFT MT message will be rejected and why. One Go engine
(`pkg/iso20022`) serves a CLI and Bubble Tea TUI (`askiso`), an MCP server
(`askiso-mcp`, MCP 2025-06-18 per `docs/ARCHITECTURE.md`), a language server
(`askiso-lsp`), an HTTP daemon (`askiso-server`, pinned to the operator's
catalogue through `ffi.DispatchPinned`), a WebAssembly build behind askiso.io,
and a composite GitHub Action with SARIF. It searches an embedded index of 2,845
message definitions in 285 message sets, validates against schemas the user
downloaded with a pure-Go XSD validator (buffered and streaming), lints against
rule profiles (`base`, `cbpr-plus`, `cbpr-2026`, `cbpr-2027`, `investigations`,
`verification-of-payee`), converts seven MT types both ways with a fidelity
report, generates messages from templates or by walking a schema, and diffs
schemas path by path. The invariant that sets it apart: it redistributes no
specification content (D10, `NOTICE`), and a missing catalogue is a hard error,
never an empty healthy result (`GEMINI.md`). There are no ADRs; the decisions
live in this plan and plan 1.

**Stack.** Go 1.26.11 minimum (`go.mod:3`), four binaries plus the WASM bundle,
46 packages (`go list ./...`), 37,458 lines of non-test Go and 39,927 of tests
at `a613ee6`, twelve direct module dependencies (`go.mod` first `require` block:
chroma, clipboard, bubbles, bubbletea, glamour, lipgloss, cobra, goleak, x/sys,
x/term, x/text, rapid), a Node toolchain for the site's gates (axe-core,
puppeteer-core), 0 ADRs, five workflows (`ci`, `docs-lint`, `pages` named
Website, `release`, `scorecard`), nine required checks, signed commits required,
0 required approvals.

**Family.** askiso alone: the site is built from `web/` in the same repository.
The 54 repositories matching an ISO 20022 filter on the owner's account (none
archived, 2026-12-09) belong to their own families or await D4; section 12.

**The plan.** This is plan 2. Plan 1 ("AskISO Implementation Plan", 2026-11-29,
at `9441aaa`) merged four August sources (Anchor Depth Sounding and Anchor Build
Plan rev 2 of 2026-08-23, the AskIso Platform Blueprint of 2026-08-26, The
AskISO Build Plan of 2026-08-28), recorded the Anchor plan's P0.1 to P4.4 as
mostly done, and set milestones M9 (0.0.9, proof and standard files), M10
(0.0.10, install and distribution) and M11 (0.0.11, buyer pack and depth) over
24 work packages, WP-N1 to WP-BP3b. None of M9 to M11 has shipped; #29 started
WP-N4.

### Drift Between the Plan and the Code

| Plan Says                                                    | Code or Repository Says                                                                                                                                                                                                              | Action                            |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------- |
| Plan 1 Why now: Swift "confirms new timing by December 2026" | Swift has set 12 June 2027 for the deferred SR2026 payments release (Claimed: search results citing swift.com and Forvis Mazars, 2026-12-09); `internal/rules/profiles.go:22-23` and `README.md:502-503` still say timing is to come | P0.2, D9                          |
| Plan 1 F23: "No `pkg/`"                                      | `pkg/iso20022` is the Go SDK; a packaging `pkg/` would share the path                                                                                                                                                                | D8 decides the directory; P1.6    |
| Plan 1 F19: "AGENTS.md (GEMINI.md instead)"                  | `GEMINI.md` exists and says SemVer `MAJOR.MINOR.PATCH`, "may change in any minor release"; `CONTRIBUTING.md:14` says every release adds 0.0.1 (D13)                                                                                  | P0.6                              |
| Plan 1 F17: 324 release-asset downloads                      | 347 on 2026-12-09; views fell from 0 to 8 in 14 days (3 unique)                                                                                                                                                                      | Resolved: figures refreshed; P2.1 |
| Plan 1 F29: home `<title>` uses an em dash                   | Unchanged; 9 `web/content` titles carry U+2014                                                                                                                                                                                       | P0.4                              |
| Plan 1 WP-N4: no MCP directory listing                       | `glama.json` and the Glama badge (#29); listing on Glama not confirmed                                                                                                                                                               | P2.1 set to Partial               |
| Plan 1 F24: 50 ISO 20022-family repositories                 | 54 match `iso\|20022\|pain0\|camt\|pacs\|swift\|mt103\|bankstatement\|ap2` minus non-payment hits, none archived                                                                                                                     | Resolved: count refreshed; P2.2   |
| Plan 1 method: Scorecard 8.6 on 2026-11-23                   | 8.6 on 2026-12-07 at `a613ee6`; "Vulnerabilities" back to 10 after #29                                                                                                                                                               | Resolved                          |
| Plan 1 C3: "no `make install` honouring PREFIX and DESTDIR"  | `Makefile:70-73` `install` runs `go install` for three binaries; no PREFIX, DESTDIR, manpages or completions                                                                                                                         | Kept as F22; P1.5                 |
| Not in plan 1                                                | `CHANGELOG.md` `[Unreleased]` is empty with #26 and #29 merged (F36); 432-entry complexity baseline unchanged (F38); no throughput benchmarks (F39); no release dry run, no manpages or completions in archives (F40)                | P0.1, P1.12, P1.11, P1.13         |

## 4. Commercial Lens

| Pillar              | Answer                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| What                | A neutral, local-first ISO 20022 answer engine: paste a payment message and learn whether it will be rejected, why, and what the corrected version looks like, without it leaving the machine. The open core is the whole toolchain (CLI, TUI, MCP, LSP, server, SDK, WASM, Action) under Apache-2.0 OR MIT. If D1 is B, the paid line is memory, proof and support: private clearing profiles (`iso20022-bank-profile-mcp`), signed evidence packs (`iso20022-evidence-pack-mcp`), region-pinned storage, SSO, an SLA. Correctness is never gated; P2.6 adds the one seam a paid tier needs |
| Why us              | Breadth in one binary: 2,845 message definitions indexed, 4,746 schemas exercised (Claimed by the README, not re-run), seven MT types both ways, a structured-address rule pack, private CBPR+ workspaces from an institution's own MyStandards exports, and an AP2 and x402 mandate to `pain.001` bridge in `ap2-iso20022`. The no-redistribution stance and the commands that reproduce each figure are hard to copy for a competitor that ships schemas                                                                                                                                   |
| Why now             | Swift deferred the 2026-11-14 structured-address cutover on 2026-08-27 and has set 12 June 2027 for the deferred SR2026 payments release (Claimed); CHAPS enhanced data lands November 2027 and MT retirement November 2028 (plan 1, Claimed). Every institution has six months of readiness work with a fixed date. Bank portals (J.P. Morgan, Citi, HSBC, Swift MyStandards) answer only for their own rails and need an account                                                                                                                                                           |
| Why this investment | The engine is done; the spend left is proof (P0.5), honest dates (P0.2), the standard files and packaging (P1.1 to P1.6) and distribution (P2.1), which is where the scores and the funnel are lowest. It displaces new engine features (TUI depth P1.15, more profiles P1.7) until adoption exists                                                                                                                                                                                                                                                                                          |
| Expected returns    | Today: adoption and citations, from public signals only (D3): 347 release-asset downloads, 1 star, 8 views in 14 days on 2026-12-09; tap, bucket and Action installs once counted (P2.1). Later, if D1 is B: an Institution tier priced when a bank asks to pay, with the DORA pack (P2.5) as the precondition. De-risking: the trade mark (P2.3)                                                                                                                                                                                                                                            |

**Not in scope commercially:** telemetry or analytics (contradicts
`web/content/legal.md`); an email gate in front of any free answer; gating
validation, linting or conversion; hosting user messages by default; AGPL or a
CLA (procurement and contributor blockers).

### The 2027 Horizon

- **The structured-address cliff has a date again.** Swift's deferred SR2026
  payments release (structured and hybrid addresses, enhanced compliance
  controls, CBPR+ usage-rule formalisation) goes live on 12 June 2027, per
  search results citing Swift and Forvis Mazars on 2026-12-09 (Claimed; Swift's
  own notice was not opened). For askiso: `cbpr-2026` should warn before that
  date and fail after it (D9, P0.2), and the site's "November 2026" pages need
  rewriting.
- **CHAPS enhanced data and MT retirement.** The Bank of England's CHAPS
  enhanced-data requirements land in November 2027 and Swift's MT coexistence
  ends in November 2028 (plan 1 sources, Claimed, not re-checked). For askiso:
  the `chaps` profile (P1.7) and the reverse exceptions-and-investigations path
  (P1.9).
- **Assistants reach tools through MCP directories.** Glama scores MCP servers
  and askiso now ships its manifest (#29). For askiso: listings are the cheapest
  distribution channel left (P2.1).
- **Agent payments need ISO 20022 output.** AP2 (since 2025-09) and the x402
  Foundation (2026) mandates map to `pain.001` and `pacs.008` (plan 1, Claimed).
  For askiso: `ap2-iso20022` is the bridge; askiso validates what it emits.
- **Operational-resilience rules reach tool vendors.** DORA Article 30 contract
  terms and the Register of Information apply to ICT third-party providers of EU
  financial entities (plan 1, Claimed). For askiso: the buyer pack (P2.5), only
  when a bank asks.

### Competitors

Stars from the GitHub API on 2026-12-09. Vendor claims are their own and were
not checked.

| Tool                                                           | Adoption                                                                         | Best At                                              | Where askiso Stands                                                                       |
| -------------------------------------------------------------- | -------------------------------------------------------------------------------- | ---------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Swift MyStandards and Readiness Portal                         | The authority, member-gated (Claimed)                                            | CBPR+ usage-guideline validation, ground truth       | Portal and membership; askiso is the local pre-check and loses on authority               |
| Bank portals (J.P. Morgan, Citi, HSBC)                         | Client-gated (Claimed)                                                           | Their own rails and BICs                             | Neutral, no account; loses on bank-specific rules                                         |
| Prowide ISO 20022 (`prowide/prowide-iso20022`, `prowide-core`) | 240 and 296 stars; pushed 2026-11-27 and 2026-12-03; open source plus commercial | A complete typed Java model, MT and MX               | Library only; askiso wins at the terminal and in CI, loses on Java-native embedding       |
| mx20022 (`socrates8300/mx20022`, Rust)                         | 7 stars; pushed 2026-12-01 (6 on 2026-08-23)                                     | Typed models, facet validation, MT to MX, rule packs | Similar correctness model on far fewer schemas (13, plan 1, Claimed)                      |
| moov-io/iso20022 (Go)                                          | 78 stars; last push 2023-01-12                                                   | Generated structs, fuzzed                            | A dormant library, not a product                                                          |
| Iliad t3, Validata, xmldation, Trace Financial                 | Enterprise sales (Claimed)                                                       | Test orchestration, rule authoring, consulting       | Free and self-serve; loses on enterprise relationships                                    |
| RedCompass Labs                                                | Consultancy (Claimed)                                                            | Migration narrative and readiness data               | Software, not people                                                                      |
| xmllint (libxml2)                                              | Ubiquitous                                                                       | The XSD reference                                    | No business rules, no MT; askiso's validator is measured against it (`make differential`) |

**Table stakes askiso lacks:**

- The headline agreement figure (4,746 of 4,746 with libxml2) produced by CI,
  not a manual run (P0.5).
- Distro and container packages that a bank platform team can install without
  Homebrew (P1.6).
- A vendor pack a procurement team can file (P2.5), when D1 allows.

**Advantages askiso can own:**

- **Local and verifiable.** Every answer names the rule and path, nothing leaves
  the machine, and each published figure has a command that reproduces it.
- **Every surface from one engine.** Terminal, editor, assistant, browser and CI
  give the same verdict, held by the MCP and LSP handshake checks.
- **First useful MCP server for ISO 20022.** Ten tools that need no credentials
  (#29 validation); listings make it findable (P2.1).

### Research Baseline

askiso rests on standards and reference implementations, not on research papers;
no paper was relied on by plan 1 or this plan.

| Work                                                         | Idea                                                         | Use in askiso                                                                                                              | Mark                             |
| ------------------------------------------------------------ | ------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| libxml2 (`xmllint`), the XSD reference                       | Differential testing against a reference implementation      | `make differential`: accept the same 1,035 documents and reject the same 3,711 (`docs/COMPARISON.md`, Claimed, not re-run) | Kept: P0.5 makes it a CI gate    |
| ISO 20022 Registration Authority publications (iso20022.org) | The message sets, schemas and external code sets             | The catalogue the user imports; nothing redistributed (D10, D15)                                                           | Kept: no new code                |
| Swift CBPR+ usage guidelines and SR2026 and SR2027 releases  | Dated network rules                                          | `cbpr-plus`, `cbpr-2026`, `cbpr-2027` profiles                                                                             | Modified: P0.2 dates `cbpr-2026` |
| Bank of England CHAPS enhanced data                          | Purpose codes, LEI, structured remittance from November 2027 | The `chaps` profile                                                                                                        | Kept: P1.7, behind D6            |
| Model Context Protocol 2025-06-18                            | Tool interface for assistants                                | `askiso-mcp`                                                                                                               | Kept: no new code                |

## 5. Scored Audit

### Engineering Scorecard

| Category                      | Score | Primary Bottleneck                                                                                                                   | Key Unlock to 10                                                                                           |
| ----------------------------- | ----- | ------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| Architecture and Features     | 7/10  | Scheme profiles beyond CBPR+ missing; exceptions convert one way; LSP has no code actions; the strongest claim rests on a manual run | `chaps` profile (P1.7), MX to MT for exceptions (P1.9), LSP code actions (P1.14), conformance in CI (P0.5) |
| Performance and Resources     | 6/10  | No throughput or latency benchmark exists; only streaming memory is held by a test                                                   | Benchmarks and a generated performance table with a regression gate (P1.11)                                |
| Security and Supply Chain     | 8/10  | No `KEYS.asc`, REUSE lint or dependency baseline; CII-Best-Practices 2; `ask` discards slow model answers                            | Keys, REUSE, baseline and the badge (P1.3); honest timeouts (P0.3)                                         |
| Verification and Reliability  | 7/10  | Catalogue conformance and the libxml2 differential never run in CI; 432 complexity offenders unchanged; no API-breakage check        | Conformance in CI (P0.5), API check (P1.4), complexity burn-down (P1.12)                                   |
| Product, DX and Observability | 6/10  | 1 star and 347 downloads; site and profile text out of date on the Swift date; em dashes in titles; no "Fix it" diff                 | Deadline text (P0.2), titles (P0.4), listings and the adoption log (P2.1), the workspace fix (P2.7)        |

#### Architecture and Features: 7 to 10

**Strong.** One engine, `pkg/iso20022`, behind every surface
(`docs/ARCHITECTURE.md`): CLI and TUI (`cmd/askiso`, `internal/tui`),
`askiso-mcp`, `askiso-lsp`, `askiso-server` (stateless, pinned to the operator's
catalogue, D18), the WASM site and `action.yml`. Validation is a pure-Go XSD
engine (`internal/xsd`, `internal/validator`, D16) with a streaming path that
releases transaction subtrees. Linting runs six embedded profiles
(`internal/rules/profiles.go`); remediation of unstructured addresses is offline
(`internal/remediate`). Conversion covers MT101, MT103, MT104, MT107, MT202,
MT204 and MT940 both ways with a fidelity report; MT n92, n95 and n96 to
`camt.056`, `camt.110`, `camt.111` one way. Generation covers every schema
(templates for four messages, a schema walk for the rest). Private CBPR+
workspaces compile an institution's own MyStandards exports locally (README
"Bring your own CBPR+ guidelines").

**Blockers.**

- `sepa`, `fednow`, `chaps` and `target2` profiles from Anchor P2.1 do not exist
  (F25, P1.7, D6).
- Exceptions and investigations do not convert back to MT (F26, P1.9); MT940
  field 61 falls back to `NMSC` (F27, P1.10).
- `askiso-lsp` synchronises whole documents and offers no code actions or
  formatting (F32, P1.14).
- The 4,746 of 4,746 agreement with libxml2 rests on a manual pre-tag run (F16),
  so this category caps at 8 until P0.5.

**Plan blind spots.** Plan 1 placed the deadline packs (Anchor P4.1) as partial
without noting that `cbpr-2026` has no effective date at all, unlike
`cbpr-2027`; with Swift's date now set, that matters (F35, D9).

**The 10/10 bar.** (1) `make conformance` and `make differential` run in CI and
report 4,746 of 4,746 (P0.5). (2) Every profile rule names its governing source,
and the D6 profiles are built or recorded as dropped (P1.7). (3) Exceptions
round-trip MX to MT (P1.9). (4) LSP incremental sync and code actions (P1.14).
(5) Dated profiles carry effective dates (P0.2). **Gate:** the `Test` matrix
(required) and a `Conformance` job (to be required).

#### Performance and Resources: 6 to 10

**Strong.** Streaming validation of a file of 8 MiB or more costs about 120
bytes per transaction; a 39 MB statement takes about 2.4 MB (README "Known
limitations"). `TestStreamingHeapDoesNotGrowWithTransactionSize` and
`TestStreamingAgreesWithValidateAcrossTheCatalogue` in `internal/validator` hold
the bound and verdict parity (`docs/BENCHMARKS.md`); a `sync.Pool` of 64 KiB
readers serves batch and server workloads. Search and info need no catalogue and
answer from the embedded index.

**Blockers.**

- No throughput or latency benchmark is recorded: the README says so ("No
  throughput or latency benchmarks are recorded in this repository"), and its
  two resource rows give "Not recorded" as the environment (F39).
- No benchmark smoke in CI and no regression gate, so a slowdown would pass
  every required check (F39).
- The WASM bundle size and first-validation time on askiso.io are unmeasured.

**Plan blind spots.** Plan 1 had no performance category and did not record F39.

**The 10/10 bar.** (1) `go test -bench` suites for validate (buffered and
streaming), lint, translate and generate on fixed fixtures, with the machine
named (P1.11). (2) `make perf-table` regenerates the README Benchmarks table and
CI fails on drift (P1.11). (3) A benchmark regression gate on pull requests with
a stated threshold (P1.11). (4) The WASM bundle size recorded and held by a
check (P1.11). **Gate:** a `Benchmarks` job (to be required).

#### Security and Supply Chain: 8 to 10

**Strong.** 0 open Dependabot, code-scanning and secret-scanning alerts;
govulncheck and `npm audit` clean (2026-12-09). CI runs govulncheck, gosec with
SARIF, CodeQL and dependency review; actions are SHA-pinned (Scorecard
Pinned-Dependencies 10); Dependabot covers Go, npm and actions. Releases carry
Sigstore-signed checksums, an SPDX SBOM per archive, SLSA build provenance per
artifact (#17) and notarised macOS binaries (0.0.7, 0.0.8). DTDs are rejected
before any external tool, the mock rail binds 127.0.0.1 with timeouts and a body
limit (`internal/mock/mock.go:114,122,173`), and the server reads only the
operator's catalogue. `SECURITY.md` gives a 24-hour acknowledgement and 14 days
for critical and high fixes, through GitHub private vulnerability reporting
since #26. Scorecard 8.6.

**Blockers.**

- No `KEYS.asc` and verification guide for the SSH-signed tags, no REUSE lint,
  no dependency inventory or baseline (F21, P1.3).
- Scorecard CII-Best-Practices 2: the OpenSSF self-assessment is not done
  (P1.3).
- `ask` defaults to `llama3` with 3 s and 5 s timeouts that discard real model
  answers (F9, `internal/ai/ai.go:483,534,540`, P0.3).
- The npm override for ws (#29) is held only by the lockfile; nothing fails if
  it is removed.

**Plan blind spots.** None new; plan 1's F21 stands.

**The 10/10 bar.** (1) `KEYS.asc` with the tag-signing key and a verification
guide (P1.3). (2) `reuse lint` in CI (P1.3). (3) A dependency inventory with a
baseline count CI holds (P1.3). (4) OpenSSF Best Practices passing (P1.3). (5)
No silent discard of model answers (P0.3). Code-Review and Contributors are
ceilings (below). **Gate:** `Security`, `Dependency review` (required).

#### Verification and Reliability: 7 to 10

**Strong.** Tests on Linux, macOS and Windows on every push; race, property
(`rapid`), `checkptr`, ASan and MSan (`make reliability`, required job "Fuzz,
model and sanitizer verification"); fuzz smoke on the parsers; MCP and LSP
handshake checks; a 97.5% coverage floor measured on a runner without a
catalogue (97.7% on 2026-12-09); goroutine-leak checks (`goleak`); a complexity
gate that refuses any function worse than `scripts/complexity-baseline.txt`; a
no-binaries check; the Website workflow's WCAG, link, sitemap, reflow and
focus-order gates.

**Blockers.**

- `make conformance` and `make differential` run only by hand before a tag (F16,
  README "Development"), so the strongest claim has no gate (P0.5).
- No API-breakage check on `pkg/iso20022` against the last release (F28, P1.4).
- The complexity baseline holds 432 functions, unchanged since 0.0.7, and 23
  non-test Go files exceed 500 lines (F38, P1.12).
- The Website workflow's gates are not required checks (F20, P1.2).

**Plan blind spots.** Plan 1 scored quality gates at 8 without counting the
432-entry baseline as debt; it only shrinks if someone shrinks it.

**The 10/10 bar.** (1) Conformance per push to `main` and the differential
nightly, required (P0.5). (2) `gorelease` against the last tag, required (P1.4).
(3) The complexity baseline under 100 entries with no file over 500 lines, worst
first (P1.12). (4) Website gates required (P1.2). **Gate:** the `Test` matrix,
`Fuzz, model and sanitizer verification`, `Lint` (required); `Conformance`, `API
compatibility` (to be required).

#### Product, DX and Observability: 6 to 10

**Strong.** A README held to the portfolio template by `scripts/readme-check.sh`
(required), with "When not to use AskISO", "Known limitations" and "What is
built, and what is next" tables; a rendered demo from `.github/demo.tape`;
`askiso doctor` that prints the search path and exits 1 without a catalogue;
actionable errors when a catalogue is missing; 2,865 site URLs with message
pages, a workspace and a playground; Homebrew, Scoop, deb, rpm, apk and Arch
packages; an Action with SARIF annotations; `glama.json` (#29).

**Blockers.**

- Adoption: 1 star, 0 forks, 347 downloads over eight releases, 8 views in 14
  days (F17, P2.1).
- The `cbpr-2026` description, README and site pages say Swift will confirm
  timing; Swift has set 12 June 2027 (F35, Claimed, P0.2).
- The home `<title>` and 9 page titles use U+2014 (F29, P0.4).
- The workspace shows remediation text but no corrected message with a diff
  (F31, P2.7).
- The site's cost promise forecloses D1 option B (F33, P2.4).

**Plan blind spots.** Plan 1 did not check the site's dated copy against Swift's
notices.

**The 10/10 bar.** (1) Every dated claim on the site and in the CLI matches
Swift's current notice, checked by a script (P0.2). (2) No U+2014 in any
`<title>` (P0.4). (3) Listings in MCP directories and the Actions Marketplace,
and a monthly public-count log (P2.1). (4) One-click "Fix it" with a diff
(P2.7). Adoption is a ceiling. **Gate:** `README template`, `Markdown`
(required); `Website` (to be required).

### Repository Standard

| #   | Category                        | Score   | Evidence                                                                                                                                                                                                                                                                                                                                                                          | Gate That Holds It                                                   |
| --- | ------------------------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| C1  | Identity and README             | 8       | Logo, value line, badge row (build, release, docs, Scorecard, licence, Go 1.26.11+, Glama), Contents, Install, Requirements with the toolchain reason, Quick Start, When not to use, Security, Documentation, Stability guarantees, License. Costs: install snippets not checked against the latest tag                                                                           | `README template` (required)                                         |
| C2  | Documentation                   | 6       | `docs/` root, `ARCHITECTURE.md`, `ABI.md`, `BENCHMARKS.md`, `COMPARISON.md`, `COMPLIANCE.md`, a rendered manual at askiso.io/docs. Costs: no `DEVELOPMENT.md`, no ADRs, no migration guides, link check not required (F20)                                                                                                                                                        | Website (not required)                                               |
| C3  | Build and Install UX            | 6       | `go install`, a `Makefile` with `ci`, Homebrew and Scoop. Costs: `make install` is `go install` with no PREFIX, DESTDIR, manpages or completions (F22)                                                                                                                                                                                                                            | CI `Lint`, `Test`                                                    |
| C4  | Releases and Pre-built Binaries | 8       | Signed annotated tags, Keep a Changelog, tag-triggered GoReleaser, amd64 and arm64 on three OSes, `CGO_ENABLED=0`, Sigstore, SLSA per artifact, SBOM, notarised macOS, a release `name_template` of project name and version (`askiso 0.0.8`). Costs: no `workflow_dispatch` dry run, no manpages or completions in archives (F40), `[Unreleased]` empty (F36), Signed-Releases 8 | Release workflow and its macOS verification job (not a status check) |
| C5  | Packaging and Distribution      | 5       | deb, rpm, apk and Arch packages as release assets (`.goreleaser.yaml:171-192`); tap and bucket. Costs: no per-format packaging directory, no `docs/packaging.md`, no container image, no distro submission (F23)                                                                                                                                                                  | none                                                                 |
| C6  | Quality Gates in CI             | 8       | Three-OS matrix, race, sanitizers, fuzz smoke, coverage floor 97.5%, complexity ratchet, API docs, MCP and LSP handshakes, no-catalogue behaviour. Costs: no API-breakage check (F28), catalogue suites manual (F16)                                                                                                                                                              | 9 required checks                                                    |
| C7  | Supply Chain and Security       | 7       | `SECURITY.md` with SLA and private reporting, govulncheck, gosec, CodeQL, dependency review, Dependabot, pinned actions, Scorecard 8.6, 0 alerts. Costs: no `KEYS.asc`, no REUSE lint, no dependency baseline (F21), CII 2                                                                                                                                                        | `Security`, `Dependency review` (required)                           |
| C8  | Community and Governance        | 5       | `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, issue forms, PR template. Costs: no GOVERNANCE, SUPPORT, CITATION.cff, AGENTS.md (F19, F37), `.editorconfig`, pre-commit, codespell, devcontainer; satellites unresolved (F24)                                                                                                                                                           | `Markdown` (required)                                                |
|     | **Average**                     | **6.6** |                                                                                                                                                                                                                                                                                                                                                                                   |                                                                      |

### Score History

| Date       | Engineering | Repository | Change and Reason                                                                                                                                                                                                                                                                                                                                      |
| ---------- | ----------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 2026-12-09 | 6.8         | 6.6        | Plan 2 at `a613ee6`: first scoring on the five categories (7, 6, 8, 7, 6). #26 and #29 were hygiene and moved no category; the repository standard re-scored with the same eight results                                                                                                                                                               |
| 2026-11-29 | 6.8         | 6.6        | Plan 1 at `9441aaa`: 13 categories averaged 6.2 (C1 to C8: 8, 6, 6, 8, 5, 8, 7, 5; P1 to P5: 7, 4, 8, 7, 2). Mapped onto the five: Architecture (P1) 7; Performance n/a (no category); Security (C7, P3) 7.5; Verification (C6) 8; Product (P4, P5) 4.5; mean 6.8. P2 compliance posture (4) has no engineering category and lives on in P2.3 and P2.5 |
| 2026-08-28 | n/a         | n/a        | The AskISO Build Plan: no numeric scores                                                                                                                                                                                                                                                                                                               |
| 2026-08-23 | n/a         | n/a        | Anchor Depth Sounding: findings F-01 to F-15, no numeric scores                                                                                                                                                                                                                                                                                        |

### Ceilings Code Cannot Lift

| Item                                       | Today                              | Ceiling Now                        | What Lifts It                                                                        |
| ------------------------------------------ | ---------------------------------- | ---------------------------------- | ------------------------------------------------------------------------------------ |
| Scorecard Code-Review                      | 0 (2026-12-07)                     | 0 with one maintainer              | A second maintainer reviewing pull requests                                          |
| Scorecard Contributors                     | 0 (2026-12-07)                     | 0                                  | Contributors from other organisations                                                |
| Scorecard CII-Best-Practices               | 2 (2026-12-07)                     | 2 until the form is completed      | The owner completes the self-assessment (P1.3)                                       |
| Bus factor                                 | 1                                  | 1                                  | A second maintainer, a foundation, or a published continuity plan                    |
| Catalogue friction                         | The user must download schemas     | Permanent under D10                | The embedded tier and the in-browser folder picker keep the no-catalogue path useful |
| Bank procurement (SOC 2, penetration test) | None                               | Not needed while nothing is hosted | Only if D1 or D2 adds a hosted service                                               |
| Adoption                                   | 1 star, 347 downloads (2026-12-09) | Set by the market                  | Users; P2.1 makes askiso findable, nothing makes it adopted                          |
| Swift's own timeline                       | 12 June 2027 (Claimed)             | Swift can move it again            | Nothing in askiso; P0.2 makes the date one constant to change                        |

## 6. Findings

F1 to F34 are plan 1's F-01 to F-34 (the 2026-08-23 audit's F-01 to F-15 and
plan 1's F-16 to F-34), renamed without the hyphen; fixed ones stay with their
fixing item. Line numbers are at `a613ee6`. F35 to F40 are new in this version.

| ID  | Severity | Category                      | Finding                                                                                                                                                                                          | Evidence                                                                                                                                            | Provenance | Fixed By                                                          |
| --- | -------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ----------------------------------------------------------------- |
| F1  | Critical | Verification and Reliability  | 80% of the "100% compliant" sample messages failed their own XSD (94 of 474 valid)                                                                                                               | 2026-08-23 sweep; samples now generated on demand and `make conformance` asserts 4,746 generated, validated and linted                              | Read       | P1.24 (Done)                                                      |
| F2  | Critical | Product, DX and Observability | The repository could not be pushed and the module was not installable (10 GB, four blobs over 100 MB)                                                                                            | 2026-08-23; `go install` works                                                                                                                      | Verified   | P0.7 (Done)                                                       |
| F3  | Critical | Product, DX and Observability | The binary found zero messages outside the repository; `doctor` reported health                                                                                                                  | 2026-08-23; search works from an empty directory and `doctor` exits 1 (plan 1, 2026-11-29)                                                          | Verified   | P0.8 (Done)                                                       |
| F4  | High     | Architecture and Features     | The generator emitted invalid `pacs.009`, IBANs under FedNow and an undeclared BAH root                                                                                                          | 2026-08-23; FedNow now emits `ClrSysMmbId/USABA` (plan 1)                                                                                           | Verified   | P1.23 (Done)                                                      |
| F5  | High     | Architecture and Features     | The JSON round trip reordered `xs:sequence` children                                                                                                                                             | 2026-08-23; order preserved (plan 1)                                                                                                                | Verified   | P1.25 (Done)                                                      |
| F6  | High     | Architecture and Features     | No structured-address validation                                                                                                                                                                 | `--profile cbpr-2026` (`internal/rules/address.go`)                                                                                                 | Read       | P1.27 (Done)                                                      |
| F7  | High     | Verification and Reliability  | A 24 MB gob cache was slower than none and never invalidated; `SECURITY.md` misdescribed it                                                                                                      | Cache removed; no `.anchor.cache` in the tree                                                                                                       | Read       | P0.9 (Done)                                                       |
| F8  | High     | Verification and Reliability  | CI could not pass (Go 1.26.5 against a 1.22 and 1.24 matrix)                                                                                                                                     | Three-OS matrix on `go.mod`, 9 required checks (2026-12-09)                                                                                         | Verified   | P0.10 (Done)                                                      |
| F9  | Medium   | Security and Supply Chain     | `ask` defaults to `llama3` with 3 s (Ollama) and 5 s (HTTP client) timeouts that discard real model answers                                                                                      | `internal/ai/ai.go:483` (`Timeout: 5 * time.Second`), `:534` (3 s), `:540` (`model = "llama3"`)                                                     | Read       | P0.3                                                              |
| F10 | Medium   | Architecture and Features     | `translate` was a static table                                                                                                                                                                   | Seven MT types both ways (README "Known limitations")                                                                                               | Read       | P1.29 (Done)                                                      |
| F11 | Medium   | Security and Supply Chain     | The mock server had no timeouts, bound all interfaces and read unbounded bodies                                                                                                                  | `internal/mock/mock.go:114,122,173`                                                                                                                 | Read       | P1.32 (Done)                                                      |
| F12 | Medium   | Architecture and Features     | 33 hard-coded external codes                                                                                                                                                                     | The RA publication is importable by the user (`askiso code --import`)                                                                               | Read       | P1.28 (Done)                                                      |
| F13 | Medium   | Product, DX and Observability | The README documented `anchor-mcp` and `anchor-lsp` repositories that did not exist                                                                                                              | `cmd/askiso-mcp`, `cmd/askiso-lsp` in the repository                                                                                                | Read       | P1.30 (Done)                                                      |
| F14 | Medium   | Verification and Reliability  | `validate` printed VALID and exited 0 without xmllint                                                                                                                                            | Pure-Go validator; exit 1 without a catalogue                                                                                                       | Verified   | P1.22 (Done)                                                      |
| F15 | Low      | Product, DX and Observability | Assorted: 7.2% `cmd` coverage; regex XSD diff; 24 of about 180 currencies; incomplete IPR notice; the v0.0.999 rule                                                                              | Coverage floor 97.5%; `internal/linter/linter.go:210` uses `golang.org/x/text/currency`; `NOTICE` carries both ISO sentences; versioning kept (D13) | Read       | P1.33, P1.25 (Done)                                               |
| F16 | High     | Verification and Reliability  | The headline correctness claim (4,746 of 4,746 agreement with libxml2) and `make conformance` run only by hand before a tag, never in CI                                                         | `README.md` "Development": "not run in CI, because CI has no catalogue" (unchanged at `a613ee6`)                                                    | Read       | P0.5                                                              |
| F17 | High     | Product, DX and Observability | Adoption is near zero: 1 star, 0 forks, 347 release-asset downloads over eight releases, 8 views (3 unique) in 14 days                                                                           | `gh api repos/sebastienrousseau/askiso`, `/releases`, `/traffic/views`, 2026-12-09                                                                  | Verified   | P2.1                                                              |
| F18 | High     | Product, DX and Observability | No buyer compliance pack: no DORA Article 30 contract template, Register of Information data sheet or exit statement                                                                             | `docs/COMPLIANCE.md` covers supply chain and SR2027 only (18 lines)                                                                                 | Read       | P2.5                                                              |
| F19 | Medium   | Product, DX and Observability | No GOVERNANCE.md, SUPPORT.md, CITATION.cff, AGENTS.md (`GEMINI.md` instead), `.editorconfig`, pre-commit config, `.devcontainer` or codespell                                                    | `ls -a` at `a613ee6`, 2026-12-09                                                                                                                    | Verified   | P1.1                                                              |
| F20 | Medium   | Product, DX and Observability | No DEVELOPMENT.md and no ADRs; the Website workflow's link, WCAG and sitemap gates are not required checks                                                                                       | Root listing; branch protection lists 9 contexts, none from Website                                                                                 | Verified   | P1.2                                                              |
| F21 | Medium   | Security and Supply Chain     | No `KEYS.asc` and verification guide for SSH-signed tags, no REUSE lint, no dependency inventory or baseline                                                                                     | Root listing; `ci.yml` jobs `lint`, `test`, `reliability`, `security`, `dependency-review`                                                          | Verified   | P1.3                                                              |
| F22 | Medium   | Product, DX and Observability | No `make install` honouring PREFIX and DESTDIR, and no generated manpages or completions                                                                                                         | `Makefile:70-73` runs `go install` only                                                                                                             | Verified   | P1.5                                                              |
| F23 | Medium   | Product, DX and Observability | No per-format packaging directory, no `docs/packaging.md`, no container image, no distro submission (deb, rpm, apk and Arch exist only as release assets)                                        | `.goreleaser.yaml:171-192`; root listing                                                                                                            | Verified   | P1.6                                                              |
| F24 | Medium   | Product, DX and Observability | 54 ISO 20022 repositories on the owner's account, none archived; several `iso20022-*-mcp` repositories overlap `askiso-mcp`                                                                      | `gh repo list sebastienrousseau -L 600` filtered on name and description, 2026-12-09                                                                | Verified   | P2.2                                                              |
| F25 | Medium   | Architecture and Features     | Scheme profiles `sepa`, `fednow`, `chaps` and `target2` planned in Anchor P2.1 do not exist                                                                                                      | `internal/rules/profiles.go` lists six profiles, none of the four                                                                                   | Verified   | P1.7                                                              |
| F26 | Medium   | Architecture and Features     | Exceptions and investigations convert one way only (MT n92, n95, n96 to `camt.056`, `camt.110`, `camt.111`)                                                                                      | README "Known limitations"                                                                                                                          | Read       | P1.9                                                              |
| F27 | Low      | Architecture and Features     | MT940 field 61 falls back to `NMSC`: no verifiable bank-transaction-code mapping                                                                                                                 | README "Known limitations" and "What is built, and what is next"                                                                                    | Read       | P1.10                                                             |
| F28 | Low      | Verification and Reliability  | No API-breakage check on `pkg/iso20022` against the last release                                                                                                                                 | `ci.yml` job names                                                                                                                                  | Read       | P1.4                                                              |
| F29 | Low      | Product, DX and Observability | The home `<title>` and 9 page titles use U+2014; the release tone rules forbid it                                                                                                                | `curl https://askiso.io/`; `grep -rl` U+2014 on `title:` lines in `web/content`, 2026-12-09                                                         | Verified   | P0.4                                                              |
| F30 | Medium   | Product, DX and Observability | No trade mark filed for AskISO                                                                                                                                                                   | No evidence found; Blueprint section 09                                                                                                             | Claimed    | P2.3                                                              |
| F31 | Low      | Product, DX and Observability | The workspace shows remediation text but no one-click corrected message with a diff                                                                                                              | `web/_layouts/workspace.js:132` (plan 1)                                                                                                            | Read       | P2.7                                                              |
| F32 | Low      | Architecture and Features     | The LSP synchronises whole documents and has no code actions                                                                                                                                     | README "Known limitations"                                                                                                                          | Read       | P1.14                                                             |
| F33 | Medium   | Product, DX and Observability | The site promises "nothing, and that is a commitment" on cost, which forecloses option B of D1 unless reworded                                                                                   | `web/content/index.md` "What it costs"                                                                                                              | Read       | P2.4                                                              |
| F34 | Low      | Product, DX and Observability | `llms.txt` is served; the August sources advise no effort beyond one file (Ahrefs: 97% of llms.txt files got no requests, May 2026, Claimed)                                                     | `curl -I https://askiso.io/llms.txt` 200 (plan 1)                                                                                                   | Verified   | None needed: keep, no work (recorded so it is not proposed again) |
| F35 | Medium   | Product, DX and Observability | The `cbpr-2026` profile, README and site say Swift "confirms new timing by December"; Swift has set 12 June 2027 for the deferred SR2026 payments release, and the profile has no effective date | `internal/rules/profiles.go:22-23`; `README.md:502-503`; `web/content/faq.md:32`; web search on 2026-12-09 citing swift.com and Forvis Mazars       | Claimed    | P0.2                                                              |
| F36 | Low      | Product, DX and Observability | `CHANGELOG.md` `[Unreleased]` is empty while #26 and #29 are merged                                                                                                                              | `CHANGELOG.md:12-14`; `git log v0.0.8..origin/main` (6 commits)                                                                                     | Verified   | P0.1                                                              |
| F37 | Low      | Product, DX and Observability | `GEMINI.md`, the only agent-instructions file, states SemVer with "may change in any minor release", contradicting the 0.0.1-increment rule in `CONTRIBUTING.md:14` (D13); there is no AGENTS.md | `GEMINI.md` "Versioning"; `CONTRIBUTING.md:14-15`                                                                                                   | Verified   | P0.6                                                              |
| F38 | Medium   | Verification and Reliability  | 432 functions sit over the complexity ceilings, unchanged since 0.0.7, and 23 non-test Go files exceed 500 lines                                                                                 | `grep -vc '^#' scripts/complexity-baseline.txt`; `find . -name '*.go' -not -name '*_test.go' -exec wc -l`                                           | Verified   | P1.12                                                             |
| F39 | Medium   | Performance and Resources     | No throughput or latency benchmark exists, in CI or the README; nothing catches a slowdown                                                                                                       | README "Benchmarks"; `docs/BENCHMARKS.md` (7 lines, no figures)                                                                                     | Verified   | P1.11                                                             |
| F40 | Low      | Product, DX and Observability | The release workflow has no `workflow_dispatch` dry run, and archives carry no manpages or completions                                                                                           | `release.yml:9-11` (`push: tags` only); `.goreleaser.yaml:122-125` (`LICENSE*`, `README.md`, `NOTICE`)                                              | Verified   | P1.13                                                             |

## 7. The Plan

Every item is marked Kept, Modified, Added or Cut against plan 1. Plan 1's work
packages keep their WP IDs in brackets; the Anchor plan's P0.1 to P4.4, which
plan 1 recorded as its status rows, keep their IDs in brackets as "Anchor".
Items new in this version are P0.1, P0.2, P0.6 and P1.11 to P1.13. Plan 1's done
rows start at P1.20, so P1.16 to P1.19 are left free for new P1 work. Each phase
is shippable on its own. Work lands on one `feat/vX.X.X` branch per release
(patch bump +0.0.1, D13) through one pull request; commits are conventional,
signed, signed off and carry an `Assisted-by:` trailer; a bug fix starts with a
test seen to fail. Effort: S up to 3 days, M 1 to 2 weeks, L 3 to 4 weeks
(Inferred). Owner: Sebastien Rousseau for every item.

Every item keeps askiso's invariants from `GEMINI.md` and plan 1: (I1) no ISO
20022 specification content is redistributed; (I2) a missing or unreadable
catalogue is a hard error with an actionable message; (I3) generated output
validates against its schema and lints clean (`make conformance`); (I4) nothing
a user pastes leaves the machine; (I5) a mapping that cannot be verified against
a published source is reported as a gap, never guessed; (I6) coverage at or
above 97.5% on a catalogue-free runner, complexity no worse than the baseline.

### P0: Critical Fixes and Live Obligations (0.0.9)

| Item                                                             | Mark                                     | State   | Change                                                                                                                                                                                        | Done When                                                                                                                       |
| ---------------------------------------------------------------- | ---------------------------------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| P0.1 Release 0.0.9                                               | Added                                    | Next    | Write the CHANGELOG entry for #26 and #29 and the P0 fixes; tag `v0.0.9` with notes in the standard format                                                                                    | `gh release view v0.0.9 --json name` shows `askiso 0.0.9` and the notes list #26, #29 and every P0 pull request                 |
| P0.2 Deadline text matches Swift's date                          | Added                                    | Open    | Confirm Swift's notice; give `cbpr-2026` an effective date (D9) and correct `profiles.go`, the README, `web/content/faq.md`, `deadline`, `solutions`, `knowledge` and `contact`               | A lint of an unstructured address before 2027-06-12 warns and after it errors; `grep -rn "confirms new timing"` returns nothing |
| P0.3 Honest model timeouts in `ask` (WP-F09)                     | Kept                                     | Open    | No default model; a configurable timeout defaulting to 60 s with streaming; report a timeout instead of falling back silently                                                                 | An httptest server answering after 4 s gets its answer through; the fallback says the model timed out                           |
| P0.4 Title tone on the site (WP-BP3)                             | Kept                                     | Open    | Replace U+2014 in page titles with a colon; `scripts/seocheck.py` fails on it                                                                                                                 | No `<title>` on the built site contains U+2014                                                                                  |
| P0.5 Catalogue-backed conformance and differential in CI (WP-N1) | Kept                                     | Blocked | A `Conformance` job obtains the RA message sets at run time (D7 A) or on a self-hosted runner (D7 B), runs `make conformance` per push and `make differential` nightly, and uploads no schema | The job reports 4,746 of 4,746 and is required. Blocked on D7                                                                   |
| P0.6 One versioning policy for agents and contributors           | Added                                    | Open    | Replace `GEMINI.md`'s SemVer text with D13's rule; move its invariants to `AGENTS.md` (with P1.1) and keep `GEMINI.md` as a pointer                                                           | `GEMINI.md` and `CONTRIBUTING.md` state the same rule; `AGENTS.md` exists                                                       |
| P0.7 Split code from the catalogue (Anchor P0.1)                 | Kept                                     | Done    | Repository single-digit MB, `go install` works; `manifest.json` kept as the download map                                                                                                      | Done before 2026-11-23 (plan 1)                                                                                                 |
| P0.8 Catalogue search path, honest failure (Anchor P0.2)         | Kept                                     | Done    | `doctor` and `validate` exit 1 with no catalogue                                                                                                                                              | Verified in an empty directory on 2026-11-29 (plan 1)                                                                           |
| P0.9 Delete the gob cache (Anchor P0.3)                          | Kept                                     | Done    | No `.anchor.cache`                                                                                                                                                                            | Done (CHANGELOG)                                                                                                                |
| P0.10 Repair CI (Anchor P0.4)                                    | Kept                                     | Done    | 9 required checks, three-OS matrix, govulncheck, gosec, CodeQL, dependency review, SHA-pinned actions                                                                                         | Done; 9 contexts on 2026-12-09                                                                                                  |
| P0.11 Make the README true (Anchor P0.5)                         | Modified: versioning part Dropped by D13 | Done    | "When not to use", "Known limitations"; `NOTICE` carries the ISO replication sentences                                                                                                        | Done (plan 1); F35 is P0.2                                                                                                      |

### P1: Core Architecture and Performance (0.0.10 to 0.0.12)

| Item                                                                 | Mark                       | State   | Change                                                                                                                                                                   | Done When                                                                                                                       |
| -------------------------------------------------------------------- | -------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| P1.1 Governance and contributor files (WP-C8)                        | Kept                       | Open    | GOVERNANCE.md, SUPPORT.md, CITATION.cff, AGENTS.md, `.editorconfig`, `.pre-commit-config.yaml`, `.devcontainer/` booting to `make ci`, codespell in Docs Lint            | Files present; `cffconvert --validate` passes; codespell green in `Markdown`                                                    |
| P1.2 DEVELOPMENT.md, ADRs, required Website gates (WP-C2)            | Kept                       | Open    | Move README "Development" into DEVELOPMENT.md; ADRs for D10, D12, D15, D16, D18; make the Website `Build` job required                                                   | Branch protection lists the Website job; `docs/adr/` holds five records                                                         |
| P1.3 Keys, REUSE, dependency baseline (WP-C7)                        | Kept                       | Open    | `KEYS.asc` and a verification guide; `reuse lint`; `docs/dependencies.md` with a reason per module and a baseline CI holds; the OpenSSF self-assessment                  | Both checks green in `Security`; Scorecard CII-Best-Practices above 2                                                           |
| P1.4 API-breakage check on `pkg/iso20022` (WP-C6)                    | Kept                       | Open    | `gorelease -base=<last tag>` in CI; a break needs a CHANGELOG "Changed" entry                                                                                            | The job fails on a removed export and is required                                                                               |
| P1.5 `make install` and generated manpages (WP-C3)                   | Kept                       | Open    | A `GNUmakefile` with `install` and `uninstall` honouring PREFIX and DESTDIR; manpages and completions generated from cobra                                               | `make DESTDIR=/tmp/stage PREFIX=/usr install` yields `/tmp/stage/usr/share/man/man1/askiso.1` in a required `Install smoke` job |
| P1.6 Packaging directory, container, first distro submission (WP-C5) | Modified: directory per D8 | Open    | `packaging/` (D8) with an AUR PKGBUILD, a nix flake, a digest-pinned distroless image for `askiso-server`; `docs/packaging.md`; deb and rpm install tests; submit to AUR | deb and rpm install in CI; the AUR package published by the owner                                                               |
| P1.7 Remaining scheme profiles (WP-P2.1)                             | Kept                       | Blocked | Per D6: `chaps` (November 2027 enhanced data), optionally `sepa`, `fednow`, `target2`, each rule naming its source                                                       | `askiso lint --help` lists the profile with tests. Blocked on D6                                                                |
| P1.8 Deadline packs remainder (WP-P4.1)                              | Kept                       | Partial | A `translate` warning when an MT101 carries more than one instruction; CHAPS through P1.7                                                                                | A two-instruction MT101 fixture produces the warning. `investigations`, `verification-of-payee`, `cbpr-2027` exist              |
| P1.9 Exceptions and investigations, MX to MT (WP-B5.1)               | Kept                       | Open    | `camt.056`, `camt.110`, `camt.111` back to MT n92, n95, n96 with a fidelity report                                                                                       | Every exception fixture round-trips                                                                                             |
| P1.10 Bank-transaction-code mapping for MT940 (WP-B5.2)              | Kept                       | Blocked | Carry a mapping only when verified against a source                                                                                                                      | The table cites its source in code. Blocked: no verifiable published mapping found                                              |
| P1.11 Benchmarks and a generated performance table                   | Added                      | Open    | `go test -bench` suites, `make perf-table`, a regression gate, the WASM bundle size                                                                                      | README Benchmarks generated with the machine named; CI fails on drift and on a regression past the threshold                    |
| P1.12 Complexity burn-down, worst first                              | Added                      | Open    | Split the worst baseline entries and the 23 files over 500 lines, worst first, without behaviour change                                                                  | Baseline under 300 entries by 0.0.12 and under 100 by 0.0.16; no non-test file over 500 lines                                   |
| P1.13 Release dry run and archive contents                           | Added                      | Open    | `workflow_dispatch` dry run of `release.yml` (`goreleaser release --snapshot --skip=publish`); manpages and completions in archives                                      | A dry run is green before the 0.0.10 tag; `tar tzf` of an archive lists `man/askiso.1` and the completions                      |
| P1.14 LSP code actions and incremental sync (WP-P3.2)                | Kept                       | Open    | Incremental sync, code actions for mechanical fixes, formatting                                                                                                          | A `Ctry` of "France" offers a quick fix to "FR"                                                                                 |
| P1.15 TUI depth (WP-P4.2)                                            | Kept                       | Open    | Split-pane explorer, live validation, catalogue manager, version comparison                                                                                              | teatest goldens pass                                                                                                            |
| P1.20 Embedded registry (Anchor P1.1)                                | Kept                       | Done    | `internal/registry`                                                                                                                                                      | `askiso search pacs.008` returns 13 results in an empty directory (plan 1)                                                      |
| P1.21 Importer, `catalog fetch` (Anchor P1.2)                        | Kept                       | Done    | Guided fetch, never accepts the RA terms (D14)                                                                                                                           | `cmd/askiso/catalog_fetch.go`                                                                                                   |
| P1.22 Pure-Go XSD validator (Anchor P1.3)                            | Kept                       | Done    | `internal/xsd`, `internal/validator`                                                                                                                                     | Built; the gate is P0.5                                                                                                         |
| P1.23 Schema-driven generator, rail presets (Anchor P1.4)            | Kept                       | Done    | FedNow emits `ClrSysMmbId/USABA`                                                                                                                                         | Lints clean (plan 1)                                                                                                            |
| P1.24 Samples on demand (Anchor P1.5)                                | Kept                       | Done    | `cmd/askiso/sample.go`                                                                                                                                                   | Done                                                                                                                            |
| P1.25 Order-preserving conversion, structural diff (Anchor P1.6)     | Kept                       | Done    | `GrpHdr` before `CdtTrfTxInf` after a round trip; `internal/diff`                                                                                                        | Verified 2026-11-29 (plan 1)                                                                                                    |
| P1.26 Rule engine and profiles (Anchor P2.1)                         | Kept                       | Partial | Six profiles and SARIF through `action.yml`                                                                                                                              | Remainder in P1.7                                                                                                               |
| P1.27 Structured address pack (Anchor P2.2)                          | Kept                       | Done    | `--profile cbpr-2026`                                                                                                                                                    | Done; its date is P0.2                                                                                                          |
| P1.28 External code sets (Anchor P2.3)                               | Modified: by import, D15   | Done    | `askiso code --import`                                                                                                                                                   | Done                                                                                                                            |
| P1.29 Real MT to MX (Anchor P2.4)                                    | Kept                       | Done    | Seven MT types both ways, fidelity report                                                                                                                                | Remainder (exceptions back to MT) in P1.9                                                                                       |
| P1.30 MCP server (Anchor P3.1)                                       | Kept                       | Done    | `cmd/askiso-mcp`, CI "MCP handshake"; 10 tools with an empty environment (#29)                                                                                           | Listings in P2.1                                                                                                                |
| P1.31 LSP (Anchor P3.2)                                              | Kept                       | Partial | `cmd/askiso-lsp`, CI "LSP handshake"                                                                                                                                     | Remainder in P1.14                                                                                                              |
| P1.32 Harden the mock rail (Anchor P3.3)                             | Kept                       | Done    | `internal/mock/mock.go:114,122,173`                                                                                                                                      | Done                                                                                                                            |
| P1.33 CLI coverage, `batch` (Anchor P3.4)                            | Kept                       | Done    | 97.5% floor; `cmd/askiso/batch.go`                                                                                                                                       | 97.7% on 2026-12-09                                                                                                             |
| P1.34 Deadline packs (Anchor P4.1)                                   | Kept                       | Partial | `investigations`, `verification-of-payee`, `cbpr-2027`                                                                                                                   | Remainder in P1.8 and P1.7                                                                                                      |
| P1.35 TUI as flagship (Anchor P4.2)                                  | Kept                       | Partial | `internal/tui`                                                                                                                                                           | Remainder in P1.15                                                                                                              |
| P1.36 Distribution (Anchor P4.3)                                     | Kept                       | Partial | Homebrew, Scoop, deb, rpm, apk, Arch, Action, WASM site, Sigstore, SLSA, notarised macOS                                                                                 | Remainder in P1.6 and P2.1                                                                                                      |
| P1.37 Streaming and fuzzing (Anchor P4.4)                            | Kept                       | Done    | Streaming 8 MiB and up; CI fuzz smoke, ASan, MSan                                                                                                                        | Done                                                                                                                            |
| P1.38 Website, Blueprint Phase 2                                     | Kept                       | Done    | `/deadline`, `/conformance`, `/playground`, `/workspace`, `/solutions`, `/mcp`, `/legal`, generated message pages                                                        | 2,865 sitemap URLs on 2026-12-09                                                                                                |
| P1.39 Local catalogue picker (File System Access API)                | Kept                       | Done    | `web/_layouts/catalogue.js`                                                                                                                                              | Done                                                                                                                            |
| P1.40 Vulnerability SLA                                              | Kept                       | Done    | `SECURITY.md`: 24 h acknowledgement, 14 days critical and high; private reporting since #26                                                                              | Done                                                                                                                            |
| P1.41 "Not regulatory advice" boundary                               | Kept                       | Done    | README "When not to use AskISO"; `web/content/legal.md:66-67`                                                                                                            | Done                                                                                                                            |

### P2: Differentiators Backed by Research (0.0.11 to 0.0.13, and when unblocked)

| Item                                                | Mark                             | State   | Change                                                                                                                                                                                             | Done When                                                                                                       |
| --------------------------------------------------- | -------------------------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| P2.1 Distribution and distributed authority (WP-N4) | Modified: Glama manifest shipped | Partial | List `askiso-mcp` in MCP directories and the Action on the Marketplace; prepare (not send) PMPG, Sibos and podcast submissions; a monthly job records public counts (D3 A) into `docs/adoption.md` | Three independent sources cite askiso, recorded with URLs. **Partial 2026-12-04 (#29):** `glama.json` and badge |
| P2.2 Consolidate the satellites (WP-B1.2)           | Kept                             | Blocked | Per D4: archive duplicates with a pointer README, fold extras into `pain001` and `bankstatementparser`, a CI-checked family table                                                                  | Every ISO 20022 repository is in the table or archived. Blocked on D4                                           |
| P2.3 File the trade mark (WP-B1.3)                  | Kept                             | Blocked | The owner files UK and EU marks, classes 9 and 42; numbers on `/legal`                                                                                                                             | Application numbers published. Blocked on D5                                                                    |
| P2.4 Make the cost statement match D1 (WP-N5)       | Kept                             | Blocked | Reword "What it costs" on `index.md` and `solutions.md`                                                                                                                                            | Wording live and consistent with D1. Blocked on D1                                                              |
| P2.5 DORA buyer pack (WP-B4.1)                      | Kept                             | Open    | `docs/compliance/` with an Article 30 annex template, a Register of Information sheet and an exit statement, counsel review dated                                                                  | Three files with a counsel-review date                                                                          |
| P2.6 Institution tier seams (WP-B4.2)               | Kept                             | Blocked | One `Entitled` check in `askiso-server` that returns true for everyone                                                                                                                             | Every handler calls it; no behaviour change. Blocked on D1                                                      |
| P2.7 "Fix it" on the workspace (WP-BP1)             | Kept                             | Partial | Wire `internal/remediate` through the WASM bridge; a control and a diff view                                                                                                                       | `web/wasm/smoke_test.mjs` asserts the fixed message lints clean under `cbpr-2026`. Remediation text exists      |
| P2.8 Hosted answer engine (WP-BP2)                  | Cut                              | Dropped | Not planned unless D2 is B                                                                                                                                                                         | D2 decided                                                                                                      |
| P2.9 Solution pages by segment (WP-BP3b)            | Cut                              | Dropped | None until a customer story exists (D17)                                                                                                                                                           | A real customer story per page                                                                                  |

### Item Detail

#### P0.1. Release 0.0.9

- **Problem:** F36. Six commits (#26, #29) sit above v0.0.8 since 2026-12-04,
  among them the ws advisory fix and nine action bumps, and `CHANGELOG.md`
  `[Unreleased]` is empty.
- **Change:** a `[0.0.9]` CHANGELOG section (Security: ws 8.23.0 and the npm
  override; Changed: noreply authorship, private vulnerability reporting, action
  and npm bumps, `glama.json`; Fixed: P0.2 to P0.4 and P0.6 as they land); tag
  `v0.0.9` signed; notes in the REPO-STANDARD.md release format; post-publish
  audit of title and sections.
- **Files:** `CHANGELOG.md`, `docs/releases/v0.0.9.md`.
- **Interface:** none beyond the items it carries.

```bash
git tag -s v0.0.9 -m "askiso v0.0.9" && gh release view v0.0.9 --json name,body
```

- **Test first:** `scripts/readme-check.sh` and the release workflow's macOS
  verification run on the tag; the post-publish audit fails on a title other
  than `askiso 0.0.9`.
- **Done when:** the release is published, titled `askiso 0.0.9`, and its
  "What's Changed" lists #26, #29 and the P0 pull requests.
- **Gate:** the Release workflow and its macOS verification job.
- **Breaking:** P0.3 changes `ask` without a configured model (see P0.3).
- **Rollback:** delete the release and tag before anyone installs; otherwise
  ship 0.0.10.
- **Effort:** S · **Depends on:** P0.2 · **Owner:** Sebastien Rousseau

#### P0.2. Deadline Text Matches Swift's Date

- **Problem:** F35. `internal/rules/profiles.go:22-23` says Swift "confirms new
  timing by December"; `README.md:502-503` says Swift "will confirm replacement
  timing"; `web/content/faq.md:32` and the `deadline`, `solutions`, `knowledge`
  and `contact` pages speak of November 2026. Search results on 2026-12-09
  report 12 June 2027 for the deferred SR2026 payments release (Claimed).
  `cbpr-2026` has no effective date, so its address findings are errors today,
  before the network rejects anything.
- **Change:** first open Swift's notice and record its URL and date in
  `docs/COMPLIANCE.md`. Then, per D9 B, give `cbpr-2026` an effective date of
  2027-06-12 in one constant, report findings as warnings before it and errors
  from it (as `cbpr-2027` does), and rewrite the dated copy in the README, the
  profile description and the site.
- **Files:** `internal/rules/profiles.go`, `internal/rules/address.go`,
  `internal/rules/*_test.go`, `README.md`, `docs/COMPLIANCE.md`,
  `web/content/faq.md`, `web/content/deadline.md`, `web/content/solutions.md`,
  `web/content/knowledge.md`, `web/content/contact.md`.
- **Interface:** `--profile cbpr-2026` severity depends on the date; an
  `--as-of` date flag lets CI check the future verdict.

```bash
askiso lint payment.xml --profile cbpr-2026 --as-of 2027-06-12
```

- **Test first:** a table test with a fully unstructured address that expects a
  warning on 2027-06-11 and an error on 2027-06-12; today it returns an error on
  both.
- **Done when:** the test passes; `grep -rn "confirms new timing\|will confirm
  replacement timing" README.md internal web/content` returns nothing; the
  site's FAQ names the date and links Swift's notice.
- **Gate:** the `Test` matrix, `README template` (required); Website.
- **Breaking:** yes for CI users who relied on `cbpr-2026` errors before
  2027-06-12: they now get warnings; `--as-of` or `--strict` restores the error.
  CHANGELOG "Changed".
- **Rollback:** revert; the profile returns to errors on every date.
- **Effort:** S · **Depends on:** D9, Swift's notice read · **Owner:** Sebastien
  Rousseau

#### P0.3. Honest Model Timeouts in `ask` (WP-F09)

- **Problem:** F9. `internal/ai/ai.go:534` gives Ollama 3 s, `:483` gives the
  HTTP client 5 s, and `:540` defaults the model to `llama3`, so a real answer
  from a local model is discarded and the user sees the fallback.
- **Change:** no default model (require `OLLAMA_MODEL`, or say so); a
  configurable timeout defaulting to 60 s with streaming; report a timeout
  instead of falling back silently.
- **Files:** `internal/ai/ai.go`, `internal/ai/ai_test.go`, README "Environment
  variables".
- **Interface:** a new environment variable.

```bash
ASKISO_AI_TIMEOUT=60s askiso ask "why is CBPR-ADDR-002 an error"
```

- **Test first:** an httptest server that answers after 4 s; today the answer is
  discarded.
- **Done when:** that test passes and the fallback prints that the model timed
  out.
- **Gate:** the `Test` matrix (required).
- **Breaking:** `ask` without a configured model no longer calls `llama3`;
  CHANGELOG "Changed".
- **Rollback:** revert; no data.
- **Effort:** S · **Depends on:** none · **Owner:** Sebastien Rousseau

#### P0.4. Title Tone on the Site (WP-BP3)

- **Problem:** F29. The home `<title>` and 9 `title:` lines in `web/content`
  carry U+2014.
- **Change:** replace it with a colon; add a check to `scripts/seocheck.py`
  against the built site.
- **Files:** `web/content/*.md`, `scripts/seocheck.py`.
- **Interface:** page titles change; URLs do not.

```text
AskISO: ISO 20022 validator and CBPR+ SR2025 workspace
```

- **Test first:** seocheck fails on a title containing U+2014; it passes today
  because no such rule exists.
- **Done when:** no `<title>` on the built site contains U+2014.
- **Gate:** Website (required after P1.2).
- **Breaking:** none.
- **Rollback:** revert the copy.
- **Effort:** S · **Depends on:** none · **Owner:** Sebastien Rousseau

#### P0.5. Catalogue-Backed Conformance and Differential in CI (WP-N1)

- **Problem:** F16. README "Development" says `make conformance` and `make
  differential` never run in CI; Architecture and Verification cap at 8 while
  the headline figure rests on a manual run.
- **Change:** a `Conformance` job that obtains the RA message sets at run time
  (D7 A) or runs on a self-hosted runner holding the owner's catalogue (D7 B);
  `make conformance` per push to `main`, `make differential` nightly; no schema
  uploaded as an artifact; the 4,746 and 1,035 and 3,711 figures printed in the
  job summary.
- **Files:** `.github/workflows/ci.yml`, `Makefile:175-203`,
  `scripts/fetch-catalogue-ci.sh` (new).
- **Interface:** none for users.

```bash
make conformance CATALOG="$RUNNER_TEMP/catalog"
```

- **Test first:** a deliberately wrong expectation in the conformance
  known-defects list turns the job red.
- **Done when:** the job is green, reports 4,746 of 4,746, and is a required
  check.
- **Gate:** `Conformance` (to be required).
- **Breaking:** none.
- **Rollback:** remove the job; no user data.
- **Effort:** M · **Depends on:** D7, the RA endpoint spike (Anchor P1.2) ·
  **Owner:** Sebastien Rousseau

#### P0.6. One Versioning Policy for Agents and Contributors

- **Problem:** F37. `GEMINI.md` tells agents "Semantic Versioning 2.0.0 ... may
  change in any minor release"; `CONTRIBUTING.md:14-15` and D13 say every
  release adds 0.0.1 until v0.0.999.
- **Change:** move `GEMINI.md`'s non-negotiables into `AGENTS.md` with D13's
  rule, the signing and sign-off rules and the CI-green expectation; reduce
  `GEMINI.md` to a pointer.
- **Files:** `AGENTS.md` (new), `GEMINI.md`.
- **Interface:** none.

```text
AGENTS.md: "Versioning", "Non-negotiables", "Before you push"
```

- **Test first:** a `docs-lint` step that fails when `AGENTS.md` is missing or
  does not contain "0.0.1"; fails today.
- **Done when:** the step passes and `GEMINI.md` links `AGENTS.md`.
- **Gate:** `Markdown` (required).
- **Breaking:** none.
- **Rollback:** revert.
- **Effort:** S · **Depends on:** none · **Owner:** Sebastien Rousseau

#### P1.1. Governance and Contributor Files (WP-C8)

- **Problem:** F19.
- **Change:** GOVERNANCE.md, SUPPORT.md, CITATION.cff, `.editorconfig`,
  `.pre-commit-config.yaml` (gofmt, markdownlint, codespell), `.devcontainer/`
  that boots to `make ci`, codespell in Docs Lint; AGENTS.md comes from P0.6.
- **Files:** those paths, `.github/workflows/docs-lint.yml`.
- **Interface:** none.

```text
GOVERNANCE.md  SUPPORT.md  CITATION.cff  .editorconfig  .pre-commit-config.yaml  .devcontainer/devcontainer.json
```

- **Test first:** a codespell step that fails on a seeded typo.
- **Done when:** files present; `cffconvert --validate` passes; codespell green.
- **Gate:** `Markdown` plus the codespell step (required).
- **Breaking:** none.
- **Rollback:** revert the commit.
- **Effort:** S · **Depends on:** P0.6 · **Owner:** Sebastien Rousseau

#### P1.2. DEVELOPMENT.md, ADRs, Required Website Gates (WP-C2)

- **Problem:** F20.
- **Change:** move README "Development" detail into DEVELOPMENT.md (toolchain,
  every CI gate reproduced locally, test layout, release model); ADRs for D10,
  D12, D15, D16, D18; mark the Website workflow's `Build` job required.
- **Files:** `DEVELOPMENT.md`, `docs/adr/0001-*.md` to `0005-*.md`, branch
  protection.
- **Interface:** none.

```text
docs/adr/0001-ship-the-tool-not-the-catalogue.md
```

- **Test first:** a pull request that adds a broken internal link fails the
  now-required Website check.
- **Done when:** branch protection lists the Website job and `docs/adr/` holds
  five records.
- **Gate:** Website (required).
- **Breaking:** none.
- **Rollback:** remove the required context.
- **Effort:** S · **Depends on:** none · **Owner:** Sebastien Rousseau

#### P1.3. Keys, REUSE, Dependency Baseline (WP-C7)

- **Problem:** F21; Scorecard CII-Best-Practices 2.
- **Change:** publish `KEYS.asc` (the SSH tag-signing key, `allowed_signers`
  form) with a verification guide; `REUSE.toml` and `reuse lint`;
  `docs/dependencies.md` with a reason per module (12 direct today) and a
  baseline count CI holds; a check that the npm `ws` override stays; complete
  the OpenSSF best-practices form.
- **Files:** `KEYS.asc`, `REUSE.toml`, `docs/dependencies.md`,
  `scripts/dep-baseline.sh`, `.github/workflows/ci.yml`.
- **Interface:** none.

```bash
reuse lint && scripts/dep-baseline.sh --check
```

- **Test first:** adding a module to `go.mod` without updating the inventory
  fails the baseline check.
- **Done when:** both checks are green in `Security` and Scorecard
  CII-Best-Practices rises above 2.
- **Gate:** `Security` (required).
- **Breaking:** none.
- **Rollback:** revert.
- **Effort:** S · **Depends on:** none · **Owner:** Sebastien Rousseau

#### P1.4. API-Breakage Check on `pkg/iso20022` (WP-C6)

- **Problem:** F28.
- **Change:** run `gorelease` against the last tag in CI; a break needs a
  CHANGELOG "Changed" entry.
- **Files:** `.github/workflows/ci.yml`.
- **Interface:** none.

```bash
go run golang.org/x/exp/cmd/gorelease@latest -base=v0.0.8
```

- **Test first:** removing an exported function on a branch makes the job fail.
- **Done when:** the job is green on `main` and required.
- **Gate:** `API compatibility` (to be required).
- **Breaking:** none.
- **Rollback:** remove the job.
- **Effort:** S · **Depends on:** none · **Owner:** Sebastien Rousseau

#### P1.5. `make install` and Generated Manpages (WP-C3)

- **Problem:** F22. `Makefile:70-73` runs `go install` only.
- **Change:** a `GNUmakefile` with `install` and `uninstall` honouring PREFIX
  (default `/usr/local`) and DESTDIR, installing the four binaries, manpages and
  completions to FHS paths; manpages and completions generated from cobra at
  build time, never committed.
- **Files:** `GNUmakefile`, `scripts/gen-man/main.go`,
  `.github/workflows/ci.yml`.
- **Interface:**

```bash
make DESTDIR=/tmp/stage PREFIX=/usr install
```

- **Test first:** a CI job asserting `/tmp/stage/usr/share/man/man1/askiso.1`
  exists; fails today.
- **Done when:** `Install smoke` is green and required.
- **Gate:** `Install smoke` (to be required).
- **Breaking:** none.
- **Rollback:** delete `GNUmakefile`.
- **Effort:** M · **Depends on:** none · **Owner:** Sebastien Rousseau

#### P1.6. Packaging Directory, Container, First Distro Submission (WP-C5)

- **Problem:** F23; Anchor P4.3 remainder.
- **Change:** per D8, `packaging/` with an AUR PKGBUILD, a nix flake and a
  digest-pinned distroless image for `askiso-server`; `docs/packaging.md` for
  distro maintainers (licence grant, toolchain policy, offline tests, signature
  checks); deb and rpm install tests in containers; submit to AUR.
- **Files:** `packaging/**`, `docs/packaging.md`, `.goreleaser.yaml`,
  `.github/workflows/ci.yml`.
- **Interface:**

```bash
docker run --rm ghcr.io/sebastienrousseau/askiso-server:0.0.11 -catalog /catalog
```

- **Test first:** a container smoke that POSTs a message and expects a JSON
  verdict.
- **Done when:** deb and rpm install in CI; the AUR package is published by the
  owner.
- **Gate:** a `Packages` job.
- **Breaking:** none.
- **Rollback:** stop publishing the image; orphan the AUR package.
- **Effort:** M · **Depends on:** P1.5, D8 · **Owner:** Sebastien Rousseau

#### P1.7. Remaining Scheme Profiles (WP-P2.1)

- **Problem:** F25.
- **Change:** per D6, add `chaps` (November 2027 enhanced data: purpose codes,
  LEI, structured remittance), and optionally `sepa`, `fednow`, `target2`, each
  rule naming its governing source and carrying an effective date.
- **Files:** `internal/rules/chaps.go`, `internal/rules/profiles.go`, tests,
  README "Rule profiles".
- **Interface:**

```bash
askiso lint payment.xml --profile chaps
```

- **Test first:** a `pacs.008` without an LEI fails under `chaps` after the
  effective date and warns before it; fails today with "unknown profile".
- **Done when:** the profile is listed in `askiso lint --help` with tests.
- **Gate:** the `Test` matrix (required).
- **Breaking:** none (a dated profile warns until its date).
- **Rollback:** remove the profile.
- **Effort:** M · **Depends on:** D6, P0.2 (the date mechanism) · **Owner:**
  Sebastien Rousseau

#### P1.8. Deadline Packs Remainder (WP-P4.1)

- **Problem:** Anchor P4.1: the MT101 multi-instruction rejection rule is not
  modelled.
- **Change:** a `translate` warning when an MT101 carries more than one
  instruction, naming the rule; CHAPS through P1.7.
- **Files:** `internal/swift`, `internal/translator`.
- **Interface:** the fidelity report gains a rule line.

```text
MT101-MULTI: multi-instruction MT101 is rejected on FINplus; split before converting
```

- **Test first:** a two-instruction MT101 fixture produces the warning.
- **Done when:** the fixture test is green.
- **Gate:** the `Test` matrix (required).
- **Breaking:** none.
- **Rollback:** revert.
- **Effort:** S · **Depends on:** none · **Owner:** Sebastien Rousseau

#### P1.9. Exceptions and Investigations, MX to MT (WP-B5.1)

- **Problem:** F26.
- **Change:** `camt.056`, `camt.110`, `camt.111` back to MT n92, n95, n96 with a
  fidelity report; no invented codes (I5).
- **Files:** `internal/translator`, `internal/swift`.
- **Interface:**

```bash
askiso translate camt110.xml --to mt --report
```

- **Test first:** a round trip of the existing MT n95 fixtures returns an
  equivalent MT; fails today with "not implemented".
- **Done when:** every exception fixture round-trips.
- **Gate:** the `Test` matrix (required).
- **Breaking:** none.
- **Rollback:** revert.
- **Effort:** M · **Depends on:** none · **Owner:** Sebastien Rousseau

#### P1.10. Bank-Transaction-Code Mapping for MT940 (WP-B5.2)

- **Problem:** F27.
- **Change:** carry a mapping only when it can be verified against a source;
  otherwise keep `NMSC` and the report line.
- **Files:** `internal/translator`.
- **Interface:** none.

```text
BTC PMNT/RCDT/ESCT -> MT940 NTRF (source: <document, version>)
```

- **Test first:** a known bank transaction code maps to the source's MT code.
- **Done when:** the mapping table cites its source in code.
- **Gate:** the `Test` matrix (required).
- **Breaking:** MT940 output changes (a behaviour change is breaking per README
  "Stability guarantees"); CHANGELOG entry.
- **Rollback:** revert to `NMSC`.
- **Effort:** S once a source exists · **Depends on:** the owner finds a source
  · **Owner:** Sebastien Rousseau

#### P1.11. Benchmarks and a Generated Performance Table

- **Problem:** F39. No throughput or latency figure exists; README "Benchmarks"
  lists two memory figures with "Not recorded" as the environment.
- **Change:** `go test -bench` suites for buffered and streaming validation,
  lint per profile, translate per MT type and generate, on committed synthetic
  fixtures (no catalogue content: schemas come from the CI catalogue of P0.5, or
  the embedded paths only); `make perf-table` writes the README table with the
  machine named; a `Benchmarks` job compares against `main` with `benchstat` and
  fails past a stated threshold; the WASM bundle size recorded.
- **Files:** `internal/validator/bench_test.go`, `internal/rules/bench_test.go`,
  `internal/translator/bench_test.go`, `scripts/perf-table.sh`, `Makefile`,
  `.github/workflows/ci.yml`, `README.md`, `docs/BENCHMARKS.md`.
- **Interface:**

```bash
make perf-table && git diff --exit-code README.md
```

- **Test first:** the drift check fails when the README table differs from the
  generated one; fails today (no generator).
- **Done when:** the table is generated, the drift check is in CI, and a
  deliberate slowdown on a branch fails the `Benchmarks` job.
- **Gate:** `Benchmarks` (to be required).
- **Breaking:** none.
- **Rollback:** remove the job and the target.
- **Effort:** M · **Depends on:** none (schema-backed rows after P0.5) ·
  **Owner:** Sebastien Rousseau

#### P1.12. Complexity Burn-Down, Worst First

- **Problem:** F38. 432 functions over cyclomatic 10 or cognitive 15
  (`scripts/complexity-baseline.txt`), unchanged since 0.0.7; 23 non-test Go
  files over 500 lines.
- **Change:** each release refactors the worst baseline entries and the longest
  files, with no behaviour change, structural commits separate from behavioural
  ones; the gate gains the 500-line file limit with its own shrinking baseline.
- **Files:** `scripts/complexity-baseline.txt`, `scripts/complexity.sh` (or the
  `complexity` target in `Makefile:557`), the files concerned.
- **Interface:** none.

```bash
make complexity && grep -vc '^#' scripts/complexity-baseline.txt
```

- **Test first:** the existing characterisation tests per package stay green
  before and after each split; the gate fails on a new function over a ceiling.
- **Done when:** under 300 entries by 0.0.12, under 100 by 0.0.16, no non-test
  file over 500 lines.
- **Gate:** the complexity step in `Lint` (required).
- **Breaking:** none.
- **Rollback:** revert the refactor commit.
- **Effort:** L, spread over releases · **Depends on:** none · **Owner:**
  Sebastien Rousseau

#### P1.13. Release Dry Run and Archive Contents

- **Problem:** F40. `release.yml` runs only on tag push; archives hold
  `LICENSE*`, `README.md` and `NOTICE`, no manpages or completions.
- **Change:** a `workflow_dispatch` input that runs GoReleaser with `--snapshot
  --skip=publish` and the macOS verification on the snapshot; archives include
  the P1.5 manpages and completions.
- **Files:** `.github/workflows/release.yml`, `.goreleaser.yaml`.
- **Interface:**

```bash
gh workflow run release.yml -f dry_run=true
```

- **Test first:** the dry run fails today (no `workflow_dispatch` trigger).
- **Done when:** a dry run is green before the 0.0.10 tag and `tar tzf
  askiso_0.0.10_linux_amd64.tar.gz` lists `man/askiso.1` and the completions.
- **Gate:** the Release workflow (dry run before each tag).
- **Breaking:** none.
- **Rollback:** remove the trigger.
- **Effort:** S · **Depends on:** P1.5 · **Owner:** Sebastien Rousseau

#### P1.14. LSP Code Actions and Incremental Sync (WP-P3.2)

- **Problem:** F32.
- **Change:** incremental text sync, code actions for mechanical fixes (a
  country name to its alpha-2 code), formatting.
- **Files:** `internal/lsp`.
- **Interface:** LSP capabilities.

```json
{"textDocumentSync": 2, "codeActionProvider": true}
```

- **Test first:** the LSP handshake test asserts `codeActionProvider`; fails
  today.
- **Done when:** a `Ctry` of "France" offers a quick fix to "FR".
- **Gate:** the LSP handshake check in the `Test` matrix (required).
- **Breaking:** none.
- **Rollback:** revert.
- **Effort:** M · **Depends on:** none · **Owner:** Sebastien Rousseau

#### P1.15. TUI Depth (WP-P4.2)

- **Problem:** Anchor P4.2: split-pane explorer, live validation, catalogue
  manager, version comparison.
- **Change:** as listed, behind the existing keys.
- **Files:** `internal/tui`.
- **Interface:** new keys documented in README "TUI keys".

```text
tab: switch pane   v: validate buffer   d: diff versions
```

- **Test first:** a teatest golden for the split pane.
- **Done when:** the golden tests pass.
- **Gate:** the `Test` matrix (required).
- **Breaking:** none.
- **Rollback:** revert.
- **Effort:** L · **Depends on:** none · **Owner:** Sebastien Rousseau

#### P1.26. Rule Engine and Profiles (Anchor P2.1)

- **Problem:** six profiles ship; four scheme profiles do not (F25).
- **Change:** none here; the remainder is P1.7.
- **Files:** `internal/rules/profiles.go`.
- **Interface:** none.

```text
remainder carried by P1.7
```

- **Test first:** see P1.7.
- **Done when:** P1.7 is Done or Dropped by D6.
- **Gate:** the `Test` matrix (required).
- **Breaking:** none.
- **Rollback:** not applicable.
- **Effort:** none here · **Depends on:** P1.7 · **Owner:** Sebastien Rousseau

#### P1.31. LSP (Anchor P3.2)

- **Problem:** whole-document sync, no code actions (F32).
- **Change:** none here; the remainder is P1.14.
- **Files:** `cmd/askiso-lsp`, `internal/lsp`.
- **Interface:** none.

```text
remainder carried by P1.14
```

- **Test first:** see P1.14.
- **Done when:** P1.14 is Done.
- **Gate:** the LSP handshake check (required).
- **Breaking:** none.
- **Rollback:** not applicable.
- **Effort:** none here · **Depends on:** P1.14 · **Owner:** Sebastien Rousseau

#### P1.34. Deadline Packs (Anchor P4.1)

- **Problem:** CHAPS enhanced data and the MT101 multi-instruction rule are not
  checks; `cbpr-2026` carries no date (F35).
- **Change:** none here; the remainder is P0.2, P1.7 and P1.8.
- **Files:** `internal/rules`, `internal/translator`.
- **Interface:** none.

```text
remainder carried by P0.2, P1.7, P1.8
```

- **Test first:** see those items.
- **Done when:** P0.2 and P1.8 are Done and P1.7 is Done or Dropped.
- **Gate:** the `Test` matrix (required).
- **Breaking:** see P0.2.
- **Rollback:** not applicable.
- **Effort:** none here · **Depends on:** P0.2, P1.7, P1.8 · **Owner:**
  Sebastien Rousseau

#### P1.35. TUI as Flagship (Anchor P4.2)

- **Problem:** the TUI is a browser, not yet a workbench.
- **Change:** none here; the remainder is P1.15.
- **Files:** `internal/tui`.
- **Interface:** none.

```text
remainder carried by P1.15
```

- **Test first:** see P1.15.
- **Done when:** P1.15 is Done.
- **Gate:** the `Test` matrix (required).
- **Breaking:** none.
- **Rollback:** not applicable.
- **Effort:** none here · **Depends on:** P1.15 · **Owner:** Sebastien Rousseau

#### P1.36. Distribution (Anchor P4.3)

- **Problem:** no container image, no distro submission, no directory listings
  (F23, F17).
- **Change:** none here; the remainder is P1.6 and P2.1.
- **Files:** `.goreleaser.yaml`.
- **Interface:** none.

```text
remainder carried by P1.6, P2.1
```

- **Test first:** see those items.
- **Done when:** P1.6 and P2.1 are Done.
- **Gate:** a `Packages` job (P1.6).
- **Breaking:** none.
- **Rollback:** not applicable.
- **Effort:** none here · **Depends on:** P1.6, P2.1 · **Owner:** Sebastien
  Rousseau

#### P2.1. Distribution and Distributed Authority (WP-N4)

- **Problem:** F17. #29 added `glama.json` and the badge; no listing,
  Marketplace entry or count log exists.
- **Change:** list `askiso-mcp` on Glama and the MCP directories; list the
  Action on the Marketplace; prepare (not send) PMPG, Sibos and one podcast
  submission for the owner; a monthly scheduled job records public counts (D3 A)
  into `docs/adoption.md`.
- **Files:** `.github/workflows/adoption.yml` (new), `scripts/adoption.sh`
  (new), `docs/adoption.md`.
- **Interface:** none.

```bash
gh api "repos/sebastienrousseau/askiso/releases?per_page=100" --jq '[.[].assets[].download_count]|add'
```

- **Test first:** the job's script, run once, writes a dated row; fails today
  because the file does not exist.
- **Done when:** three independent sources cite askiso, recorded with URLs in
  `docs/adoption.md`.
- **Gate:** the scheduled `Adoption` job.
- **Breaking:** none.
- **Rollback:** delete the listings and the job.
- **Effort:** M, mostly owner time · **Depends on:** D3 · **Owner:** Sebastien
  Rousseau

#### P2.2. Consolidate the Satellites (WP-B1.2)

- **Problem:** F24: 54 ISO 20022 repositories, none archived.
- **Change:** per D4: archive satellites askiso duplicates, with a pointer
  README; fold extras into `pain001` and `bankstatementparser`; a CI-checked
  family table in the askiso README.
- **Files:** satellite READMEs; `README.md` "The AskISO ecosystem";
  `scripts/family-table.sh`.
- **Interface:** archived repositories stay readable; package names unchanged
  until a deprecation window passes.

```bash
gh repo archive sebastienrousseau/iso20022-mcp
```

- **Test first:** the family-table check fails when a listed repository is
  neither archived nor in the table.
- **Done when:** every ISO 20022 repository is in the table or archived.
- **Gate:** `README template` extended (required).
- **Breaking:** yes for anyone installing a satellite; a DEPRECATIONS entry in
  each.
- **Rollback:** `gh repo unarchive`; stars and links preserved.
- **Effort:** M · **Depends on:** D4 · **Owner:** Sebastien Rousseau

#### P2.3. File the Trade Mark (WP-B1.3)

- **Problem:** F30.
- **Change:** the owner files UK and EU marks in classes 9 and 42; the
  application numbers go on `web/content/legal.md`.
- **Files:** `web/content/legal.md`.
- **Interface:** none.

```text
AskISO: UK application (pending), EUTM application (pending)
```

- **Test first:** not applicable (a legal filing); the check is the application
  number on the page.
- **Done when:** application numbers are published.
- **Gate:** none.
- **Breaking:** none.
- **Rollback:** irreversible once filed (fees spent).
- **Effort:** S plus fees · **Depends on:** D5 · **Owner:** Sebastien Rousseau

#### P2.4. Make the Cost Statement Match D1 (WP-N5)

- **Problem:** F33.
- **Change:** reword "What it costs" in `web/content/index.md` and
  `web/content/solutions.md` so the free promise covers the toolchain and
  correctness forever and states what a future support contract would cover.
- **Files:** those two files.
- **Interface:** URLs unchanged.

```text
The tools are free forever. If we ever charge, it will be for support and signed evidence, never for a check.
```

- **Test first:** none in code; the readability gate must stay green.
- **Done when:** the wording is live and consistent with D1.
- **Gate:** Website.
- **Breaking:** a public promise changes; announce it in the news page.
- **Rollback:** revert the copy.
- **Effort:** S · **Depends on:** D1 · **Owner:** Sebastien Rousseau

#### P2.5. DORA Buyer Pack (WP-B4.1)

- **Problem:** F18.
- **Change:** `docs/compliance/` with a DORA Article 30 contract annex template,
  a Register of Information data sheet, and an exit and portability statement;
  counsel review recorded with its date.
- **Files:** `docs/compliance/dora-art30.md`,
  `docs/compliance/register-of-information.md`, `docs/compliance/exit-plan.md`.
- **Interface:** linked from `/legal` and the README.

```text
docs/compliance/register-of-information.md
```

- **Test first:** a docs check that fails while any of the three files is
  missing.
- **Done when:** three files are present with a counsel-review date.
- **Gate:** a presence check in Docs Lint.
- **Breaking:** none.
- **Rollback:** remove the files.
- **Effort:** M plus counsel (about a week, Blueprint estimate, Inferred) ·
  **Depends on:** D1 · **Owner:** Sebastien Rousseau

#### P2.6. Institution Tier Seams (WP-B4.2)

- **Problem:** The Build Plan section 06: pricing must be a decision, not a
  rebuild; the entitlement pattern exists in `iso20022-bank-profile-mcp`
  (`ISO20022_BANK_PROFILE_ENTITLEMENTS`, Claimed).
- **Change:** one entitlement check in `askiso-server` that returns true for
  everyone; a clean split between stateless checks and stateful features
  (catalogue history, evidence packs).
- **Files:** `internal/server/entitlement.go` (new).
- **Interface:**

```go
func Entitled(ctx context.Context, feature Feature) bool // always true today
```

- **Test first:** a test asserting every handler calls `Entitled`; fails today.
- **Done when:** the test is green with no behaviour change.
- **Gate:** the `Test` matrix (required).
- **Breaking:** none.
- **Rollback:** remove the function.
- **Effort:** S · **Depends on:** D1 · **Owner:** Sebastien Rousseau

#### P2.7. "Fix It" on the Workspace (WP-BP1)

- **Problem:** F31; The Build Plan section 04: a broken `pacs.008` above the
  fold with one "Fix it" control that shows the corrected message beside the
  original as a diff.
- **Change:** wire `internal/remediate` through the WASM bridge; add the control
  and a diff view; keep a running score across pasted messages, no account.
- **Files:** `web/wasm/main.go`, `web/_layouts/workspace.js`,
  `web/content/index.md`.
- **Interface:** a new WASM export.

```js
askiso.remediate(xml) // returns { fixed, diff, findings }
```

- **Test first:** `web/wasm/smoke_test.mjs` asserts the fixed message lints
  clean under `cbpr-2026`.
- **Done when:** the smoke test is green and the control is live.
- **Gate:** Website (required after P1.2).
- **Breaking:** none.
- **Rollback:** hide the control.
- **Effort:** M · **Depends on:** P1.2 · **Owner:** Sebastien Rousseau

### Release Map

| Release          | Phase  | Items                                          | Breaking                                                                    | Categories Lifted                                        | Target                        |
| ---------------- | ------ | ---------------------------------------------- | --------------------------------------------------------------------------- | -------------------------------------------------------- | ----------------------------- |
| 0.0.9            | P0     | P0.1 carrying #26, #29, P0.2, P0.3, P0.4, P0.6 | Yes: `cbpr-2026` warns before 2027-06-12 (P0.2); `ask` needs a model (P0.3) | Product, DX and Observability, Security and Supply Chain | Next (2026-12)                |
| 0.0.10           | P1     | P1.1, P1.2, P1.3, P1.4, P1.5, P1.13            | No                                                                          | Verification and Reliability, Security and Supply Chain  | 2027-01 (Inferred)            |
| 0.0.11           | P1, P2 | P1.6, P1.8, P1.11, P1.12 (first cut), P2.1     | No                                                                          | Performance and Resources, Product, DX and Observability | 2027-01 to 2027-02 (Inferred) |
| 0.0.12           | P1, P2 | P1.9, P1.14, P2.7, P1.12 (under 300)           | No                                                                          | Architecture and Features                                | 2027-02 (Inferred)            |
| 0.0.13           | P1     | P1.15                                          | No                                                                          | Architecture and Features                                | 2027-03 (Inferred)            |
| After D7         | P0     | P0.5                                           | No                                                                          | Verification and Reliability, Architecture and Features  | When D7 is made               |
| After D6         | P1     | P1.7                                           | No (dated profile)                                                          | Architecture and Features                                | Before 2027-11 (CHAPS)        |
| After D1, D4, D5 | P2     | P2.2, P2.3, P2.4, P2.5, P2.6                   | P2.2 for satellite users                                                    | Product, DX and Observability                            | When decided                  |
| After a source   | P1     | P1.10                                          | Yes: MT940 output                                                           | Architecture and Features                                | When a source exists          |

Plan 1's map (0.0.9 = M9: WP-N1, C8, C2, C7, C6, F09; 0.0.10 = M10: WP-C3, C5,
N4, B1.2, B1.3; 0.0.11 = M11: WP-N5, B4.1, B4.2, P2.1, P4.1, B5.1, B5.2, BP1,
BP3) is Modified: 0.0.9 is narrowed to what can ship this month without D7 (P0.5
waits on it), the deadline fix joins it, and the owner-decision items leave the
numbered releases until decided. Every release also clears the hygiene gate
(alerts, govulncheck, `npm audit`) first, ships a CHANGELOG section and standard
notes, and passes the nine required checks. Dependencies: P0.2 before P0.1 and
P1.7; P0.6 before P1.1; P1.5 before P1.6 and P1.13; P1.2 before P0.4's gate and
P2.7.

**This week:** (1) open Swift's SR2026 notice and record it, then P0.2 with D9
B; (2) P0.6 and P0.3, test first; (3) the CHANGELOG entry and the 0.0.9 tag
(P0.1). In parallel, the owner decides D7 so P0.5 can start.

## 8. Risks and Trade-offs

| Risk or Trade-off                                                                  | Likelihood | Impact | Mitigation                                                                                                  | Trigger to Act                                   |
| ---------------------------------------------------------------------------------- | ---------- | ------ | ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| Post-deadline collapse: urgency fades once the 2027-06-12 date passes              | High       | High   | Steady-state value: testing, translation, investigations, CI gating, CHAPS in November 2027                 | Site and download counts fall two months running |
| Swift moves the SR2026 date again, and the site and profile go stale a second time | Medium     | Medium | One date constant and one sourced line in `docs/COMPLIANCE.md` (P0.2); a quarterly check of Swift's notices | Any new Swift notice on SR2026                   |
| P0.2 turns `cbpr-2026` errors into warnings and a CI user misses a real gap        | Low        | Medium | `--as-of` and `--strict` documented in the CHANGELOG; the Action shows warnings as annotations              | A user report of a missed address error          |
| Swift ships good developer tooling                                                 | Medium     | High   | Stay complementary: the local pre-check before the authoritative run; own MCP and CI                        | MyStandards announces a CLI or API               |
| Catalogue friction stops casual adoption                                           | Medium     | High   | Keep the no-catalogue tier strong; folder picker; `catalog fetch` guidance                                  | Users report stalls at `validate`                |
| The RA endpoint refuses automated downloads, so P0.5 needs a self-hosted runner    | Medium     | Medium | D7 B: a runner holding the owner's catalogue, never uploading schemas                                       | The spike gets a 403, a captcha or a terms page  |
| Banks will not buy from one person                                                 | Medium     | High   | Continuity plan, escrow, a second maintainer, or a partner who fronts contracts                             | The first procurement questionnaire              |
| ISO or the RA objects to registry metadata or naming                               | Low        | Medium | No redistribution; `NOTICE` sentences; a counsel opinion (two hours, Blueprint estimate)                    | Any contact from ISO or the RA                   |
| Scope collapse across 54 repositories                                              | High       | Medium | P2.2 before new features; this plan covers askiso only                                                      | A release slips because of satellite maintenance |
| A hosted feature drifts in and makes askiso a processor                            | Low        | High   | D2 recorded; no hosted path without D2 B                                                                    | A pull request adds a network call from the site |
| The 0.0.x policy reads as immature to buyers                                       | Medium     | Low    | "Stability guarantees" states what each release promises; P0.6 removes the contradicting SemVer text        | A buyer asks for a 1.0                           |
| The complexity burn-down changes behaviour                                         | Low        | Medium | Structural commits only, characterisation tests first, coverage floor held                                  | Any test diff in a refactor commit               |

## 9. Not to Build

- **Cut** redistributing ISO 20022 schemas, MDRs or code sets (D10, D15): the RA
  publishes them; a mirror goes stale and changes the legal position.
- **Cut** accounts, email capture, analytics or telemetry (D12, D3):
  `web/content/legal.md` promises "No analytics, no cookies".
- **Cut** twenty-five vertical industry pages (D17, P2.9): pages only where
  something specific and true can be said.
- **Cut** a C shared library (D18): other languages call `askiso-server`.
- **Cut** a hosted answer engine (P2.8) unless D2 is B: it would need a spend
  cap, a per-visitor limit of about 20 questions a day, sub-processor disclosure
  and a no-retention statement first (The Build Plan sections 05 to 07).
- **Cut** becoming a payment service: askiso never initiates, holds or moves
  funds.
- **Cut** a patent landscape review: flagged on 2026-08-28 as outstanding; no
  item here needs it until a funding or licensing conversation does.
- **Cut** SOC 2 Type II and a penetration test: only if D1 or D2 adds a hosted
  service.
- **Cut** revenue targets: the Blueprint's 6- and 18-month ARR figures (GBP 60k,
  GBP 750k) were estimates to argue with and contradict D12; they are not goals.
- **Cut** more work on `llms.txt` (F34): one file is served; the evidence says
  requests are rare.

**Unchanged and still out of scope:** telemetry of any kind; required accounts;
hosted services in the open core; gating a check behind payment; regulatory
advice (askiso reports what it can verify; the RA and the scheme operator stay
authoritative).

## 10. Definition of Done

The plan is complete when:

- every Engineering Scorecard category and every Repository Standard category
  meets its 10/10 bar on the default branch;
- every bar's gate is a required status check;
- the last two releases kept every category (no waivers);
- every claim in the README and docs points to the test or benchmark that proves
  it;
- the ceilings in section 5 are lifted or still recorded with their reason.

## 11. Method and Evidence

- **Read:** plan 1 (artifact `c7910ffc`, version `1795955095-5548`) in full; at
  `a613ee6` on 2026-12-09: `README.md` (1,134 lines), `CHANGELOG.md`,
  `CONTRIBUTING.md`, `SECURITY.md`, `GEMINI.md`, `NOTICE`, `Makefile`,
  `.goreleaser.yaml`, `.markdownlint-cli2.jsonc`, `.github/workflows/ci.yml`,
  `docs-lint.yml`, `pages.yml`, `release.yml`, `docs/ARCHITECTURE.md`,
  `docs/BENCHMARKS.md`, `docs/COMPARISON.md`, `docs/COMPLIANCE.md`,
  `internal/ai/ai.go`, `internal/rules/profiles.go`,
  `scripts/complexity-baseline.txt`, `go.mod`; PRs #26 and #29; branch
  protection; the live askiso.io home and sitemap. The repository has no
  AGENTS.md, ROADMAP or `docs/IMPLEMENTATION-PLAN.md` before this change.
- **Not done:** `make ci` (needs golangci-lint, ssg, vhs and the web toolchain;
  CI's green run at `a613ee6` is cited instead), `make conformance` and `make
  differential` (no catalogue on this machine), `make fuzz`, Lighthouse and
  pa11y on the live site; Swift's SR2026 notice was not opened (the 12 June 2027
  date is from search results, Claimed); the four August source artifacts were
  not re-read (plan 1 read them on 2026-11-29); the satellite repositories were
  checked for names and archive state only; no trade mark or patent search; the
  market figures in section 4 marked Claimed were not checked.

| Command                                                                                                                       | Result                                                                                                               | Date       |
| ----------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ---------- |
| `git fetch && git pull --ff-only` on `main`                                                                                   | clean tree, fast-forward to `a613ee6`; branch `docs/plan-standard` created from it                                   | 2026-12-09 |
| `go vet ./... && go test -count=1 ./...`                                                                                      | exit 0 in 45 s; 37 packages ok, the rest without tests                                                               | 2026-12-09 |
| `make cover`                                                                                                                  | total 97.7% of statements; floor 97.5% passes                                                                        | 2026-12-09 |
| `go run golang.org/x/vuln/cmd/govulncheck@latest ./...`                                                                       | "No vulnerabilities found." (the mise-installed govulncheck fails to load packages under go1.27.4)                   | 2026-12-09 |
| `npm audit --omit=optional`                                                                                                   | found 0 vulnerabilities                                                                                              | 2026-12-09 |
| `gh release view -R sebastienrousseau/askiso --json tagName,publishedAt,name`                                                 | v0.0.8, 2026-11-23T11:25:49Z, `askiso 0.0.8`                                                                         | 2026-12-09 |
| `gh run list --branch main --limit 12`                                                                                        | CI, Docs Lint, Website, OpenSSF Scorecard success at `a613ee6` (2026-12-04); Scorecard scheduled success 2026-12-07  | 2026-12-09 |
| `gh run view 47317402604 --json jobs`                                                                                         | Lint, Security, Test (three OSes), Fuzz, model and sanitizer verification success; Dependency review skipped on push | 2026-12-09 |
| `gh api "repos/sebastienrousseau/askiso/<kind>/alerts?state=open" --jq length` for dependabot, code-scanning, secret-scanning | 0, 0, 0                                                                                                              | 2026-12-09 |
| `gh issue list`, `gh pr list` (open)                                                                                          | 0, 0                                                                                                                 | 2026-12-09 |
| `gh pr list --state merged --search "merged:>=2026-11-29"`                                                                    | 2: #26 (2026-12-04T08:32:42Z), #29 (2026-12-04T10:35:42Z)                                                            | 2026-12-09 |
| `git log --oneline v0.0.8..origin/main`                                                                                       | 6 commits                                                                                                            | 2026-12-09 |
| `gh api repos/sebastienrousseau/askiso/branches/main/protection`                                                              | 9 required contexts, signed commits required, 0 required approvals, admins enforced                                  | 2026-12-09 |
| `curl -s https://api.securityscorecards.dev/projects/github.com/sebastienrousseau/askiso`                                     | 8.6, run 2026-12-07T06:31:17Z at `a613ee6`                                                                           | 2026-12-09 |
| `gh api repos/sebastienrousseau/askiso`, `/releases`, `/traffic/views`                                                        | 1 star, 0 forks; 347 downloads; 8 views, 3 unique                                                                    | 2026-12-09 |
| `go list ./... \| wc -l`; `wc -l` over non-test and test `.go` files                                                          | 46 packages; 37,458 and 39,927 lines                                                                                 | 2026-12-09 |
| `grep -vc '^#' scripts/complexity-baseline.txt`; files over 500 lines                                                         | 432; 23                                                                                                              | 2026-12-09 |
| `grep -rn` for the Swift dates in `README.md`, `internal`, `web/content`                                                      | `README.md:502`, `:803`, `:928`; `internal/rules/profiles.go:22-23`; 7 `web/content` pages                           | 2026-12-09 |
| `curl https://askiso.io/`, `/sitemap.xml`                                                                                     | HTTP 200; `<title>` with U+2014; 2,865 `<loc>` entries                                                               | 2026-12-09 |
| `gh api repos/<owner>/<repo>` for prowide, moov-io; `gh search repos mx20022`                                                 | stars and last push as in section 4                                                                                  | 2026-12-09 |
| `gh repo list sebastienrousseau -L 600` filtered for ISO 20022 terms                                                          | 54 repositories, none archived                                                                                       | 2026-12-09 |
| Web search: Swift CBPR+ structured address new date                                                                           | 12 June 2027 for the deferred SR2026 payments release (swift.com and Forvis Mazars results; primary page not opened) | 2026-12-09 |

## 12. Family Members

| Repository                 | Role                                                                              | Latest Release                                                       | Plan Coverage |
| -------------------------- | --------------------------------------------------------------------------------- | -------------------------------------------------------------------- | ------------- |
| `sebastienrousseau/askiso` | Lead: CLI, TUI, MCP, LSP, HTTP server, Go SDK, and the askiso.io site from `web/` | v0.0.8 (2026-11-23); CI green at `a613ee6`; 0 alerts, issues and PRs | This plan     |

The other ISO 20022 repositories on the account (`pain001`,
`bankstatementparser`, `camt053`, `pacs008`, `acmt001` and their satellites,
`ap2-iso20022`, `camt-exceptions`, `reconcile-mcp`, `structured-address-fix`,
the four `iso20022-*-mcp` servers) are not members of this family today; D4 and
P2.2 decide which fold into askiso.

## 13. Sources

Repository facts read on 2026-12-09 at `a613ee6` with git, gh and the native
tools. Outside sources checked on the same day unless marked.

- Read plan 1, "AskISO Implementation Plan" (2026-11-29),
  <https://claude.ai/artifact/ReKCWBwGp281S16AbpHXfS> (this artifact before this
  rewrite)
- Read The AskISO Build Plan (2026-08-28), the earlier content of
  <https://claude.ai/artifact/ReKCWBwGp281S16AbpHXfS> (read by plan 1 on
  2026-11-29, not re-read)
- Read AskIso Platform Blueprint (revised 2026-08-26),
  <https://claude.ai/artifact/BxmZbiezaGAGxdiUxxwQTg> (read by plan 1, not
  re-read)
- Read Anchor Build Plan, rev 2 (2026-08-23),
  <https://claude.ai/artifact/MGuG13BvQbJxSmMAystLET> (read by plan 1, not
  re-read)
- Read Anchor Depth Sounding (2026-08-23),
  <https://claude.ai/artifact/Xa7xXRP5NyhX51AZDiTiT2> (read by plan 1, not
  re-read)
- Verified repository `sebastienrousseau/askiso` at `a613ee6` and
  <https://askiso.io> (2026-12-09)
- Verified OpenSSF Scorecard API,
  <https://api.securityscorecards.dev/projects/github.com/sebastienrousseau/askiso>
- Verified GitHub API star counts and last pushes for
  `prowide/prowide-iso20022`, `prowide/prowide-core`, `moov-io/iso20022`,
  `socrates8300/mx20022` (2026-12-09)
- Claimed Swift: deferred SR2026 payments release live on 12 June 2027, from web
  search results citing
  <https://www.swift.com/insights/news/swift-accepts-community-request-extend-structured-address-migration-iso-20022-payment-messages>
  and
  <https://www.forvismazars.com/lu/en/insights/our-publications2/articles/swift-standards-release-2026>;
  the pages were not opened
- Claimed CHAPS enhanced data in November 2027 and MT retirement in November
  2028 (plan 1 sources, not re-checked)
- Claimed 65% of messages with unstructured addresses and 44% of banks behind
  (Swift and RedCompass Labs, cited by the August sources)
- Claimed Ahrefs, 97% of llms.txt files received no requests (May 2026, cited by
  the August sources)
- Claimed market positions of Swift MyStandards, bank portals, Iliad t3,
  Validata, xmldation, Trace Financial and RedCompass Labs (plan 1, not checked)
- Unverified a trade mark filing for AskISO: none found by plan 1; not searched
  again

## 14. Plan History

| Plan Version | Date       | Change                                                                                                                                                                                                                                                                                                                                  |
| ------------ | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1            | 2026-11-29 | "AskISO Implementation Plan" at `9441aaa` (v0.0.8): first plan to the standard template, merging Anchor Depth Sounding and Anchor Build Plan rev 2 (2026-08-23), the AskIso Platform Blueprint (2026-08-26) and The AskISO Build Plan (2026-08-28); 13 categories averaging 6.2; WP-N1 to WP-BP3b, D1 to D7, D-M1 to D-M9, F-01 to F-34 |
| 2            | 2026-12-09 | Rewritten to the askiso - Plan standard; facts refreshed at a613ee6. Every WP, decision and finding ID kept in brackets; D-M1 to D-M9 became D10 to D18; F-01 to F-34 became F1 to F34; P0.1, P0.2, P0.6, P1.11 to P1.13, D8, D9 and F35 to F40 added; WP-BP2 and WP-BP3b Cut                                                           |
