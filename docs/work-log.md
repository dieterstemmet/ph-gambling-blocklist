# Work log

## 2026-11-17

- Checked the workspace and GitHub account; created the public `dieterstemmet/ph-gambling-blocklist` repository and an isolated implementation worktree.
- Confirmed the first target with Dieter: AdGuard Home or AdGuard DNS.
- Read AdGuard's DNS filtering documentation and PAGCOR's domain register to choose a compatible output format and an evidence source.
- Downloaded the current PAGCOR PDF. Its heading says October 29, 2026; search excerpts at the same URL still refer to January. The tracker will record the downloaded document's date.
- Scoped the release to a subscription, evidence records, reviewable discovery and contribution forms. Excluded a hosted app and external AI because neither is needed to maintain a public domain list.
- Wrote failing tests for subscription scope, malformed records, source comparisons and publication safety, then implemented the Python builder and discovery command.
- Imported 432 explicit hostnames from the 15-page register, retaining each hostname's source page. Generated 395 AdGuard rules after removing child rules covered by reviewed parents.
- Installed the hash-locked PDF reader in a task-specific scratch environment. A live refresh reproduced all 432 hostnames with no additions or missing records and left the published files unchanged.
- Added AdGuard Home / Private AdGuard DNS setup instructions, a maintenance guide, issue forms and local push checks. Refresh scheduling is documented, not installed.
- Ran the built-in code review. Its first run could not read the diff because the CLI blocked shell commands; supplied the code/config/docs diff through stdin, and the review found no actionable correctness defects. Execution verification remained local to this session.
- Calibrated mutation testing with a known surviving hostname-length boundary and three known killed mutations. The full run then exposed five test gaps. Added maximum-length, command-required and credential-only URL cases; removed an unnecessary recursive-directory option.
- The required cold dependency review by Claude found punctuation/wrapping extraction cases, raw PDF-library errors and a missing suffix-boundary regression. Reproduced each before fixing it. Refresh now reports ambiguous/invalid tokens with source pages, preserves end-of-sentence hosts and returns an actionable error for non-PDF responses. Exclusion tests cover suffix-sharing sibling names.
- Verified 22 offline tests and parsed the original PDF again: 432 hosts, zero additions, zero missing entries and zero extraction issues. An independent `pdftotext` extraction also matched all 432 hosts. The hash-locked dependency install passed a clean-install dry run.
- Loaded the subscription into AdGuard Home v0.107.80. All 432 reviewed hosts and 432 child hosts returned blocked answers for both A and AAAA (1,728 checks); three controls retained their synthetic upstream answers. No external DNS queries were sent, and the isolated test process was stopped.
- Review runs so far: two built-in Codex runs (including one blocked attempt), one Claude cold review. The shipped updater makes no model calls.
- Completed the final code gates on the committed branch: no duplicate candidates at 0.8, worst CRAP 9.0 and 61/61 selected mutations killed, with no uncovered sites or survivors. The worktree remained clean after mutation testing.
- Recorded reproducible checks, AdGuard behavior, review resolutions and coverage limits in `docs/verification.md`; prepared the GitHub pull request for publication.

## Promotion discovery and subscription hosting

- Investigated where Philippine gambling platforms reach people: social ads and creator posts, paid search/video ads, public Telegram channels, affiliate comparison pages and SMS. Checked primary platform access documentation and public promotion examples.
- Found explicit alternative-domain lists and a domain-migration announcement in two public Telegram previews. A separate CICC promotion report identifies 11 domains absent from the initial catalog; retained it as a review lead.
- Added failing public-preview extraction, provenance, label-boundary, privacy and partial-failure tests, then implemented `python -m phblock watch` and a curated public watchlist. The command fetches only the configured public previews and leaves publication separate.
- The raw subscription and the reference filter both returned `text/plain` and the same rule syntax. Enabled GitHub Pages on the isolated `gh-pages` artifact branch after the user could not add the raw URL. The source of the user's original rejection remains unconfirmed without the product/error.
- Verified the live Pages endpoint and imported it through AdGuard Home's real add-URL API with no local list loaded: HTTP 200, 395 rules, all 1,728 A/AAAA checks passed and three controls remained unblocked. No gambling destination was contacted. Updated publication instructions to require syncing Pages with reviewed main-branch releases.
- Reviewed ten explicit casino destinations from the public mirror lists, landing-page buttons and migration announcements, adding their source permalinks and snapshot hashes. The catalog now contains 442 hosts and 404 rules. Three unclassified chat/file/other links remain pending; the shared `t.me` host is an explicit exclusion.
- Added a regression proving visible URL paths, referral queries and fragments cannot become candidate hostnames. The live watch now reports 13 candidates, ten already covered, one shared-host exclusion and zero source errors. All 30 offline tests pass; generated output is reproducible.
- One built-in Codex diff review found the same privacy boundary needed to cover scheme-less URLs. Reproduced it and extended sanitization to bare-host URLs and case-insensitive schemes. Mutation testing identified additional entity, line-break, void-tag and credential-only cases; added those regressions and removed the unused initial depth assignment.
- Final verification: 31 tests passed; no duplicate candidates at 0.8; worst whole-project CRAP 9.0; all 50 selected changed-file mutations killed with no uncovered sites. The cached real-page extraction retained the same 14 hostnames. This follow-up used one model review invocation and no paid acquisition APIs.

