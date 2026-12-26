# STATUS

Read this first. Update it before ending every session.

<!-- Verified against the pulled master branch, current manifest, audit commands, pilot
     files, GitHub issue state, and Pages status on 2026-09-25 (Windows). Detailed handoff:
     docs/handoffs/2026-09-25-evidence-library-batch18-ask-library.md (closeout addendum
     updated 2026-09-26, including the completed SecondBrain vault push). -->

## Where everything lives

| What | Where |
|---|---|
| Drive outputs | `~/Library/CloudStorage/GoogleDrive-eric.rash11@gmail.com/My Drive/00_Primary_Storage_Drive/01_PROJECTS/_STALLED/2023-09-12_SportScienceResearchRepo` (Windows: `G:\My Drive\00_Primary_Storage_Drive\01_PROJECTS\_STALLED\2023-09-12_SportScienceResearchRepo`) |

## Current state
- 2026-12-26 (Mac): **DONE: batch 8 is published as IDs 2191-2209 (19 of 25 papers; 2,177 on the site)** under Eric's pre-approval; Claude read all the write-ups. `audit:manifest` and `audit` passed. Not published: H5QTLN8W (PDF missing in Zotero), JUFF5RVW, 8D2C6BDU, YX6UQ294, 6KXX4XMV, PQMWUZ8C (reasons in `docs/zotero-queue.md`). Review page: https://claude.ai/artifact/R3xfrPErASEvuiqkBqieza (private). NEXT: batch 9, the next 25 Tier 1 keys in the queue. Next unused ID: **2210**.
- 2026-12-26 (Mac): **DONE: batch 7 is published as IDs 2173-2190 (18 of 25 papers; 2,158 on the site)** under Eric's pre-approval; Claude read all the write-ups. `audit:manifest` and `audit` passed. Not published: E44MJCJF (wrong PDF in Zotero), VAN6E6LF, YLEDJJ9P, FZJCU9XJ, BDDIFBA2, 7TXYMXFB, T9B3R8MI (reasons in `docs/zotero-queue.md`). 4 papers moved from the tiers to "Left out". Review page: https://claude.ai/artifact/2JGbZJy2u61yci7cN3Ai8f (private).
- 2026-12-26 (Mac): **DONE: batch 6 is published as IDs 2151-2172 (22 of 25 papers; 2,140 on the site)** under Eric's pre-approval; Claude read all the write-ups. `audit:manifest` and `audit` passed. Not published: RZ3QK4W3, 9P9AJFVW, JDWQS45G (reasons in `docs/zotero-queue.md`). Review page: https://claude.ai/artifact/NkpMn3hJXK5qg3QK5qWEgz (private).
- 2026-12-26 (Mac): **Queue of all 699 Zotero papers left: `docs/zotero-queue.md`** (batch 5: 25; tiers 1 to 3: 170, 338, 116; Eric decides: 6; left out: 44). Not in it: 244 papers with missing Zotero details and 155 with no local PDF or text. **DONE: batch 5 is published as IDs 2126-2150 (2,118 papers), approved by Eric in chat.** 25 of 25 passed the final check; `audit:manifest` and `audit` passed. Review page: https://claude.ai/artifact/1zbxpKwKWfexpKzfmpWQWG (private). Eric pre-approved later batches (chat, 2026-12-26; limits in `ZoteroInjestion/docs/ADD-PAPERS.md`).
- DONE 2026-12-26: batch 4 (25 papers, `docs/zotero-next-25-2026-12-26-batch-4.md`) published as IDs 2101-2125 (2,093 papers), approved by Eric in chat ("approve all 25, add them to the site"). AXV9CFSD (1-page PDF) was swapped for TNJC4B9R. Next unused ID: **2126**. A bench of 7 is in the same file.
- DONE 2026-12-26: batch 3 (25 papers, `docs/zotero-next-25-2026-12-26.md`) published as IDs 2076-2100 (2,068 papers), approved by Eric in chat ("approve all 25, add them to the site"). A bench of 8 is in the same file.
- 2026-12-26: the GitHub repo is named `SportScienceResearchRepo` again (Eric). The 11-03 rename had broken the public site (the page could not load its app file). Do not rename it: the site address uses the name. **Not live to staff yet (Eric, 2026-12-26): send or announce nothing to staff.**
- DECIDED 2026-12-26 (Eric, chat): **keep uploading papers, with or without the staff pilot** ("we may never get the staff pilot done"). This replaces the 2026-12-22 "no more large uploads" rule in the entries below. DONE 2026-12-26: batch 2 (6 papers, bench list) published as IDs 2070-2075 (2,043 papers), approved by Eric in chat and on the Desk. Keys: MXWYHZRF, SGWNT5PL, V3A3H3AI, I3JU94YN, N87BNIIU, 8H4TW9TB. Left out: IJEPSWZP (a protocol, no results) and 42GEM8U8 (Zotero has no PDF file). The bench list is now used up; the next batch needs a new shortlist from the Zotero papers not on the site.
- 2026-12-22 (Mac, latest): **the 3 injury-round answers are drafted, graded and corrected.** First drafts had 4 critical failures in total, and grading found more in the corrected text; all are fixed. Final text: 3 of 3 passed `pilot:brief`, 3 of 3 passed `pilot:audit-source` (254 excerpts). Codex APPROVED 80 of 80 claims and 3 of 3 summaries at round 10 (its cap); after that, 2 claims and 2 statements in one answer changed, and 1 fresh grader found 0 critical failures in them. Lesson: a raw draft is not safe to show; correction took up to 10 review rounds. Files and records are in git-ignored `pilot-data/ask-library/private/` (`briefs/injury-round/final/`, `audits/injury-round/`). Library defect: the PDF filed under id 166 is a different paper (a Nordic hamstring review). NEXT (Eric): read the 3 answers and do the claim check (LAUNCH-CHECKLIST step 9). The staff pilot stays ON HOLD, and MUST-PASS row 8 (staff value) stays FAIL.
- 2026-12-22 (Mac, earlier): **staff pilot ON HOLD (Eric): staff are hard to recruit.** This replaces the January dates in the entry below. Instead: 3 group-level injury-prevention questions, written and format-checked, in git-ignored `pilot-data/ask-library/private/INJURY-ROUND.md`. No drafts yet. NEXT (Eric): approve the 3 questions; then Claude drafts, grades and corrects each one (LAUNCH-CHECKLIST steps 6 to 8). MUST-PASS row 8 (staff value) stays FAIL: this round tests answer quality and usefulness to Eric only. Retrieval note: words such as "collegiate" and "NCAA Division I" in a question pull the search toward papers that only share those words; the drafter reads the top 16.
- 2026-12-22 (Mac, earlier): **drafter 1.7.0 adds the statement check; the SP03 and PT03 retest still fails** with 1 critical error each (`docs/ask-library-eval/iteration-8/README.md`). The check worked; the errors left are in the claims. **DECIDED (Eric, 2026-12-22): the pilot starts in January, and every brief is graded, corrected and at 0 critical failures before staff see it** (LAUNCH-CHECKLIST steps 6 to 8). Hold lifted. Dates (Monday, January 11 to Sunday, January 24, 2027) and staff IDs (P01 to P03) confirmed by Eric 2026-12-22. NEXT (Eric): send the message in `pilot-data/ask-library/private/LAUNCH-JANUARY.md` with the quick start attached; first questions are due Wednesday, January 13. The OPEN item in the entry below is done.
- 2026-12-22 (Mac, earlier): **drafter 1.6.0 fixed both SP03 errors, but the SP03 retest still fails** with 3 new critical errors (`docs/ask-library-eval/iteration-7/README.md`). Pilot stays on hold. OPEN (Eric, asked in chat): add a separate check of each summary sentence against its own claims, or keep the tool and audit and correct every brief before delivery. The "NEXT" in the entry below is done.
- 2026-12-22 (Mac, later): **Staff pilot: Eric chose a January start. Quality test before launch NOT MET** (`docs/ask-library-eval/iteration-6/README.md`). Fresh 1.5.0 drafts: PT03 0 critical, useful 3/5; SP03 2 critical. Gates passed 2 of 2; `pilot:check` passed; app starts on the Mac. Private launch file with proposed dates (January 11 to 24, 2027) and the staff message: `pilot-data/ask-library/private/LAUNCH-JANUARY.md` (git-ignored). Nothing sent to staff. NEXT: fix the drafter for the 2 SP03 error types (credit cited literature separately from a study's own results; never join separate dose strategies, keep every dose condition), then redraft and re-audit SP03. Start the pilot only after that passes.
- 2026-12-22 (Mac): pilot gates. MUST-PASS rows 4, 6, 9 PASS; 5 PARTIAL (532-584 words in the first view). Drafter 1.5.0: `claude -p` runs with no MCP, settings or project folder (a "reply ok" call: 276,000 input tokens before, 661 after, coordinator's "before"). Critic-pass quality under the new call is not re-evaluated (row 3 evidence is from 1.4.0). Launch steps: `docs/ask-library-pilot/LAUNCH-CHECKLIST.md`. Open: fix the file names of records 111 and 164 in `papers.json`.
- DECIDED 2026-12-22 (Eric, chat): finish line = add the 25 papers in `docs/zotero-next-25-2026-12-22.md`, then NO more large uploads until the 9-question staff pilot is done.
- DONE 2026-12-22: the 25 papers are published as IDs 2045-2069 (2,037 papers), approved by Eric in chat ("approve all"). No more large uploads until the staff pilot is done. NEXT: the 9-question staff pilot (`docs/ask-library-pilot/LAUNCH-CHECKLIST.md`). To add papers later, start a new chat and follow `ZoteroInjestion/docs/ADD-PAPERS.md`.
- 2026-12-22 (Mac): **Next 25 Zotero papers + token rules**: `docs/zotero-next-25-2026-12-22.md`. 920 complete Zotero papers are not on the site; 8 of the 25 already have a full Paper Brief. Lean test on 2 papers worked on the subscription (Haiku draft, Opus check, no agents). Nothing drafted for publication. Eric: subscription only, no API credit for this project. Zotero MCP and the bridge now work (older notes below that say "tenant gate" or "no credentials" are out of date).
- 2026-12-14 (Mac): Ask the Library drafter 1.4.0 (`6cfee80`): verifier now reads true `pdftotext -raw` text, fail-closed gaps closed (agy + Codex). Iteration-5 PT03/SP03: 0 critical, 58/58 claims verified. Pilot starts on the Mac (`a93c4e6`, double-click `START-ASK-THE-LIBRARY.command`). MUST-PASS: rows 1, 2, 7 PASS; 3 PARTIAL; 5, 8 FAIL. Handoff: `docs/handoffs/2026-12-14-ask-library-raw-text-and-mac-launcher.md`.
- 2026-12-11 (Mac): 2 more wrong PDFs replaced from open-access copies (HAL hal-03881332, PMC8167351), downloaded in Eric's Chrome; 16 of 24 done. The other 8 are paywalled: Eric saves them with Zotero through the Baylor proxy into collection `SSR paywalled 2026-12`; they enter by the Zotero candidate workflow, never into the public `SourcePapers/`. Details: `docs/pilot-screening/wrong-pdf-fetch-2026-11-02.md` (Update 2026-12-11). Re-queue the 2 new files with `prepare.py --files`.
  Later 12-11: Eric saved 7 of 8 in Zotero collection `SSR paywalled 2026-12` (key 8ZZ93V8W). PDFs checked (DOI on page 1-3): IA2XZBDI cartilage, DS79YGCH doping, LDH4M497 ACWR, 8X4L42YD integrated support, ITKJCWJK single-leg power, YW9PFDL3 PINES. Missing: MSSE 10.1249/mss.0000000000003427 (QZZ33PF6 has only an HTML snapshot) and 10.1123/ijspp.2023-0066 (not saved). Each paper also has an empty duplicate record. Next: Eric adds the 6 to `SecondBrain Queue`, then bridge `prepare` + Paper Brief + `publication-candidate` + `candidate:check`; Eric reviews before `candidate:stage`. Move the 8 wrong `SourcePapers/` files only after that (grep papers.json/manifest/screening first).
  Later still 12-11: Eric re-saved MSSE (QZZ33PF6, now has a PDF, but its Zotero title is truncated and has no date or authors, so `publication-candidate` will fail until he fixes the record) and saved ijspp.2023-0066 as KI36FP88; only those 2 are in `SecondBrain Queue`, the other 6 are not yet. KI36FP88 proved end to end: Paper Brief saved (SecondBrain `james-2024-the-relationship-between-isometric-...md`), candidate `~/Library/Application Support/zotero-research-bridge/publication-candidates/zotero-KI36FP88-v9868.json`, `candidate:check` valid. Review card on the Decision Desk: `2026-12-11-ssr-james2024-review` (stage as ID 2025 on approval).
  DONE 12-11: Eric approved on the Desk; KI36FP88 staged and applied as **ID 2025** (published 2026-12-11), all audits pass. Next unused ID: **2026**. The wrong PDF under its filename stays in `SourcePapers/`: screening batch 108 names it, and the screening audit fails if it is moved. Leave the 8 wrong files in place unless that screening record is changed.
  Then 12-11: 6 more candidates pass `candidate:check` (XPA5GCX3 Coyne 2019, DS79YGCH Nunes 2020, IA2XZBDI Kunze 2025, 8X4L42YD Sporer 2018, ITKJCWJK Gonzalo-Skok 2017, DPBUATQE Sanchez 2024 = the fixed MSSE record); briefs in SecondBrain, candidates in `~/Library/Application Support/zotero-research-bridge/publication-candidates/`. Desk cards `2026-12-11-ssr-*-review` (orders 2-7) wait for Eric; stage approved ones in order from ID 2026. PINES (YW9PFDL3) brief saved but export blocked: the Zotero record has no date or authors (real: 2025, IJSNEM 35(1):76-83); synthesis draft at /private/tmp/claude-501/briefs/YW9PFDL3-synthesis.json (temp; redo if lost).
  DONE 12-11 (Eric approved all 6 on the Desk): published IDs 2026 Coyne, 2027 Nunes, 2028 Kunze, 2029 Sporer, 2030 Gonzalo-Skok, 2031 Sanchez. 114 Zotero publications; audits pass. Next unused ID: **2032**. PINES: Eric fixed the record (new key G9UU8CRJ); approved on the Desk and published as **ID 2032**. All 24 wrong PDFs are resolved (16 OA replacements, 8 via Zotero; the 8 wrong files stay in `SourcePapers/` because screening records name them). Next unused ID: **2033**.
  - 2026-12-11: batch 140-145 MERGED 2026-12-12 (PR #32, Eric approved in chat; IDs 2033-2044 live): re-screen of the 14 replaced wrong PDFs. Haiku 5.5 draft + Opus 5.5 audit: 12 INCLUDE (IDs 2033-2044), 1 EXCLUDE (opinion piece), 1 DEGRADED (no DOI printed). Old mismatch records removed from batches 03-99. `needs_eric.py` now skips files in `docs/wrong-pdf-resolved.json`; wrong-PDF list is 0. Eric's calls: `docs/pilot-screening/batches-140-145-review.md`. Next unused ID: **2045**.
- Backlog: **0 unscreened unique PDFs** remain (`python3 scripts/haiku-batch/backlog.py`, checked 2026-12-21).
  Pipeline: `scripts/haiku-batch/` (Haiku 5.5 drafts, Opus 5.5 claim audit).
- Ask the Library drafter merged (PR #12): `npm run pilot:draft -- <request.json>`. Stress-test eval in
  `docs/ask-library-eval/`: 0 critical integrity failures, 12/12 useful. Known limitation: briefs are long.
- Operator actions for Eric: `docs/needs-eric.md` (18 wrong PDFs, 52 DEGRADED mostly missing DOIs, scope calls,
  9 legacy DOI collisions). Latest handoff: `docs/handoffs/2026-10-10-cloud-batches-88-95.md`.

## Next
- **Order (Eric, 2026-12-22):** (1) lean page-cited step proven on 3 papers (in ZoteroInjestion), (2) the other 22, Eric reviews before `candidate:stage`, (3) shorter Operational View (MUST-PASS row 5), (4) run the staff pilot (row 8).
- Shorter Operational View: built 2026-12-22. To reach 2 minutes, future drafts need shorter guardrail, disagreement and gap text (a drafter length limit).
- 2026-12-14: Ask the Library prep. Drafter 1.4.0 (`6cfee80`, Codex 5 rounds, round 5 APPROVED; agy review of `2fb3ceb` done and its 2 findings fixed). It reads true `pdftotext -raw` text, so two-column quotes verify; PT03/SP03 (`docs/ask-library-eval/iteration-5/`) keep 58/58 claims and pass the Opus audit with 0 critical (MUST-PASS row 3 PARTIAL: 2 of 12 rerun). Participants (3 disciplines) in git-ignored `pilot-data/ask-library/private/participants.md`. Mac pilot path DONE (MUST-PASS row 7 PASS): `pilot:start` is Node; double-click `START-ASK-THE-LIBRARY.command`; node_modules was a Windows copy and was reinstalled with `npm ci`. NEXT, in order: (1) shorter Operational View (MUST-PASS row 5); (2) run the 2-week staff pilot; (3) optional: rerun all 12 under 1.4.0 (cost: ~24 big Opus calls + ~760k audit tokens; ask Eric first). Known limit: verifier matches text order, not word positions (shortcut comment in `scripts/ask-library-draft.mjs`).
- 2026-12-12 (updated 12-14): look-back pass (BUILD-PROCESS.md). Memo `docs/MEMO.md`, must-pass `docs/MUST-PASS.md`: rows 1, 2, 7 PASS; row 3 PARTIAL; rows 5, 8 FAIL; rows 4, 6, 9 not checked. Staff named (3 disciplines, private list).
- Eric: open `docs/pilot-screening/batches-123-130-review.md` and check the seven DOIs that lack an identity record (Q05 1939, Q09 1974, Q41 1934, Q42 1946, Q44 1947, Q47 1968, Q48 1948). Also check 1981's arXiv DOI (not printed in its PDF) and 1998's Kruskal-Wallis vs F mismatch.
- More papers (batch 140, first ID **2025**): Europe PMC search, download from the PMC open-data bucket
  (Current state, 2026-10-29), then `python3 scripts/haiku-batch/prepare.py <workdir> --files <list.txt>`.
- ~~Batch 133~~ DONE 2026-10-29: batches 133-139 merged in PR #31 (IDs 2001-2024). Its 5 "scope calls" are borderline
  INCLUDE notes in `docs/pilot-screening/batches-133-139-review.md`; `needs_eric.py` lists only EXCLUDE scope calls,
  so `docs/needs-eric.md` correctly did not change.
- ~~Apply staged candidates 1995-1998~~ DONE 2026-10-25 in PR #30.
- New sources (Zotero), not started. `zotero-research-library-pp-cli sync` ran 2026-10-13. 880 Zotero journal
  articles have a PDF attached and a DOI, and are not in `papers.json` or any screening file. Admission needs the
  candidate workflow (`docs/contracts/zotero-publication-candidate-v1.md`), which needs `zotero-bridge`. That
  bridge is a Python project at `~/DEV/ZoteroInjestion` (`.venv` already present; it runs on this Mac). It has no
  Zotero credentials yet, so `doctor` fails with ConfigurationError. Setting them is Eric's step (do not paste the key
  into chat). Zotero MCP tools return "tenant gate is not configured". Windows laptop stays hands-off, so the bridge
  does not run there.
- Clear `docs/needs-eric.md` section 1 (24 wrong PDFs) and section 2 (21 DEGRADED) when Eric has time.
  Before any new batch, check for open `batch-*-staged` branches (see Gotchas).
- After the backlog: update the roadmap, then hand Eric the pilot launch checklist (goal E).
- Still Eric's: name a pilot lead, pick 3 staff across 2+ disciplines, record human claim audits.
- Unpublish Batch 80 Q37 (decision audit 2026-10-31; not done yet).
- Pilot the Mac bridge on 10 papers (decision audit 2026-10-31); Eric sets the bridge's Zotero key once, then the batch and Paper Brief steps run on the 10.

## Open questions
- ANSWERED 2026-12-14 (Eric, Decision Desk): not yet. Rerun all 12 once, after the shorter Operational View, right before the staff pilot. Was: Rerun all 12 Ask the Library stress questions under drafter 1.4.0? It costs ~20 big Opus calls plus ~700k audit tokens, and would turn MUST-PASS row 3 from PARTIAL to a full result. Claude's pick: not yet; do it once, after the shorter Operational View, right before the staff pilot.
- ANSWERED 2026-10-13 (Eric): option 1. The 72 accepted DOIs went through the batch pipeline (batch 123-130, staged).
- ANSWERED 2026-10-31: New sources: Mac bridge or park Zotero? Mac bridge, pilot on 10 papers first (Eric sets the bridge's Zotero key once).
- RESOLVED 2026-11-02: DOI `10.26603/ijspt20200326` resolves and matches "Criteria-based return to sprinting progression" (see `docs/pilot-screening/wrong-pdf-fetch-2026-11-02.md`).
- ANSWERED 2026-11-02 (Decision Desk 2026-11-02-ssr-pdfs; the 10 left are a hand task in Next): Replace the 24 wrong PDFs in `docs/needs-eric.md` section 1. 2026-11-02: 14 replaced from open-access sources; 10 still need Eric by hand (list in `docs/pilot-screening/wrong-pdf-fetch-2026-11-02.md`). Replaced files are not yet re-queued with `prepare.py --files`.
- ANSWERED 2026-10-10: Q66 and Q94 from Batch 100 (sports medicine opinion pieces, "Current Opinion" framework) stay EXCLUDE. Same rule as all opinion pieces. EXCLUDE records are not in the library. Audit notes are in the Batch 100 workdir (`~/Library/Caches/sportsci-batch-100/verified/`).
- RESOLVED: Batch 99 shortlist gate. Option B was taken (gate kept at 22, builder swap pass in 77cc584, PR #24 merged).
  Note: the gate was lowered once before (Batch 96, 24 to 22). Watch the named-sport pool; it is near the floor.
- ANSWERED 2026-10-31: Has a real concierge pilot occurred? No.
- ANSWERED 2026-10-31: Who leads the pilot and owns the recurring evidence intake/review cadence? Eric Rash.
- ANSWERED 2026-10-31: Unpublish Batch 80 Q37 (sleep-monitoring review with mismatched citations)? Yes, unpublish it (not done yet; see `docs/pilot-screening/batches-80-87-review.md`).
- ANSWERED 2026-10-31: Keep anti-doping lab-method papers with no athlete participants (Batch 72 Q52, Q72)? Keep them.
- Decided 2026-10-10 (Eric): study protocols without results stay OUT of the library. Batch 88 Q03 and Q84
  stay EXCLUDE. Other Batch 88-95 calls (Q39 ACLR protein review included, Q19 and Q72 excluded, Q80 framework
  editorial) are in `docs/pilot-screening/batches-88-95-review.md`.

## Gotchas
- `node_modules` here was once a Windows copy (no run bits, wrong native binaries): if `vite` says Permission denied, move `node_modules` aside and run `npm ci`.
- pdftotext with no flag is NOT `-raw`. Page readers check layout, default and `-raw` text separately (`scripts/ask-library-draft.mjs`, `scripts/ask-library-pilot.mjs`): keep the two in step.
- Zotero order audit: STAGED candidate IDs must equal max(`papers.json` ID)+1, in order. Apply staged candidates
  before a batch with higher IDs merges. `candidate:apply` runs the full audit, so move new batch JSON files aside
  while applying, or it rolls back ("published screening ID ... has no taxonomy record"). See PR #30.
- PMC and Springer block `curl` with a bot check. Use the PMC open-data bucket (Current state, 2026-10-29); take only
  `<PMCID>.<ver>.pdf`, not supplement PDFs in the same folder.
- Drafter subagents may read only selected sections of long papers, or start their own sub-agents. Tell them not to.
  The Opus audit reads the full text and is the real gate.
- Only one session should run the backlog at a time; two sessions would assign the same IDs. Check for open
  `batch-*-staged` branches before starting.
- `node_modules` and `dist` are committed with Windows binaries. Build on Linux only in a scratch copy.
- The public Evidence Library stays openly accessible; the Ask the Library workspace
  requires authenticated Baylor staff access.
- Athlete names, medical records, clinical notes, PHI and any identifying athlete data are
  prohibited as Decision Context. Context must be de-identified.
- A Decision Brief informs professional judgment. It does not diagnose, prescribe, make
  clearance decisions, or become Baylor policy.
