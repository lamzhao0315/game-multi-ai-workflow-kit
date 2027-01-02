# Cross-check and conflict review checklist (English)

> **Version**: v1.2-rc.3  
> **Status**: English companion to [`templates/skill/项目_交叉校验与冲突排查清单.md`](./templates/skill/项目_交叉校验与冲突排查清单.md)  
> **Use**: Independent QA, the coordinating Agent / PM, and the daily start-and-package role. Use the project’s actual ID prefixes after initialization.

Confirm the receiver’s visibility first. Only authorized originals, candidates, and rulings may enter a package. Otherwise provide a desensitized comparison that states its scope, and write “original not checked” when the original cannot be inspected. Do not report a pass without an actual check. Run this list by hand. Do not depend on a named script, scene number, frozen snapshot, or local disk path.

The three-line self-check and formal submission skeleton apply only to formal submissions, formal handoff materials, technical specifications, check-in, and acceptance. Daily discussion does not use them.

### 0. Package checks (do these first)

1. **Dispatch duty**: deliver one Markdown file that carries its own opening, goal, and stop condition. Record the repository, departure commit, and verification scope. If the live default branch was not checked, say so.
2. **Basic check**: version, source location, applicable conditions, section and ending completeness, exceptions, authorization, open items, and rejected items. Absence from the package does not mean the item does not exist.
3. **Deep check**: new scenes, complex window changes, cross-system work, formal modules, and pre-check-in. Inspect aliases, indirect relationships, item and state flow, unlock versus narrative flow, later rulings, candidate versus active state, numeric and implementation risk.
4. **Reverse review**: what a receiver is most likely to misread, which judgment depends on material outside the package, and whether remaining material is enough for this task.
5. **Missing-piece classes**: A already exists but was omitted; B no basis or conflict; C deliberate design blank; D later verification; E external knowledge. Fetch what you can. Do not guess.
6. **Aesthetics**: bring relevant preference entries when the task is creation, review, handoff, or delivery. Preference mismatch is not a hard-rule violation.
7. **Three review levels**: daily discussion is self-reviewed by the lead production AI and judged by the creative lead. Core gameplay, system rules, hostile or NPC behavior, resource cost, numeric balance, traversal and anti-softlock, engineering feasibility, and major cross-scene or cross-system changes must be independently reviewed. “As needed” does not waive those required reviews.
8. **Can the web receiver read the attachment alone?** After hiding internal notes, can the receiver tell when to stop, who continues, what to deliver, and what may still be done?
9. **Do not make the receiver redesign existing mechanisms.** When citing an existing interaction, include the functions, start/stop feedback, applicable actors, and exceptions that change the judgment.
10. **Pre-delivery reverse check**: version, completeness, ownership, and whether the receiver can continue.

### 1. Six required dimensions

1. **Retired wording**: does the draft revive a blacklisted old mechanic, number, or retired phrase?
2. **Cross-file logic ID collision**: do changed dependencies, unlock chains, item flow, formulas, character knowledge, or audiovisual rules conflict with related `DEC-*`, `SYS-*`, `LOC-*`, `CHAR-*`, `ART-*`, or `TECH-*` entries?
3. **Deliberate blanks and silent level-2 edits**: did polishing turn a kept ambiguity, unknown order, or open gap into a settled conclusion?
4. **Scoped authorization and independent acceptance**: check the authorized module and delivery scope. Unseen images are “image not checked”. Unheard audio is “audio not checked / sample missing”. Same-author acceptance is “author self-check”.
5. **Research/business firewall and privacy**: do `RES-*` / `BIZ-*` stay at L3 and avoid covering L1 without a `DEC-*`? Are player records anonymized? Before a public push, was non-public information blocked? If the optional outbound handoff table is used, does it contain only build code, verifiable facts, verification conditions, asset IDs, rights status, licensed uses and term, and dependent upstream version? Does the rights conclusion still come from the intellectual-property slice? Was an internally licensed asset written as publicly releasable? Was an approved change on one channel or language wrongly expanded so that other still-lawful versions were treated as void?
6. **Repository red lines, ignore rules, and dead links**: were existing `archive/` files touched? Were current rules taken from `inbox_raw/`? Were new originals ignored by `.gitignore`? Do GFM relative-link counts match, and does each target exist? Was an engine directory created while engineering authorization is off? Was a `.docx` produced?

### 1a. Delivery, handoff, and write-operation checks

- Level-2 edits keep “original sentence → candidate sentence → creative-lead ruling”.
- One closed question per delivery. Before check-in, inspect the live default branch and related open PRs.
- Aesthetic increment: list entries, actions, confirmation basis, scope, and related changes, or write “no aesthetic increment this time”.
- **Passing materials vs verified instruction vs write operation**: which of the three is this action? Was a relay written as authorization to write the repository or publish? Did Mode A keep the default writing agent to the authorized task branch, commit, push, and PR only? Did merge stay with the human creative lead? Were repository-settings changes kept outside delivery authorization? Did Mode B stay offline-only, with writes, merge, and settings changes left to the lead’s controlled entry? If the four server-side checks did not all pass, did anyone still write as Mode A? Did a relay try to bypass discussion-period no-write, the four passphrase classes, a rights-use conclusion, or the lead’s merge right?
- Fictional scope demo to keep in mind: in Plant Puzzle Game, verified playtest controls plus internally licensed trailer music allow a silent-trailer discussion, not a public cut that still uses that music. An English subtitle change on the project channel only does not automatically void other lawful language or channel versions.

### 2. Severity (P0–P3)

- **P0**: read-only zone touched, permission model misstated, sensitive data in a public repository, or a core ruling seriously broken. Block the merge.
- **P1**: unlock-chain conflict, retired wording, filled deliberate blank, L3 covering L1, or configuration drift. The creative lead must rule before the change.
- **P2**: ignore-rule swallow, LFS/sync gap, author self-check not distinguished from independent acceptance, or missing build/acceptance fields. Fix in the current revision when possible.
- **P3**: typos, a soft hint written as a hard cap, or a missing metadata field. May be fixed under level-1 authority.

### 3. QA-only three-line ending

```text
- Files and logic IDs actually checked: [exact paths and IDs; say so if the set is incomplete]
- Unverified items / evidence gaps: [for example: image not checked / repository permissions and engine run not verified / none]
- Overall release judgment: [pass / pass after revision / needs major rework]
```
