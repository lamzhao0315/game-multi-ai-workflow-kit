# Game Multi-AI Collaboration and Git Version Governance Framework (v1.2-rc.3)

> **Revision date**: 2027-01-02. This English usage guide matches the current Chinese [`FRAMEWORK_GUIDE.md`](./FRAMEWORK_GUIDE.md).  
> **Purpose**: A single-file method guide for no-code creative leads and small teams. Share the link directly. When distributing a copy, we recommend including the matching [LICENSE](./LICENSE) to preserve the copyright notice, permission notice and full text of Section 2. To generate a full project skeleton, also provide the same-version incubator and the complete `templates/` directory.\
> **Desensitization**: This guide uses abstract roles and generic placeholders only. It does not contain private game data.

The Chinese guide remains the complete source for appendix tables, GitHub client notes, and release steps. This English file covers the same working rules, including the optional outbound handoff example and the split between passing materials, verified creative-lead instructions, and write operations.

---

## Part 1. Method and day-to-day use

### 1.1 Why multi-AI game work drifts

Indie and small teams often use several AIs at once (design notes, concept art, competitor breakdowns, code). After several rounds, the usual failures are missing governance, not model quality:

1. **Split canon**: one window still writes the old system while another already uses the new rule.
2. **Context bloat**: every new chat pastes the whole design bible, so premises are missed or invented.
3. **Silent rewrite**: “polish this” fills in a deliberate blank or changes a locked rule.
4. **Lost drafts**: local disks, web chats, and cloud copies each claim to be the latest baseline.

The kit uses **the Git default branch as the only cloud distribution baseline**, **Pull Requests as the human creative lead’s review gate**, and **fixed-filename slices plus stable logic IDs** for precise collaboration. The human lead keeps the final merge.

### 1.2 Decoupled roles

Rules are not bound to a named AI model, brand, or hosting platform. Fill the abstract roles with whatever tools the project actually uses. Write access is a separate fact from the role name.

| Abstract role | Core duty | Permission boundary |
| :--- | :--- | :--- |
| **Human creative lead (Lead / Owner)** | Final design ruling, task dispatch, PR review, and merge to the default branch | Highest design authority and final release of the default branch |
| **Coordinating repository Agent / PM** | Schedule, breakpoints, versions, missing-piece coordination, cross-document checks, Skill maintenance, and delivery. Default sole writer of the official repository | May write a task branch and open a PR only after Mode A is verified. Never push the default branch, never self-merge, never delete history. If the four server-side checks are not all passed, fall back to candidate-only / read-only work |
| **Daily start and package role** | Read-only retrieval of current sources; prepare starting instructions and materials; review complex handoffs and required risk cases | Read-only. Does not create branches, commit, push, open PRs, change settings, or clean up by default |
| **Lead production AI** | Core gameplay, systems, narrative, levels, research, and commercial drafts | Completes the assigned package only. Does not approve or operate the repository |
| **Independent QA and visual AI** | Concept images, audiovisual acceptance, and back-to-back review | Reviews only authorized materials. Same-person or same-model review must be marked “author self-check” |
| **Engineering AI** | Scripts, scenes, DCC export, and build help after the independent engineering switch is on | Driven only by that switch. Do not create engine directories before authorization |

### 1.3 Passing materials, verified instructions, and write operations

Keep these three actions separate. None of them creates a new design-authority level.

| Action | Meaning | Allowed result | What it does not authorize |
| :--- | :--- | :--- | :--- |
| **Passing materials** | Hand an authorized draft, package, handoff table, or candidate file to the lead, another window, or a downstream tool | The receiver may read, discuss, or continue preparation inside the original authorization | Approval, repository writes, creating a repository, tagging a release, or public publication |
| **Verified creative-lead instruction** | An explicit instruction from the creative lead for this target, scope, and candidate, after the receiver has checked that it came from the lead and matches the current task | The matching passphrase category may start | A paraphrase, chat quotation, model suggestion, or “it looks approved” |
| **Executing a write operation** | A write operation means creating a branch, committing, pushing, opening a PR, merging, changing settings, or any other repository write. This row only names the action class. It does not mean one role may perform every listed action | **Mode A default writing agent**: only after verification and this explicit authorization, write the task branch, commit, push that branch, and open a PR. **Merge is always performed by the human creative lead**. **Changing repository settings is not granted by delivery authorization**. **Mode B agent**: prepare materials offline only. Writes, merge, and settings changes are handled by the lead through the controlled entry | Receiving materials or hearing a relay; delivery authorization also does not grant merge or settings changes |

