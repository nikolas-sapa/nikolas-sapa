# Nikolas Sapalidis: full text and sources

Profile snapshot: November 3, 2026, updated November 22, 2026 and December 26, 2026. Counts are dated snapshots, not live counters.

## About

17. Greece. Self-taught since January 2026.

I build tools for AI agents and fix bugs in the tools I use.

Looking for an internship at a VC-backed startup, preferably YC- or Speedrun (a16z)-backed, until I find my next entrepreneurial venture. [Contact](https://nikolassapalidis.tech/contact).

## Selected builds

### ns-ui

542 React components. Install the source. Make it yours.

A shadcn-compatible registry with a CLI and MCP server. Components are installed as source you can edit.

- [Source and documentation](https://github.com/nikolas-sapa/ns-ui)
- [Live component registry](https://design.helpmarq.com)

The live registry contained 542 components when checked on November 3, 2026. Re-checked December 26, 2026: `registry.json` on `nikolas-sapa/ns-ui` main still has 542 items, 542 unique names, all `registry:ui`. This is a component count, not an install or user count.

### Grip

A CDP-native browser SDK for AI agents. Compact page snapshots. Typed error recovery.

Python SDK built directly on Chrome DevTools Protocol. Published on PyPI.

- [Source and documentation](https://github.com/nikolas-sapa/grip-browser)
- [PyPI package](https://pypi.org/project/grip-browser/)
- [Website](https://grip-browser.vercel.app)
- [Published competitor benchmark](https://github.com/nikolas-sapa/grip-browser/blob/main/benchmarks/RESULTS_COMPETITORS.md)
- [Comparison where browser-use produces smaller snapshots](https://github.com/nikolas-sapa/grip-browser/blob/main/benchmarks/RESULTS_BROWSERUSE.md)

The published eight-page benchmark, dated August 10, 2026, reports a median of 1,998 snapshot tokens. Median per-page reductions were 16× versus raw HTML and 5× versus Playwright MCP. These measure snapshot payload size. They do not measure actual cost, task success or end-to-end agent performance.

The browser-use comparison uses different page coverage, explained in that report. Its unfavorable result is retained alongside the larger benchmark.

### SAC Capital

Paper trades. Risk checks. Broker fills and ledger reconciliation.

An integrated paper-trading research system with risk checks, broker adapters and an inspectable ledger.

- [Source, evidence and limitations](https://github.com/nikolas-sapa/sac-capital)

This is paper execution, not demonstrated profitability or a proven investment edge. Some controls remain unwired, contracts are unaudited, and the project does not establish continuously reliable autonomous operation. Sapa Fund is part of the same project family, not another independent accomplishment.

### Agentic Pipeline

Durable jobs. Retries. Replay. Built the queue. Rejected the router.

A Postgres-backed LLM request pipeline with idempotent ingress, worker claims, retries, dead-letter handling and replay. A paired benchmark challenged its proposed cost-routing policy, so the router was not shipped.

- [Source, benchmark and scope](https://github.com/nikolas-sapa/agentic-pipeline)

The experiment used CLI-token accounting rather than metered API billing. Its results concern the tested tasks, models and setup; they do not establish general API-cost savings or equivalent model quality.

The four illustrated engineering projects are ns-ui, Grip, SAC Capital and Agentic Pipeline. Resumed-agent staleness has a separate research panel. This selection considers implemented behavior, technical depth and inspectable evidence, not package publication alone. It is documentation-based curation, not a full code audit.

## Project ranking

Priority for this profile, not a measured quality score or business valuation. The review covered 25 public project READMEs, with Sapa Fund grouped under SAC Capital. The index includes dependent extensions and small integration projects; it is not a count of independent products.

The profile groups supporting entries into developer tools, applications and smaller experiments. Their numbers preserve the overall ranking below.

★ [FIREYE](https://github.com/nikolas-sapa/FIREYE). Added after the hackathon; leads the profile ahead of the numbered ranking. Wildfire information for residents: fire map, simulated alerts and lower-risk route handoff, replaying the Mati, Greece fire of 23 July 2018. 4th of 47 teams at the [Gen AI Summit Hackathon](https://hackathon.polymath42.com/), Athens, November 14–16, 2026 (9 teams reached the semifinals, 4 pitched in the finals). Built with Marco Serat; finals pitch on the GenAI Summit stage at SNFCC to Google Maps co-creator Lars Rasmussen. No prize claimed: prizes covered 1st to 3rd. Simulation only: not an emergency service or official evacuation advice, and routes and projections are not validated operational guidance. Live demo: https://nikolas-sapa.github.io/FIREYE/console.html?view=civilian · [Demo video](https://youtu.be/F1bdtWd3L4o)

New, November 2026 (published after the ranking review, not yet ranked):

- [ossfit](https://github.com/nikolas-sapa/ossfit). GitHub repo discovery ranked by fit, health and underrated potential. CLI, self-hosted web UI and MCP server in one npm package, with a shared scoring engine. Created November 18, 2026; no adoption claim is made.
- [contribot](https://github.com/nikolas-sapa/contribot). Agent that onboards onto an open-source repo and prepares contributions under etiquette limits enforced in code. Draft PRs open on your own fork only, with AI disclosure, after the repo's own lint and tests. Created November 18, 2026; no adoption or merge claim is made.
- [cinder](https://github.com/nikolas-sapa/cinder). E2E-encrypted terminal chat your agents can drive. Rust, Noise XX handshake, blind relay that only sees ciphertext, no accounts. Created November 18, 2026. Pre-1.0 and not externally audited. [Website](https://cinder-pi.vercel.app)

1. [ns-ui](https://github.com/nikolas-sapa/ns-ui). 542 components, installed as editable source. Catalog size does not establish uniform component quality.

2. [Grip](https://github.com/nikolas-sapa/grip-browser). Direct-CDP browser SDK and semantic snapshots. Snapshot-size benchmarks do not establish task-success or cost superiority.

3. [Resumed-agent staleness](https://github.com/nikolas-sapa/resumed-agent-staleness). Experiments on stale agent summaries. Model-written compaction remained unresolved; no external replication.

4. [SAC Capital](https://github.com/nikolas-sapa/sac-capital). Paper execution, risk checks and reconciliation. No proven trading edge or continuously reliable autonomous operation; Sapa Fund belongs to this project family.

5. [Agentic Pipeline](https://github.com/nikolas-sapa/agentic-pipeline). Durable jobs and a rejected cost-router premise. The benchmark used CLI-token accounting, not metered API billing. No cost router is shipped.

6. [Toolfence](https://github.com/nikolas-sapa/toolfence). MCP metadata and tool-drift scanning. Metadata heuristics cannot establish runtime tool safety.

7. [Sigeval](https://github.com/nikolas-sapa/sigeval). Statistical eval gates, with uncertainty. Statistical assumptions and optional stopping limit confidence guarantees; pre-PyPI.

8. [Branch AI](https://github.com/nikolas-sapa/branch-ai). Surfaced reasoning, captured as trees. Captures surfaced reasoning, not hidden cognition or exact model-state rewind; hosted viewer is read-only.

9. [Commitment Desk](https://github.com/nikolas-sapa/commitment-desk). Source-linked commitments and approvals. Prototype with incomplete safety acceptance; replay alone does not demonstrate model reasoning.

10. [Basis Terminal](https://github.com/nikolas-sapa/basis-terminal). Tokenized-stock gaps, freshness and liquidity. Reference-price gaps do not establish executable arbitrage.

11. [Order Evidence](https://github.com/nikolas-sapa/open-agent-order-evidence-2026). Versioned evidence and invalidated approvals. The live campaign is incomplete; the executor is an attributed external reference implementation.

12. [Taste Concierge](https://github.com/nikolas-sapa/taste-concierge). Culture recommendations using Qloo. Recommendation improvement is unestablished; important guest constraints remain unsupported.

13. [Scope to Deposit](https://github.com/nikolas-sapa/scope-to-deposit-paypal-ai-2026). Quote approval and Sandbox payments. Local PayPal Sandbox prototype; AI-quality target failed and current model access is blocked.

14. [Helm](https://github.com/nikolas-sapa/helm). Agent control plane; isolation has gaps. Isolation backend is not bundled, budgets are not hard ceilings and some runtime writes remain unverified.

15. [NeuroLens](https://github.com/nikolas-sapa/neurolens). Multimodal ad-analysis heuristics. Scores are not validated neuroscience or advertising-performance predictions; NeuroPulse is the same project.

16. [Release Memory](https://github.com/nikolas-sapa/release-memory-graph-hacks-2026). Graph-backed release evidence and review. Synthetic fixtures and a deterministic local demo do not establish model reasoning.

17. [Clientcast](https://github.com/nikolas-sapa/clientcast). Git-based client updates and scope review. Public-by-link payloads have privacy implications; business outcomes are unproven.

18. [Skillswitch](https://github.com/nikolas-sapa/skillswitch). Reversible coding-agent skill management. Profiles, catalog and audit are Claude-only; profile switching is not transactional.

19. [NemoCascade](https://github.com/nikolas-sapa/nemocascade). Verification-based model escalation. Documented provider examples use mocks, not an exercised live Nebius endpoint.

20. [Curb](https://github.com/nikolas-sapa/curb). Experimental withdrawal-limit vault. Unaudited contract, acknowledged prior art; deployment pending in the reviewed snapshot.

21. [x402 Bounty Radar](https://github.com/nikolas-sapa/x402-bounty-radar). Bounty discovery with a paid API. Heuristics do not prove bounties are funded; documented paid-path evidence is limited.

22. [FieldQuest](https://github.com/nikolas-sapa/fieldquest). Browser-local AI for small outdoor quests. Narrow prototype with limited documented real-device and quality evidence.

23. [Branch Obsidian](https://github.com/nikolas-sapa/branch-obsidian). Branch trees embedded inside Obsidian. Dependent extension, not a separate flagship; no community-store release or real-host test evidence.

24. [pre-commit-deno](https://github.com/nikolas-sapa/pre-commit-deno). Focused Deno hook integration. Contribution-sized implementation; acceptance and end-to-end compatibility remain undocumented.

### Distribution notes

Branch AI's published npm version was 1.1.0 and Skillswitch's was 0.2.0 at this snapshot. Branch AI's hosted demo is read-only. It captures surfaced reasoning, not hidden cognition or an exact restoration of model state. Skillswitch supports basic management across six CLI targets; profiles, catalog and audit are Claude-only. Neither publication nor download counts establish active users.

- [Branch AI package](https://www.npmjs.com/package/branch-ai)
- [Skillswitch package](https://www.npmjs.com/package/skillswitch)

## dumb-memory

Sealed LongMemEval-S shootout of retrieval arms at a matched 4,000-token budget. Counted December 26, 2026 from the committed final JSONL on `nikolas-sapa/dumb-memory` main: a verdict of `C` is correct.

| arm | n | correct | accuracy |
|---|---|---|---|
| BM25 (`fts5`) | 200 | 105 | 52.5% |
| grep | 200 | 85 | 42.5% |
| full context | 50 | 16 | 32.0% |
| embeddings (`vec`) | 100 | 26 | 26.0% |

- [Paper](https://nikolas-sapa.github.io/dumb-memory/)
- [Repo](https://github.com/nikolas-sapa/dumb-memory)
- Result files: `results/final_fts5.jsonl`, `results/final_grep.jsonl`, `results/final_fullctx.jsonl`, `results/final_vec.jsonl`

The GitHub README and `results/SUMMARY.md` on that repo still show the retracted v1 table. The profile numbers follow the committed v2 verdicts and the paper, not that stale table.

## Endoxa and is-ethical

[Endoxa](https://github.com/nikolas-sapa/endoxa-bench) is a public research and roadmap repo for a live ethics benchmark scored against human votes on [is-ethical](https://github.com/ionpetro/is-ethical). The Endoxa README, checked December 26, 2026, says the harness code is not built yet.

Merged is-ethical PRs by this author, checked the same day: [#3](https://github.com/ionpetro/is-ethical/pull/3) and [#5](https://github.com/ionpetro/is-ethical/pull/5).

## Merged fixes upstream

68 merged pull requests across 30 external repositories, excluding two directory-listing PRs. Including those listings: 70 merged PRs across 32 external repositories. Snapshot: December 26, 2026. Own repositories are excluded. Query: GitHub search `is:pr author:nikolas-sapa is:merged -user:nikolas-sapa`, which returned 70. Excluded listings: `birobirobiro/awesome-shadcn-ui#599`, `Haustorium12/gold-402#362`.

Earlier snapshots: 35 across 14 on November 3; 44 across 19, or 46 across 21 including the two listings, on November 17 and November 22.

- [Full merged external PR history](https://github.com/search?q=is%3Apr+author%3Anikolas-sapa+is%3Amerged+-user%3Anikolas-sapa&type=pullrequests)

December 26 recount by repository: CapyMOA 12; lineup 8; skepsis 8; WebdriverIO 7; neatroots 3; is-ethical 2; Omi 2; Cap 2; Presidio 2; river 2; and 1 each in statsmodels, SciPy, fuc, allcity-clothing, svelte-eslint-parser, cert-manager, git-extras, ttt, kombu, zk, backport-action, pricetag, openclaw, Orca, sktime, Astro, ESLint Stylistic, UnoCSS, Traefik, Mastra.

The grouped lists below are the November 22 snapshot. Each repository strip opens its merged contributions by this author, rather than only one highlighted PR. Highlight links here open individual pull requests.

### Testing and machine learning

22 merged PRs across 4 repositories.

- [CapyMOA: 12 merged PRs](https://github.com/adaptive-machine-learning/CapyMOA/pulls?q=is%3Apr+is%3Amerged+author%3Anikolas-sapa). Highlight [#466](https://github.com/adaptive-machine-learning/CapyMOA/pull/466): fix(anomaly): build detector generators from the seed attribute.
- [WebdriverIO: 7 merged PRs](https://github.com/webdriverio/webdriverio/pulls?q=is%3Apr+is%3Amerged+author%3Anikolas-sapa). Highlight [#15595](https://github.com/webdriverio/webdriverio/pull/15595): fix(@wdio/local-runner): report a non-zero exit code for signal terminated workers.
- [sktime: 1 merged PR](https://github.com/sktime/sktime/pulls?q=is%3Apr+is%3Amerged+author%3Anikolas-sapa). Highlight [#11307](https://github.com/sktime/sktime/pull/11307): [BUG] `BaggingClassifier`: stop reseeding the process-global numpy RNG.
- [river: 2 merged PRs](https://github.com/online-ml/river/pulls?q=is%3Apr+is%3Amerged+author%3Anikolas-sapa). Highlight [#2025](https://github.com/online-ml/river/pull/2025): Remove stale __all__ entries and add a resolution guard test.

### Web and tooling

6 merged PRs across 6 repositories.

- [Astro: 1 merged PR](https://github.com/withastro/astro/pulls?q=is%3Apr+is%3Amerged+author%3Anikolas-sapa). Highlight [#18085](https://github.com/withastro/astro/pull/18085): fix(@astrojs/vercel): make redirects match when trailingSlash is always/never.
- [Traefik: 1 merged PR](https://github.com/traefik/traefik/pulls?q=is%3Apr+is%3Amerged+author%3Anikolas-sapa). Highlight [#13919](https://github.com/traefik/traefik/pull/13919): Add global default for aliasHeadersStrategy.
- [ESLint Stylistic: 1 merged PR](https://github.com/eslint-stylistic/eslint-stylistic/pulls?q=is%3Apr+is%3Amerged+author%3Anikolas-sapa). Highlight [#1283](https://github.com/eslint-stylistic/eslint-stylistic/pull/1283): fix(key-spacing): align parenthesized type values from the opening paren.
- [UnoCSS: 1 merged PR](https://github.com/unocss/unocss/pulls?q=is%3Apr+is%3Amerged+author%3Anikolas-sapa). Highlight [#5352](https://github.com/unocss/unocss/pull/5352): fix(core): expand scope placeholders in constructCSS output.
- [git-extras: 1 merged PR](https://github.com/tj/git-extras/pulls?q=is%3Apr+is%3Amerged+author%3Anikolas-sapa). Highlight [#1283](https://github.com/tj/git-extras/pull/1283): fix: report usage as "git foo" for cp, psykorebase, get.
- [kombu: 1 merged PR](https://github.com/celery/kombu/pulls?q=is%3Apr+is%3Amerged+author%3Anikolas-sapa). Highlight [#2850](https://github.com/celery/kombu/pull/2850): Add unit tests for AsyncAWSQueryConnection.get_list.

### Applications and agents

16 merged PRs across 9 repositories.

- [neatroots: 3 merged PRs](https://github.com/neatlogs/neatroots/pulls?q=is%3Apr+is%3Amerged+author%3Anikolas-sapa). Highlight [#404](https://github.com/neatlogs/neatroots/pull/404): feat(checks): flag truncated model replies with finish_reason match rule (#386).
- [Cap: 2 merged PRs](https://github.com/CapSoftware/Cap/pulls?q=is%3Apr+is%3Amerged+author%3Anikolas-sapa). Highlight [#2673](https://github.com/CapSoftware/Cap/pull/2673): perf(gpui): optimize screenshot alpha checks, flattening, and premultiplication.
- [Omi: 2 merged PRs](https://github.com/BasedHardware/omi/pulls?q=is%3Apr+is%3Amerged+author%3Anikolas-sapa). Highlight [#22093](https://github.com/BasedHardware/omi/pull/22093): fix(test): use module fixture for prod cloud run jobs manifest to avoid timing guard timeout.
- [Presidio: 2 merged PRs](https://github.com/data-privacy-stack/presidio/pulls?q=is%3Apr+is%3Amerged+author%3Anikolas-sapa). Highlight [#2311](https://github.com/data-privacy-stack/presidio/pull/2311): Document RECOGNIZER_REGISTRY_CONF_FILE override for the analyzer server.
- [Mastra: 1 merged PR](https://github.com/mastra-ai/mastra/pulls?q=is%3Apr+is%3Amerged+author%3Anikolas-sapa). Highlight [#23791](https://github.com/mastra-ai/mastra/pull/23791): fix(memory): respect user-pinned thread titles in Observational Memory.
- [Orca: 1 merged PR](https://github.com/stablyai/orca/pulls?q=is%3Apr+is%3Amerged+author%3Anikolas-sapa). Highlight [#33223](https://github.com/stablyai/orca/pull/33223): fix(shortcuts): cycle floating workspace tabs on Ctrl+Tab when the floating panel is focused.
- [skepsis: 3 merged PRs](https://github.com/ionpetro/skepsis/pulls?q=is%3Apr+is%3Amerged+author%3Anikolas-sapa). Highlight [#3](https://github.com/ionpetro/skepsis/pull/3): feat(geo): add llms.txt, llms-full.txt, speakable schema, and AI crawler directives.
- [openclaw: 1 merged PR](https://github.com/openclaw/openclaw/pulls?q=is%3Apr+is%3Amerged+author%3Anikolas-sapa). Highlight [#189343](https://github.com/openclaw/openclaw/pull/189343): fix: sandbox explain reports channel=(unknown) and allowedByConfig=false for telegram slash sessions.
- [ttt: 1 merged PR](https://github.com/eugenioenko/ttt/pulls?q=is%3Apr+is%3Amerged+author%3Anikolas-sapa). Highlight [#1600](https://github.com/eugenioenko/ttt/pull/1600): fix(changes): report binary files instead of rendering raw bytes.

The aggregate includes fixes, features, tests and documentation. It is separate from the GitHub contribution totals below. The two excluded directory listings were in `Haustorium12/gold-402` and `birobirobiro/awesome-shadcn-ui`.

## Security advisory

Credited reporter. Convex Auth. High severity. Patched in 0.0.95.

- [GHSA-c3rg-jwq9-3233](https://github.com/get-convex/convex-auth/security/advisories/GHSA-c3rg-jwq9-3233)

The advisory is the source for the credit, severity and patched version. No broader impact claim is made here.

## Research

### When summaries go stale

2,631 runs studying when stale summaries overrule fresh evidence.

Templated provenance helped. Model-written compaction remained unresolved.

- [Resumed-agent staleness: report, public transcripts and reproduction material](https://github.com/nikolas-sapa/resumed-agent-staleness)

The study examines resumed agents acting on stale checkpoint summaries after checking live data. The repository includes preregistrations, transcripts, analysis, corrections and limits.

In the tested setup, templated provenance summaries reduced stale writes. Provenance instructions for model-written compaction did not resolve the problem. The report retains failed approaches and scorer corrections. This is not an externally replicated result or a demonstrated production fix.

### co-train (ended November 18, 2026)

Agent-cost research on agents that write code to call tools. Started September 20, 2026; about 200 commits.

- [Source and eval infrastructure](https://github.com/nikolas-sapa/co-train)
- [Pre-registration](https://osf.io/2hfzt)

In small pre-registered runs, cost per solved task was 6–8× lower. The work found 13 instrument defects, including a +64-point instrument error, and published a negative result. A final premise check scored code-calling 14/14 against bash 12/14 at n=14, statistically inseparable.

I stopped on November 18, 2026, when Anthropic shipped [Code Mode](https://code.claude.com/docs/en/code-mode) in Claude Code (experimental), which does the core of what co-train measured and built on. The results are past work; the repository stays public as eval infrastructure.

## A short history

- April 2025: Foodsave, a near-expiry food marketplace concept. Solo entry, top 5 of 100+ teams in the Crazy Business Ideas entrepreneurship contest.
- January 2026: Started teaching myself to code.
- February 2026: First paying website client.
- September 2026: Four paying clients and about €2,000 earned.
- September to November 2026: co-train, ended November 18, 2026.
- November 2026: 4th of 47 teams at the Gen AI Summit Hackathon, Athens, with FIREYE (team of two, with Marco Serat).

Earlier study: SCAT Advanced Quantitative in 2024; CTY Greece Probability & Game Theory in June 2024; Economics & Entrepreneurship in January 2025.

Personal chronology and client totals are self-reported. No client identities or private supporting material are published here.

## Counting notes

### GitHub: January 1 through November 3, 2026

- 3,926 contributions.
- 433 pull-request contributions.
- 85 repositories with pull-request contributions.
- Includes own repositories.

[Contribution history](https://github.com/nikolas-sapa?tab=overview&from=2026-01-01&to=2026-11-03)

Source: GitHub GraphQL `user(login: "nikolas-sapa")`, queried November 3, 2026, using `contributionsCollection(from: "2026-01-01T00:00:00Z")`.

Fields: `contributionCalendar.totalContributions`, `totalPullRequestContributions`, `totalRepositoriesWithContributedPullRequests`.

[GitHub contributions collection documentation](https://docs.github.com/en/graphql/reference/objects#contributionscollection)

433 PR contributions is not an upstream merge count. The separate external merged-PR total is 35/14, or 37/16 including the two directory listings (November 3; 44/19 and 46/21 as of November 22; 68/30 and 70/32 as of December 26).

### npm: November 3, 2025 through November 3, 2026

- [branch-ai: 1,090 downloads](https://api.npmjs.org/downloads/point/2025-11-03:2026-11-03/branch-ai)
- [skillswitch: 1,160 downloads](https://api.npmjs.org/downloads/point/2025-11-03:2026-11-03/skillswitch)
- [clientcast: 553 downloads](https://api.npmjs.org/downloads/point/2025-11-03:2026-11-03/clientcast)
- Total: 2,803 downloads across those three packages.

Registry downloads include CI and automated installs. They are not unique users. These links query the stated date range; the profile records the counts checked on November 3, 2026.

## Contact

- [Website](https://nikolassapalidis.tech)
- [X: @NikolasSapa](https://x.com/NikolasSapa)

## Reading and motion

This page provides the profile's extended text as selectable, searchable Markdown. Each project, upstream repository, advisory, research panel and contact entry has its own link in the profile.

The README is now a single ASCII-block banner plus text tables; the earlier animated card profile used per-card static SVGs selected by an outer `picture` source for `prefers-reduced-motion: reduce`, and those assets remain in `assets/`. Name geometry comes from the original banner, retained unchanged as `banner.svg`. All artwork is self-contained vector SVG, without scripts or external font requests.