## 2026-12-16

- Compared the deployed 404-rule file with main and reviewed both November 30 PAGCOR registers. Added 56 hostnames from those registers, 11 Midori aliases from November 12, five former GLife merchant domains and the JUAN365 developer domain from Apple.
- Matched Apple's public app association files with App Store bundle IDs for Casino Plus PH, BingoPlus and ArenaPlus. Verified seller domains for those apps plus GameZone, JUAN365, OKBet and OKGames. These checks establish domain coverage. Gameplay in a running app remains untested.
- Rebuilt 515 records into 469 rules. All 31 offline tests passed. An isolated AdGuard Home v0.107.80 blocked all 2,060 IPv4 and IPv6 queries for those hosts and test subdomains. Three controls resolved normally.

## 2026-12-28

- Checked origin/main at 7ede143 and found no open update PR. Pages returned HTTP 200 text/plain and matched main byte for byte. An isolated AdGuard Home URL import loaded 469 rules and passed 2,060 blocking checks plus three controls.
- Reviewed both December 15 PDFs linked by [PAGCOR](https://www.pagcor.ph/regulatory/cegs.php). Refresh found 444 administrator hosts and no extraction issues. Verified 18 additions against PDF pages 3, 5, 6 and 13. All 60 distinct licensed casino hosts were covered (two pages, SHA-256 bd3a9685dd07f2a05941345af28fd901fe791c32e3ff0358077a1c41632f55ed). Found no evidence of a change to unrelated use for the nine administrator omissions or the historical Midori aliases. Removed nothing.
- Both public previews loaded. Of 13 candidates, ten were covered. The July 24, 2025 [PHPLAY login promotion](https://t.me/PHPLAY_Offical/385) identified www.phplay.me. Kept the chat and file hosts pending. The [GCash merchant table](https://help.gcash.com/hc/en-us/articles/49798388383641-Suspension-of-Gaming-access-in-GLife) for the August 16, 2025 suspension was available through web search after a direct 403. All 15 named websites were covered.
- Checked PH Apple and Google Play listings on December 28 for Casino Plus, BingoPlus, ArenaPlus, GameZone, JUAN365 and OKGames, plus OKBet on iOS. Listing updates ranged from December 10 to 24. No clear BuenasPlay or Patokgame app match. The [BingoPlus developer link](https://play.google.com/store/apps/details?id=com.intech.c66app&gl=PH) did not establish dedicated gambling use for funning11.com.
- Checked public Apple and Android association files. ArenaPlus matched its iOS identifier. Its Android file listed a different package. Casino Plus returned Android associations on its www host. Several files were unavailable, including both on arenaplus.app (404). App traffic remains untested.
- Rebuilt 534 records into 488 rules. Generated output verified and 31 offline tests passed. Isolated AdGuard Home v0.107.80 blocked all 2,136 host and child A/AAAA queries and passed three controls. Local public DNS probes blocked four published examples including JUAN365 and a Midori alias. Two controls resolved. The new arenaplus.app A record still resolved before publication.

### Mobile app review, 2026-12-28

- Searched the PH Apple catalog and Google Play for gambling apps. Cross-checked public listing links against the reviewed rules. [NinoGaming on iOS](https://apps.apple.com/ph/app/id6755863165) links to ninogaming.com and www.ninogaming.com. The [operator's casino page](https://ninogaming.com/game) independently establishes gambling use at the bare domain. One rule now covers the four previously listed hosts and other children. All four records remain in the data.
- Checked 32 listing hosts through Apple's public app association service. Seven returned app links, all covered. These were arenaplus.ph, bingoplus.ph, bingoplus.com, www.casinoplus.com.ph, funalomax.com, www.sayaking.com and www.solaireonline.com. Missing associations do not rule out app use.
- [PT Gaming on Android](https://play.google.com/store/apps/details?id=com.ptgaming.casino.online&gl=PH) links to ptgaming.ph and share.ptgaming.ph, both covered. Left io.playzone.vip, privacy.dabet666.ph and funning11.com out because privacy or developer links alone do not identify gameplay services. No private logs or authenticated app sessions were used. Login and gameplay dependencies remain unverified.
- Live DNS returned blocked A and AAAA answers for those seven association hosts plus ninogaming.com, juan365.com, www.okbet.com, gzone.ph and ptgaming.ph before publication. This checks combined local filters. Verified 535 records and 485 rules with 31 offline tests and the build check. After an initial timeout, a paced isolated AdGuard Home run passed 2,140 host and child checks and three controls.