Reuse Mode A / Mode B and the four server-side checks. Mode A still requires a verified target repository, actual identity, and write permission, plus all four checks passed. Every other case is Mode B. **Mode B is offline delivery only**: candidate files go to a separate temporary directory or the conversation, and the creative lead’s controlled entry submits and merges. No relay may bypass discussion-period no-write, the four passphrase classes, three-level revision authority, public/private isolation, rights-slice conclusions, or the lead’s merge right. Roles are replaceable.

### 1.4 Modular slices and authority levels

1. **Core and systems**: world rules, core loop, interaction, numbers, and key rulings (`DEC-*`, `SYS-*`).
2. **Content and levels**: plot, characters, unlock topology, and per-level design (`LOC-*`, `CHAR-*`).
3. **Art and audio**: style baseline, prompt locks, UI/SFX/BGM samples (`ART-*`).
4. **Tech and pipeline**: engine version, renderer, DCC export, and smoke tests (`TECH-*`), only after the independent engineering switch.
5. **Research and business**: competitor notes, anonymized playtest summaries, pricing, store pages, and launch delivery (`RES-*`, `BIZ-*`). This layer is L3. It does not rewrite L1 design unless the lead issues a `DEC-*` ruling.

The default branch decides **which version is currently distributed**. An entry’s real force still depends on source directory, level, status, scope, and promotion ruling.

Rights checks stay in the on-demand commercial-release and intellectual-property slice. An optional outbound handoff example may record one delivery’s build code, verifiable facts, verification conditions, asset IDs, rights status, licensed uses and term, and dependent upstream version. Downstream publicity or release tools govern that specific delivery only. They do not rewrite design and do not invent a rights conclusion. The example can be deleted without blocking research-and-development initialization. If a separate publicity kit appears later, the two kits may offer optional two-way pointers only. Neither kit depends on the other.

### 1.5 Fictional demo: Plant Puzzle Game

These scenes are fictional and only show scope isolation.

1. **Controls verified, trailer music licensed for internal use only.** Playtest build `PPG-PLAY-0007` has verified directional, confirm, and back controls. Asset `AUD-BGM-014` is licensed for internal use only. The team may discuss a silent trailer for internal review. It may not publish a finished video that still uses that music. A silent trailer still needs its own picture, font, channel, and lead approval before any public release.
2. **English subtitles changed on the project channel only.** The lead approved an English subtitle revision for the project’s own channel. Other language versions and other channel versions that still have a lawful basis are not automatically voided. Changing another language or channel needs its own check and approval.

### 1.6 Visibility, four zones, and initialization

Keep three boundaries distinct: the public framework repository, the game instance repository (private by default is strongly recommended), and desensitized or authorized materials that may be sent to an external AI.

- `archive/`: existing files are 100% read-only.
- `inbox_raw/`: append-only in daily use; never treat it as current rules.
- `docs/`: editable after the lead’s ruling. Only entries marked currently locked and in scope are L1. `docs/04_research_biz/` is L3.
- `skill/`: fixed filenames. The research-and-business slice inherits L3. The aesthetic archive and the rights slice are on-demand and are not design sources of truth.

**Incubate with AI.** Ask to “initialize the target repository skeleton” and provide this guide, the incubator, and complete `templates/`. If the guide, templates, or version is missing, stop after the interview and configuration table. The creative lead creates the remote repository. Mode A may open a task-branch PR only after this confirmation and all four server-side checks. Otherwise deliver candidate files offline.

**Copy by hand.** Copy all 27 files under `templates/`, including 6 zero-byte placeholders. Rename `README_TEMPLATE.md` and `.gitignore_TEMPLATE`. Fill the 17 configuration items. After the optional outbound handoff section is deleted, the same 27-file research-and-development skeleton still initializes.

Without authorization, work stays offline: do not create a repository, do not generate real business data, and do not publish a release.

### 1.7 Mode A, Mode B, and the four server-side checks

Decide the single mode before showing a confirmation passphrase.

The four server-side checks are: (1) the identity can write a task branch; (2) the identity can open a PR; (3) a direct push to the actual default branch is rejected by the server; (4) after the lead has approved and other merge conditions are already met, the server still rejects a self-merge by that identity.

| Condition | Mode | Passphrase |
| :--- | :--- | :--- |
| Target not connected, read-only, no write permission, or target / identity / write permission / protection rules unverified | Mode B, offline delivery | Confirm output files |
| Verified write access, but any of the four checks failed, was not verified, was marked not applicable, or belongs to another identity or configuration | Mode B, offline delivery | Confirm output files |
| Target and identity verified, task-branch write access present, and all four checks passed with applicable evidence | Mode A, task-branch PR | Confirm initialization submission |

Mode B still does not write if it receives the Mode A passphrase. Client button settings are recorded separately and do not count as server-side evidence.

Four passphrase classes: (1) draft / organize / confirm output files = zero writes; (2) confirm initialization submission = Mode A only, for the approved path plan; (3) finalize / check in / submit delivery = bound to target repository, intake number, and approved candidate; (4) retain only, do not check in = append `inbox_raw/` only. A one-time Word/PDF export is separate and does not authorize writes.

---

## Part 2. Seven default iron rules

1. **Cloud distribution baseline**: the lead’s merge to the default branch is the current distribution baseline. Entry force still follows L1–L4.
2. **Passphrase gate and honest permission boundary**: no writes during discussion; decide the single mode before showing a passphrase; keep client-side limits distinct from repository-level hard isolation certified by the four server-side checks.
3. **Three-level revision authority**: formatting and typos may be fixed directly; setting, order, or deliberate-blank changes need a prior ruling and a PR audit trail; locked intent must not be overturned.
4. **Stable logic IDs and anti-bloat packages**: fixed working-layer filenames; exact commit SHA on every package; about 8,000 characters is a soft split hint; formal submissions use the three-line self-check; daily discussion does not.
5. **Independent `inbox_raw/` retention and public/private isolation**: duplicate-preventing intake numbers; public-release judgment before push; mistaken-upload outlet; accurate Git LFS billing and object checks.
6. **No-Word iron rule**: maintain `.md` and necessary assets in daily work; export `.docx` only when the lead asks for external reading.
7. **Refresh the manual on structural change, and release from an exact tag**: README and the usage manual point to the Releases entry; tag an already reviewed commit; engineering integration follows the independent authorization switch.

---

## Part 3. License

This version makes the source and documentation available under [MITNC-1.0 (MIT + NO CLAUDE)](./LICENSE). Eligible users may use, modify and commercialize the materials free of charge subject to the license. Section 2 defines the exclusions for Anthropic, its affiliates and other specified parties.

Under Section 2(c), licensees may not sublicense, transfer, sell or knowingly provide the work or any derivative work, dataset or weights derived from it to an excluded party. Merely hosting or publishing the work in a public repository or on a website does not breach that provision. Independent third-party licensees may use their chosen tools or services for their own non-Anthropic purposes. This grants Anthropic and its affiliates no rights to retain, train on, evaluate, distill or otherwise use the work.

Under Section 1, all copies or substantial portions of the work must include the copyright notice, permission notice and full text of Section 2. Redistribution, sublicensing and derivative works remain subject to Section 2. We recommend including the complete LICENSE from the same version to carry those notices. Separately licensed third-party materials remain subject to their own terms. The license text governs.

Copyright (c) 2026 lamzhao0315 (烧肉)

When reusing the templates, keep the full notice in [templates/THIRD_PARTY_NOTICES.md](./templates/THIRD_PARTY_NOTICES.md).

The game’s own design, code, art, audio, and procured or collaborative content follow actual ownership, contracts, and applicable licenses.

For the full configuration table, package recipes, and appendix procedures, use the Chinese [`FRAMEWORK_GUIDE.md`](./FRAMEWORK_GUIDE.md) together with this English guide. The English review checklist is [`REVIEW_CHECKLIST.en.md`](./REVIEW_CHECKLIST.en.md). The Chinese project review checklist remains [`templates/skill/项目_交叉校验与冲突排查清单.md`](./templates/skill/项目_交叉校验与冲突排查清单.md).
