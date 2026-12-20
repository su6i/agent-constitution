# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## 2026-12-20 — guard-data-leak: allow-list OpenSSH algorithm identifiers

### Fixed

- **`templates/hooks/guard-data-leak`**: allow-listed standard OpenSSH protocol algorithm names ending in `@openssh.com` (such as FIDO2 `ecdsa-sk` and cipher/MAC identifiers) in the email-leak check to prevent false positives on SSH configurations and Ansible roles.

---

## 2026-09-11 — phd-search-francophone 1.2.0: drop the licence filter, add the Mila procedure

### Fixed

- **`skills/phd-search-francophone.md` §A**: removed the driving-licence exclusion. It was
  copied from the job-search filters, but CS/AI doctoral contracts do not require a licence,
  so in a PhD sweep it could only reject offers for nothing. A one-line note now keeps it
  from being re-added.

### Added

- **§F — Mila supervision request**: the two parallel applications (Mila portal, 15 Oct →
  1 Dec, up to 3 professors, answers Feb–Apr; plus the university admission with its own
  deadline), eligibility, language, stipend range, and the work order to finish before
  15 October. Verified on mila.quebec on 2026-09-11.

---

## 2026-09-10 — new skill: francophone PhD search sources

### Added

- **`skills/phd-search-francophone.md`**: the catalogue of PhD/post-doc sources for
  French-speaking Europe and North America (France, Wallonie-Bruxelles, Suisse romande,
  Luxembourg, Québec), the mailing lists that carry francophone offers before they reach
  any website, and the hard exclusions that run *before* FIT scoring — défense/nucléaire,
  **ZRR/PPST** (ministerial clearance, unavailable to a non-EU national), clearance or
  nationality wording, and the driving-licence requirement. Also records the Academic
  Positions trap: the site offers no AI/ML field, so an alert built on `computer-science`
  alone returns Nordic noise.
  The content previously lived in a private, non-versioned directory
  (`@-Amir/Apply/2026-2027/context/`), where it was reachable from exactly one project.

### Changed

- **`README.md`**: skill count 374 → 375, and the stale badge (368) realigned with it.

---

## 2026-09-09 — self-learning loop review: the distiller must state the rule, not point at it

### Fixed

- **`bin/distill-lessons.sh` / `templates/lesson.md` / `rules/080-knowledge-capture.md`**:
  the distiller emitted `Rule: see the contributing lesson files for the fix`,
  which defeats the entire mechanism — `_memory/WORKER-RULES.md` is the only
  artifact injected into a delegation prompt, and the lesson files are not, so
  the promoted entry pointed the reader at something it can never see. The
  lesson schema gains a `rule:` header field (one self-contained imperative),
  the distiller emits it verbatim, falls back to the Solution section, and
  refuses to promote a pattern that has neither. The entry temp file also moved
  out of the repo working tree into `mktemp`, so a distiller run can no longer
  leave a stray `.distill-entry.tmp` next to the source.

---

## 2026-09-09 — self-learning loop: forced injection of earned lessons (wo-manager-0024)

### Added

- **`rules/080-knowledge-capture.md`**: extended with §5 (Lesson Format —
  machine-parseable header terminated by `---`, nine fixed body sections,
  adapted from hermes-academy's `Lesson` schema with every gamification
  field dropped), §6 (Back-End Injection — a distiller promotes a pattern
  seen in `N = 3` lessons into `_memory/WORKER-RULES.md`, the channel
  already injected by path into every delegation prompt; N = 3 and the
  reasoning for it are documented in the rule text and the script), §6b
  (Mechanical `[MECHANICAL]` rules become a `wo_guard.sh --once` assertion;
  unenforceable patterns stay `[ADVISORY]` prose), and §6c (Home). Closes
  the back half of the loop the rule previously covered only capture for.
- **`templates/lesson.md`**: the reduced lesson schema (Problem,
  Investigation, Solution, Why This Works, Common Mistakes, Alternative
  Solutions, Before vs After, Commands Used, Files Modified) with no XP,
  streaks, quizzes, or progress files.
- **`bin/distill-lessons.sh`**: scans `_memory/lessons/*.md`, groups by
  `pattern_id`, and promotes any pattern seen `N = 3` times into a new
  numbered, idempotent entry in `_memory/WORKER-RULES.md` §"Recorded defect
  patterns", tagged `[MECHANICAL]` (with the literal `wo_guard.sh --once`
  line) or `[ADVISORY]`.

## 2026-09-09 — validate-links: stop reporting code samples as broken links

### Fixed

- **`bin/validate-links.sh`**: the link extractor grepped the whole file with no
  awareness of fenced code blocks or inline code spans, so it reported 16
  broken links on a clean `main` — every one a false positive from markdown
  that was being *shown*, not *used*: Go generic syntax
  `assertEqual[T comparable](t *testing.T, got, want T)`, Solidity
  `new uint32[](2)`, an example ADR index table, a generated README's
  `See [CONTRIBUTING.md](CONTRIBUTING.md)`, example `assets/demo.gif`
  references, and prose quoting `[url](url)` to describe markdown syntax
  itself. A new `strip_code` helper drops fenced blocks and blanks inline
  spans before extraction. The repo now reports 1279 links checked, 0 broken.
  Verified not to mask real breakage: a probe file containing one broken prose
  link, one broken link inside inline code and one inside a fence reports
  exactly the prose one.

---

## 2026-09-09 — video-triage 1.0.1: four defects found in the first live trial

### Fixed

- **`skills/video-triage.md` (1.0.0 → 1.0.1)**: the first live run of the skill
  (a 38:49 video, run by an external Gemini client) produced a correctly shaped
  report but exposed four real defects, each now closed by an explicit rule:
  minutes-saved was guessed rather than summed from the ✅ chapter rows (498s
  of marked ranges reported as 26:49 saved instead of 30:31); 75% of the video
  collapsed into a single 29-minute chapter row, which is the chapter map
  giving up — rows are now capped at 10 minutes or 25% of duration, whichever
  is smaller; deep links were emitted as `[url](url)` instead of bare URLs in
  backticks; and the golden-points section restated the ✅ chapter titles,
  becoming a second chapter map instead of carrying substance.

---

## 2026-09-09 — video-triage skill: 90-second, no-download video worth-watching triage (WO-constitution-0017)

### Added

- **`skills/video-triage.md`**: new skill that decides whether a (mostly
  YouTube) video is worth watching, under a hard ≤90-second / ≤2-model-call /
  zero-download budget — no `yt-dlp` media download, no `ffmpeg`, no Whisper
  transcription, ever. Transcript comes from YouTube's own captions, via a
  three-rung extraction ladder (Gemini ingesting the URL directly, a plain
  HTTP fetch of the caption track, then the `youtube-data-api` skill for
  exact counts only). Scores every video on five weighted sub-scores (signal
  density, novelty, evidence, actionability, noise penalty) into a four-tier
  verdict, and renders a ten-section Persian report (video card, verdict and
  score table, important headings, full summary, chapter map with worth
  flags and `t=` deep links, timestamped golden points, claims to verify,
  named resources, top-comment signal, ledger note). Adds a JSONL ledger at
  `~/.local/share/agent-projects/_memory/video-triage/triaged.jsonl` so a
  previously triaged URL never spends a second call, a per-channel running
  average that flags an `auto-skip candidate` below score 35 (reported only,
  never acted on automatically), and a batch mode that ranks a list or
  playlist in one table and reserves full reports for videos scoring 55+.
- **`README.md`**: registered `video-triage` in the Content, YouTube &
  Marketing skill index; updated the section and repo-wide skill counts.

---

## 2026-09-08 — track the machine-global git hooks; fix guard-data-leak SSH-URL false positive (WO-constitution-0016)

### Fixed

- **`templates/hooks/guard-data-leak`**: the email-address scan in section 4
  matched `git@github.com`-shaped SSH remote URLs (`user@host.tld`) as a real
  email address, blocking any commit or push whose diff mentioned a plain
  `git clone git@github.com:owner/repo.git` remote — including this
  project's own error messages. The allowlist now exempts
  `(git|hg|svn)@(github|gitlab|bitbucket|codeberg|sr.ht|git.sr.ht).` while
  still catching a real address at any other host (`git@company-mail[.]com`
  is still blocked).
- **`templates/hooks/guard-data-leak`**: section 4's credential and email
  checks now run per changed file instead of over one combined diff blob, so
  a block reports the actual file name — and, in `range` mode (pre-push),
  `<file> (in <base>..<head>)` instead of the untraceable "staged additions".
- **`bin/test-guard-data-leak.sh`**: new regression test covering the SSH-URL
  allowlist, a real email at a non-forge host, per-file/range attribution
  across a two-file range with only one polluted file, and the pre-existing
  `.env`-blocking behavior. Wired into `.github/workflows/validate.yml`.

### Added

- **`templates/hooks/_dispatch`** and **`templates/hooks/guard-language-policy`**:
  tracked into the repo alongside `guard-data-leak` — until now these three
  hooks existed only as untracked files at `~/.config/git/hooks/` on one
  machine (reached from every repo through `git config --global
  core.hooksPath`), so a fresh machine or an accidental `rm` had no data-leak
  gate at all, and no path existed to ship a fix to it. `templates/hooks/`
  now holds both hook installation models: the per-repo hooks
  (`pre-commit`/`pre-merge-commit`/`commit-msg`, copied into a single repo's
  `.git/hooks/`) and these three machine-global hooks (installed once into
  `~/.config/git/hooks/` and reached from *every* repo on the machine via
  `core.hooksPath`).
- **`install.sh`**: new `install_global_git_hooks()` step installs
  `_dispatch`, `guard-data-leak` and `guard-language-policy` into
  `~/.config/git/hooks/`, generates the four thin per-hook-name dispatch
  wrappers (`pre-commit`, `pre-merge-commit`, `pre-push`, `commit-msg` — each
  just `exec .../_dispatch <hook-name> "$@"`) and sets `git config --global
  core.hooksPath` to that directory. Idempotent: an unchanged file is a
  no-op, a missing file is installed, and a file that already differs from
  the repo's copy is never overwritten silently — its diff is shown and the
  installer asks before replacing it (skips with a warning in `--dry-run` or
  non-interactive use). An existing `core.hooksPath` pointed elsewhere is
  left untouched with a warning rather than clobbered.
- **`bin/sync-repo-hooks.sh`**: reports, and with `--apply` repairs, drift
  between `templates/hooks/` and the per-repo copies that repos vendor into
  their own `.git/hooks/`. `bin/sync-projects.sh` never touched hooks, so
  those copies only ever updated by hand: at the time of this fix all 20
  repos on the owner's machine carried a `pre-commit` older than the
  template, every one still blocking commits on the false positive above.
  Dry run is the default; `--apply` is required to write.
- **`README.md`** / **`docs/fa/README.fa.md`**: documented the
  machine-global hook layer next to the existing per-repo hooks section.
- **`rules/040-git.md`**: cross-referenced the global, unconditional
  `guard-data-leak` / `guard-language-policy` hooks as the machine-wide
  backstop that runs even in repos that never installed the per-repo hooks.

---

## 2026-09-06 — session transcript pointer hook (T-957)

### Added

- **`templates/claude-code-hooks/session-transcript-pointer.py`**: new optional
  SessionStart hook extracted from ai-router's T-951 `_transcript_block()`.
  Injects the current session's raw `.jsonl` transcript path and the most
  recent previous transcript into context so an agent after `/clear` can grep
  past logs directly.
- **`templates/claude-code-hooks/README.md`**: registered
  `session-transcript-pointer.py` in the session-protection hooks table.
- **`templates/claude-code-hooks/settings.snippet.json`**: registered
  `session-transcript-pointer.py` under SessionStart hooks.
- **`rules/050-session-start.md`**: cross-referenced
  `session-transcript-pointer.py` in §Where Transcripts Live as the mechanical
  counterpart to the transcript stores table.

---

## 2026-09-04 — restore green CI (T-917 follow-up)

### Fixed

- **`rules/DIGEST.md`**: regenerated with `bin/generate-digest.sh` so it matches
  the current `rules/*.md`; the digest-freshness job was failing on stale content.
- **`CHANGELOG.md`**: removed a trailing space that failed `markdownlint` MD009.

---

## 2026-09-03 — centralize identifier prefixes and strict ID rules (T-917)

### Added

- **`_memory/PREFIXES.tsv`**: established as the single source of truth for allowed identifier prefixes.
- **`bin/validate-prefixes.sh`**: new script to mechanically validate the prefixes table in `rules/075-identifiers.md` against `_memory/PREFIXES.tsv`. CI wiring skips execution if no vault is present.

### Changed

- **`rules/075-identifiers.md`**: rendered the identifier prefixes table directly from `_memory/PREFIXES.tsv` to prevent drift. Added four explicit clauses:
  (a) explicitly defining what counts as an item needing an ID (if the owner wants to point at it in one word, it needs an ID).
  (b) allocate first, write second rule preventing multiple sessions from inventing the same number (N-035 b-7-a).
  (c) one decision = one ID rule (e.g. `D-231-a`, `-b` rather than new top-level IDs).
  (d) the prefix table itself is now generated between `<!-- PREFIXES:BEGIN -->` /
      `<!-- PREFIXES:END -->` markers; hand-editing inside them is a violation,
      caught mechanically by `bin/validate-prefixes.sh`.
- **`.github/workflows/validate.yml`**: wired `bin/validate-prefixes.sh` in as a new
  `validate-prefixes` job alongside the existing validators.

## 2026-09-01 — pre-commit: Telegram leak-guard patterns (T-912)

### Added

- **`templates/hooks/pre-commit`** (Rule 4) — flags a Telegram channel/chat ID literal (`-100…`), a working `t.me/+…` invite link, or a project's scrape-target domain (read from the local `.env`'s `TARGET_SITE_BASE_URL`, never duplicated into this repo) in newly added lines. Closes the second half of the B-034 remediation: `su6i/telegram-video-automation` leaked a live invite link and channel ID through this exact gap.

---

## 2026-09-04 — Telegram course channel skill: republish the tail index

### Changed

- **`skills/telegram-course-channel.md`** (v1.1.0 → v1.2.0) — Step 6 treated every index as reserved real estate. That is only true of a *head* index, which must sit above the videos and therefore in slots created before the first upload. A **tail** index has the opposite nature: the end of an append-only channel is the one place you can always add to, so it should be republished after each upload batch rather than pinned to fixed ids. Three consequences, and they are why this is the better shape: it can never be buried (a member opening the channel lands on the newest message, while a reserved tail index sinks by about one message per upload forever), it has no slot ceiling so its line can carry every link the head index carries instead of dropping some to fit, and nothing needs sizing for the future. Records the ordering as the safety property — post the new copy first, delete the old only once every new post has landed, move the pin last, so a mid-run failure leaves two indexes rather than none — plus the two details that are easy to miss: republished posts must be sent silently or every batch notifies every member once per index post, and each cycle burns the previous ids, so the pin is the only address that survives a republish.

## 2026-09-04 — Telegram course channel skill: the entity budget

### Changed

- **`skills/telegram-course-channel.md`** — the index-sizing formula in Step 4 counted characters only, which is exactly the blind spot that later cost the source channel 307 dead links. Telegram caps a message at **100 entities** and drops the excess *in silence* — no error at send or edit time, the text renders, and every link past the 100th becomes dead plain text. Step 4 now sizes against both budgets (`posts = max(ceil(chars/3700), ceil(entities/100))`), counts characters in UTF-16 code units as Telegram does rather than Python `len()`, and states the trap that made this expensive: enriching an index line from one link to three (video + resource archive + subtitle) triples the entity count while barely moving the character count, so the reserve must be sized for the *final* line shape, decided on paper before any slot is reserved. Also records that decoration competes with links for the same budget (bolding every header on a 283-lesson index costs ~59 entities), that a deleted message can never be edited and so permanently shrinks the slot pool, and that a caption-overflow continuation outlives its parent video — a purge that correctly filters on *has a video* leaves those behind as orphans, which are the only messages that can still become index slots after the fact. New limits-table rows for entities and for deletion; the pre-flight checklist now requires the final line shape up front, an entity-aware generator that hard-fails instead of silently truncating, and a single shared builder whenever a channel carries more than one index.

## 2026-08-31 — new skill: Telegram Course Channel

### Added

- **`skills/telegram-course-channel.md`** — how to publish a course library (video, resources, subtitles, index) to a Telegram channel. Written from a 283-lesson channel that was built in three separate passes and cannot be repaired, only linked. Covers the one invariant a chronological, append-only medium imposes (one lesson = one contiguous message group), the index slots that must be reserved before the first video, the platform limits and what each one silently breaks, the ffmpeg traps hit on the way (`-q:v` ignored by libx265, forced fps destroying A/V sync, Rosetta costing 2.9×), the idempotence rules, and the leak gate for distilling someone else's transcripts into a public skill.

## 2026-08-20 — remove legacy ai-router skill

### Removed

- **`skills/ai-router/`** — directory deleted and archived. The repo is PUBLIC, so the code is preserved as a frozen reference at `https://github.com/su6i/ai-router/blob/main/docs/legacy/ai-router-skill-v0/`.

## 2026-08-18 — CI green again: the retired USPTO Developer Hub

### Fixed

- **`skills/scientific-db-uspto-database.md`** (now versioned, v1.0.1) — two references pointed at
  `developer.uspto.gov`, a host that was retired on 2026-06-05 and now refuses
  connections outright. *Check Internal Links* had been failing on `c26f9b6`
  with `2 dead links found`. The link checker was right: `curl` from a normal
  machine gets the same `ECONNREFUSED`, so this was a genuinely dead upstream,
  not a runner being blocked. Both references now point at the Open Data Portal
  (`data.uspto.gov`), which absorbed the API catalog, the TSDR documentation and
  the Bulk Data Storage System.
- The same section now records **why deep links into `data.uspto.gov` are
  forbidden**: it is a single-page app that answers HTTP 200 for any path,
  including nonsense ones, so a dead deep link is indistinguishable from a live
  one to a link checker. Link the root, navigate from there.

## 2026-08-15 — CI green again: markdownlint + one dead upstream link

### Fixed

- **`skills/rtl-persian-app-patching.md`** (v1.0.1 → v1.0.2) — an unindented
  fenced block inside an ordered list reset markdownlint's numbering
  (`MD029/ol-prefix`, item 4 read as a new list). The block is now indented
  into its list item. Caught by *Lint Markdown Files* on `b5be410`.
- **`skills/codehealth-mcp.md`** (now versioned, v1.0.1) — the upstream
  CodeScene doc `docs/getting-a-personal-access-token.md` was renamed to
  `docs/authentication.md`; the old URL 404s and had been failing the
  *Check Internal Links* job on every push since 2026-08-13. Link updated
  (verified 200) and the file gained the `version:`/`updated:` fields rule 036
  requires.

---

## 2026-08-15 — new skill: forcing Persian/RTL into apps you don't own

### Added

- **`skills/rtl-persian-app-patching.md`** (v1.0.0) — how to make a
  third-party app render Persian/Arabic correctly when you cannot touch its
  source. Two routes, plus the classification step that decides between them
  (native Swift/AppKit apps have no injection surface at all — as of 2026 that
  includes ChatGPT and Gemini for Mac, so an RTL patch must never be promised
  for them).
  - **Electron (`app.asar`):** the five steps that are individually
    sufficient to brick the bundle if skipped — deriving the repack `unpack`
    glob from the existing `app.asar.unpacked/` tree (a hardcoded extension
    list packs extensionless native helpers *into* the archive and they die
    with `Malformed Mach-O file`), writing `ElectronAsarIntegrity` as the
    SHA-256 of the ASAR **header** rather than of the whole file (the
    whole-file hash is why patchers end up disabling the integrity fuse and
    permanently stripping tamper protection), ad-hoc re-signing after the
    `Info.plist` write (an unsigned bundle on Apple Silicon fails with
    `Launchd job spawn failed`), and verifying by running the executable
    directly so the fatal log is visible.
  - **Web apps:** an MV3 content-script skeleton with a debounced
    `MutationObserver`, since streamed LLM responses defeat a one-shot pass.
  - **BiDi guidance:** why `unicode-bidi: plaintext` mis-directs the most
    common Persian sentence shape (one opening with a Latin technical term —
    first-strong reads the `G` in "Gemini web app رو …" and lays the whole
    line out LTR), with the script-ratio alternative and the rule that line
    direction follows the *language*, not the first character.
  - Font caveat: never `* { font-family: … !important }` — it eats icon fonts.

### Changed

- Skill count 367 → 368 in `README.md`, `docs/fa/README.fa.md`, `CLAUDE.md`,
  `AGENTS.md`, and `install.sh`.
- **`skills/rtl-persian-app-patching.md`** v1.0.0 → v1.0.1 — Telegram Desktop
  was listed as an Electron target; it is Qt/C++ and has no `app.asar`. The
  scope line now separates Electron targets from Qt/native ones.

---

## 2026-08-13 — rule 075 enforcement: the hook was disabling itself

### Fixed

- **`templates/claude-code-hooks/enforce-identifiers.py`** — the anti-loop
  guard was `if payload.get("stop_hook_active"): return 0`, which trips on
  *any* Stop hook blocking the turn. Once an unrelated gate blocked a message,
  the rewritten message reached the owner with the identifier check never
  running — the rule-075 violation the owner has now reported three times. The
  guard is now keyed on a fingerprint of the message this hook itself last
  blocked, so an unrelated hook's block no longer grants a free pass, while
  re-blocking the same text still cannot loop.
- **`templates/claude-code-hooks/enforce-identifiers.py`** — the template had
  also drifted two fixes behind the installed copy: it still read the
  non-existent `payload["message"]` field and lacked `last_assistant_text()`
  entirely, so the template version was a guaranteed silent no-op. Anyone who
  installed the hook from this repo got a hook that could never fire. The
  template is now the working version.

### Changed

- **`rules/075-identifiers.md`** — §Agent Obligations records the loop-guard
  narrowing and the general lesson: when a rule is violated repeatedly despite
  being mechanically enforced, suspect the enforcement path before rewriting
  the rule.

---

## 2026-08-11 — forbid git stash/checkout --, close two hook enforcement gaps

### Added

- **`rules/040-git.md`** — new §Forbidden Working-Tree Commands: `git
  checkout -- <file>` and `git stash` are now forbidden outright, since both
  discard uncommitted work with no recovery path. `git restore --staged` is
  explicitly carved out as unaffected (it never touches the working tree).
- **`rules/070-work-orders.md`** — new Definition-of-Done bullet: a WO that
  writes or edits any hook must prove it fires — registration in the
  relevant `settings.json`/`.git/hooks`, plus a live trigger of both the
  deny path and the allow path. A written-but-inert hook is not "done".

### Fixed

- **`templates/claude-code-hooks/enforce-identifiers.py`** — the canonical
  template had drifted from the live, already-fixed copy: it still read the
  Stop event's non-existent `message` field and was a guaranteed silent
  no-op. Synced to the live version, which reads the last assistant turn
  from the transcript instead and guards against `stop_hook_active` loops.
- **`templates/claude-code-hooks/settings.snippet.json`** — aligned the
  `Stop` hook entry's timeout/status message with the live installed hook.
- **`templates/hooks/pre-commit`** — Rule 2 (docs-required check) no longer
  blocks a commit that touches only `.gitignore`/`.gitattributes`; those
  files change git's tracking behaviour, not the program's, so there is
  nothing to document. Only applies when no other file is staged alongside
  them.

## 2026-08-10 — five owner rulings: parallelization, licenses, language, ids, worker feedback

### Added

- **`rules/085-orchestration-topology.md`** — new §Maximum Low-Risk
  Parallelization: when tasks touch disjoint files, branches or repos and
  none gates another, they are dispatched in parallel without asking; asking
  permission when the test already answers yes is itself the error. Reconciles
  the apparent conflict with serial premium sessions by naming the layer —
  parallelism belongs to the $0 worker layer, not to premium architect
  sessions.
- **`rules/025-research-first.md`** — new §License Default for Third-Party
  Code: absence of a LICENSE file or license field is read as absence of a
  restriction, so the code is treated as usable; a license whose text
  explicitly forbids the intended use blocks adoption. Supersedes two earlier
  decisions that had blocked code purely for carrying no license.

### Changed

- **`rules/015-language-selection.md`** — the adoption gate is no longer
  CPU/RAM only. Smaller binaries, genuine cross-platform distribution, higher
  reliability and faster installation now count as qualifying benefits in
  their own right, each requiring a written module-specific argument rather
  than a general preference. Python remains the default and the bulk of every
  codebase; the gate changes from "profile first" to "justify first".
- **`rules/075-identifiers.md`** — a reply's closing owner-decision list must
  carry the stable `REGISTRY-IDS` identifiers, so the owner can approve by
  number; a list without them is incomplete, not merely terser.
- **`rules/076-independent-review.md`** — when a worker returns incomplete
  output, the reviewer re-prompts the *same warm* worker session with the
  specific defect instead of redoing the work in premium context, records the
  lesson in the executor runlog, and demands evidence the worker cannot
  fabricate (a screenshot) for verification tasks.
- **`templates/claude-code-hooks/enforce-identifiers.py`** — also catches the
  "decision heading present but no identifier under it" failure mode.

---

## 2026-08-09 — codify five owner rulings (D-028, D-029, D-030 + two new)

### Added

- **`rules/015-language-selection.md`** (new) — Python is the default
  language for every project; Rust/Go are permitted only for a profiled hot
  path (Rust: low-latency/real-time, Go: network services/concurrent CLIs),
  gated on a mandatory profile-first rule and a documented FFI boundary
  (PyO3/maturin for Rust, cgo or a separate binary for Go). Codifies D-028.
- **`rules/085-orchestration-topology.md`** — new §Idea-to-WO Immediacy: any
  topic/idea handed to the manager immediately spawns a warm architect to
  write a WO and place it in `_memory/QUEUE.md`; a chat note is never a
  substitute for a WO. New owner decree, registered as D-037.
- **`rules/080-knowledge-capture.md`** — new §3c Content Strategy Register:
  content-production strategy, broken down per platform, is logged as a
  durable reference under `<vault>/idea/35-Content-Strategy/`. New owner
  decree, registered as D-038.

### Changed

- **`rules/040-git.md`** §Review→Amend→Merge→Push Protocol — the merge
  command handed to the owner must always carry a pre-written `-m "..."`;
  composing the merge message is never the owner's job (D-030).
- **`rules/070-work-orders.md`** — reworded the WO-location split so the
  cross-project/manager carve-out (`_memory/wo/`, `wo-manager-NNNN`) is
  stated before the single-repo pattern, closing the ambiguity that let
  cross-project WOs get filed under `agent-projects/@-github/workspace/wo/`
  (D-029 root cause).
- **`rules/085-orchestration-topology.md`** §Manager Charter — added an
  explicit statement that the manager's own WOs never use the
  `<repo>/workspace/wo/` pattern with `@-github` as `<repo>`; clarified step 3
  of the End-to-End Workflow accordingly (D-029).
- **`templates/claude-code-hooks/workdir-guard.sh`** (and the deployed
  `~/.claude/hooks/workdir-guard.sh`) — added a PreToolUse guard that denies
  writing `wo-*.md` under `agent-projects/@-github/workspace/wo/` and states
  the correct `_memory/wo/` destination in the denial message (D-029
  mechanical enforcement). While adding it, found and fixed a pre-existing
  bug in the same script: bash 3.2 (macOS's system `/bin/bash`) corrupts a
  bare `$var` expansion when it is immediately followed by a multi-byte UTF-8
  character with no separator — every prior denial message's `«$target»`
  silently dropped the file path (replaced with U+FFFD) instead of showing
  it. Fixed by switching to the braced `${target}` form, which is unaffected.
- Moved the 4 misfiled WOs from `agent-projects/@-github/workspace/wo/` to
  `_memory/wo/` as `wo-manager-0010`..`0013`, and updated the references in
  `_memory/QUEUE.md`, `@-github/workspace/architect-memory.md`, and
  `@-github/workspace/SESSION.md` (D-029, vault-side — not part of this repo's
  git history).
- Regenerated `rules/DIGEST.md`.

## 2026-08-08 — enforce rule 075 identifiers & rule 075/076 renumbering

### Added

- **`templates/claude-code-hooks/enforce-identifiers.py`** — Stop hook that enforces rule 075 by blocking sessions if the assistant presents a bare numbered decision/action list (without stable ID patterns).
- Registered the new hook in `templates/claude-code-hooks/settings.snippet.json`.

### Changed

- **`rules/076-independent-review.md`** — Renumbered from 075 to 076 to resolve collision with `075-identifiers.md`.
- Updated references to `075-independent-review` across `AGENTS.md`, `CHANGELOG.md`, `070-work-orders.md`, and `085-orchestration-topology.md`.
- Regenerated `rules/DIGEST.md`.

## 2026-08-07 — fix: serialise the session-digest hook so one session end writes one digest

### Fixed

- **`templates/claude-code-hooks/session-narrative-end.py`** — SESSION.md was
  collecting byte-identical digests minutes apart under the same session id.
  The cause was a missing lock, not a missing id check: `SessionEnd` fires once
  per end reason, the `.sh` wrapper detaches each run with `nohup`, and the
  transcript offset is only advanced *after* the 1–3 minute model call — so two
  overlapping runs both read the same stale offset and both appended. An
  exclusive `flock` now spans read-offset → summarise → append → write-offset,
  which makes the second run re-read an advanced offset and exit at the
  existing "nothing meaningful since the last digest" check. Deduplicating on
  the session id remains wrong: one id legitimately spans many digests across
  `/clear` and resume.

---

## 2026-08-05 — feat: version orphan hooks, update install.sh, and add stepped checkpoint rule (WO-T-031 / T-032)

### Added

- **`templates/claude-code-hooks/`** — versioned 9 orphan hooks (`workdir-guard.sh`, `check-session-saved.sh`, `stop-session-save.sh`, `session-narrative-end.sh`, `session-narrative-end.py`, `block-ai-attribution.py`, `context-warn.py`, `herdr-agent-state.sh`, `context-checkpoint.py`).
- **`templates/claude-code-hooks/README.md`** — added hook inventory table covering all 13 hooks with event triggers, descriptions, and mandatory/optional classifications.
- **`templates/claude-code-hooks/settings.snippet.json`** — updated to include hook registrations for all 13 constitution hooks.
- **`rules/050-session-start.md`** — codified mandatory stepped context checkpoints (every 50k tokens & pre-commit) per owner decree 2026-08-04, and updated transcript stores table with `checkpoints/` location.

### Changed

- **`templates/claude-code-hooks/`** — updated `save-handoff.sh`, `save-summary.sh`, and `session-resume.sh` with latest local improvements, parameterized for zero hardcoded personal paths.
- **`install.sh`** — added `--dry-run` flag support, automatic hook installation into `~/.claude/hooks/` with `.bak-<date>` backups on file differences, and idempotent `settings.snippet.json` merge into `~/.claude/settings.json` with settings backups to `<vault>/_memory/backups/`.
- Regenerated `rules/DIGEST.md`.

---

## 2026-08-02 — docs: stable identifiers registry rule (075-identifiers.md)

### Added

- **`rules/075-identifiers.md`** — new rule establishing `_memory/REGISTRY-IDS.md` as the single source of truth for stable identifiers across tasks (`T-`), branches (`B-`), owner decisions (`D-`), and inbox notes (`N-`). Mandates permanent ID locking, 3-digit zero-padded numbers with 4-digit overflow above 900, forbidding ad-hoc per-message local numbering, and session-end registration.
- Broadcast notification notes added to all active project inboxes.

---

## 2026-07-29 — docs: ASCII path names, vault top level, two script defects

### Added

- **`rules/000-core.md` §Language Policy** — new subsection "Names are ASCII,
  content is not the same question". Every file and directory **name**, in any
  repo and in the vault (including `NOTE-`/`WO-`/`BRIEF-` artefacts), is
  English and ASCII-only; the file's content language is governed separately
  and is unchanged. Names are what tooling globs and what URLs encode; content
  is read by people (owner directive 2026-07-24, item 2).
- **`rules/035-data-vault.md` §Vault Top Level** — the first level of
  `agent-projects/` holds exactly one directory per repository plus `_memory`.
  The owner is not a repository, so the owner's mailbox is
  `_memory/inbox-owner/`. Any tool creating a vault directory must first prove
  the slug is a real project (a `REGISTRY.md` row, or a repo under the owner's
  repository directory); a missing registry means "unverified", not "empty"
  (owner directive 2026-07-24, item 7).
- **`templates/hooks/pre-commit` Rule 8** — blocks a newly added, copied or
  renamed path containing a non-ASCII byte. Runs on merges (a merge is how such
  a path enters unreviewed) but only on new paths, so it never fires on files
  that predate the rule.
- **`templates/claude-code-hooks/session-snapshot.sh`** — the live SessionEnd
  hook now has a reviewable copy in the repo, which it never had.

### Fixed

- **`bin/generate-digest.sh`** — each section's last line was glued onto the
  next `## From <file>.md` header, because `$(...)` strips the trailing newline
  the composition assumed was there. 11 of the 12 section headers in
  `rules/DIGEST.md` were consequently not headers at all — in the one file
  cheap models read instead of the full rules tree. Sections now terminate
  themselves; `rules/DIGEST.md` regenerated.
- **`session-snapshot.sh` vault write** — the hook ran `mkdir -p` on whatever
  cwd it saw, manufacturing top-level vault directories for benchmark runs and
  scratch clones. Now gated on `_memory/REGISTRY.md` or the owner's repository
  directory. The unconditional global snapshot file is untouched: nothing is
  lost, only fake vaults are not created. The registry match is anchored to the
  row's first table cell and is case-insensitive — the vault slug is lowercased
  while the registry keeps the repo's own casing (`ApplyForge`, `Arix`,
  `LinguaFlash`), so a case-sensitive match would silently miss real projects.

---

## 2026-07-29 — docs: document both transcript locations in rule 050

### Added

- **`rules/050-session-start.md`** — new non-negotiable section **Where Transcripts
  Live**. Agents were told to "start from the raw `.jsonl`" without ever being told
  that two separate stores exist, so the recovery path was ambiguous every time.
  The section names both exactly: the live store Claude Code writes continuously
  (`~/.claude/projects/<cwd-slug>/<session-uuid>.jsonl`, tool-controlled retention)
  and the vault backup our `save-handoff` hook writes on `PreCompact`/`SessionEnd`
  (`_memory/handoffs/<timestamp>_<event>_<sid8>.jsonl`, **last 40 kept**), plus how
  `<cwd-slug>` is derived and which store to open in which situation.

### Changed

- The Session Lifecycle section now cross-references the new section instead of
  mentioning the handoff path in passing.

---

## 2026-07-28 — fix: treat HTTP 429 as alive in link check

### Changed

- **`.github/mlc_config.json`** — `429` added to `aliveStatusCodes`. A rate-limit
  response proves the host is up; it says nothing about the link being dead.
  This replaces the per-host workaround with a general rule, so the next
  bot-blocking host does not turn `main` red again (owner ruling 2026-07-28).
- `retryOn429` set to `false`. With `429` counted as alive, retrying only made
  the job wait out `Retry-After` before reaching the same verdict — the
  link-check job had grown to 14–15 minutes.

### Removed

- `^https://fal.ai` from `ignorePatterns` — no longer needed, and an ignore
  entry also hides genuinely dead fal.ai links. Verified locally with
  `markdown-link-check`: `skills/fal-ai-media.md` (1/1) and
  `skills/ai-video-generation.md` (9/9) pass with the pattern gone.

---

## 2026-07-28 — docs: three-layer delegation, rule-change broadcast, agent-notes

Group B of the 2026-07-24 owner directives (`NOTE-2026-07-24-rule-batch-owner-directives.md`,
items 1, 3 and 6), WO-0013.

### Added

- **`rules/085-orchestration-topology.md` §Three-Layer Delegation** — the
  delegation chain approved by the owner on 2026-07-21 had remained a proposal
  in an inbox, which is why sessions kept bypassing it. Now a rule: architect →
  Sonnet dispatcher/reviewer → `$0` worker, with the layer boundaries stated as
  "must not" columns. Binding clauses: the default code channel is agy rather
  than flash; the worker stays warm and the **first** verify failure returns to
  the same worker session (the reviewer enters from the second); the
  architect's short final check is not removable; per-run usage goes to the
  manager. Exemptions written out — under ~40 lines, secrets/config wiring,
  design-critical logic, and constitution rule text stay with the architect.
- **`rules/095-rule-change-broadcast.md`** — new rule. Every merge touching
  `rules/` triggers a CHANGELOG entry, a broadcast note to every active
  architect's inbox, and an RAG re-index. States the underlying asymmetry: a
  new session reads the rules from disk and is current by construction, while
  an open session and the RAG index are not — the broadcast exists for those
  two. Ownership fixed: the merging architect sends and triggers, the ai-router
  architect owns the index, the manager audits weekly.
- **`rules/080-knowledge-capture.md` §3b** — teaching notes given to the owner
  in chat are also written to `~/Documents/agent-notes/`
  (`YYYY-MM-DD-topic.md`, English filename, author/repo/session header; the
  format itself lives in that folder's README).
- **`rules/076-independent-review.md` §The defect→prompt loop** — the
  delegating architect must ask whether its own WO made a reviewed defect
  likely, and fix the WO template/brief/routing table in the same session.
  Tone is fixed by owner ruling: better management, not catching the agent out.

### Changed

- **`rules/070-work-orders.md` §Routing companion rules** — new clause 5: this
  table picks the executor, rule 085 picks the chain.
- **`AGENTS.md`** — the on-demand rule list stopped at 070 and never mentioned
  075/076/080/085/090; extended, with 085 flagged as mandatory when delegating and
  095 as mandatory when merging a rule change.
- Regenerated `rules/DIGEST.md`.

---

## 2026-07-28 — fix: ignore fal.ai in link check

### Fixed

- **CI red on `main` since `76b14ed`** — the Check Internal Links job failed with
  `1 dead links found` on `https://fal.ai` and
  `https://fal.ai/models/fal-ai/pika/v2.2/text-to-video`. Both return **HTTP 429
  to any non-browser client** (verified from a normal desktop connection, not
  just the CI runner), so `retryOn429` cannot get past it. The URLs are live;
  the checker is being bot-blocked. Added `^https://fal.ai` to
  `.github/mlc_config.json` `ignorePatterns`, same treatment as `exa.ai`
  (`dd14000`).

---

## 2026-07-28 — docs: architect memory, session recovery, inbox lifecycle

### Added

- **`rules/050-session-start.md` §Architect Memory** — new non-negotiable
  section. `<vault>/workspace/architect-memory.md` is now part of the
  end-of-task pipeline (also added to §Task Execution Pipeline step 3 and to the
  closeout agent's write list). Defines what belongs in it (decisions and their
  reasons, gates established, open-WO status, "where I stopped") versus what
  belongs in `SESSION.md` (the chronological log), and fixes the scope: it
  exists for a **fast cold restart**, not to simulate an always-live session —
  cross-day warmth is explicitly not a goal. The `Stop` hook
  `check-session-saved.sh` is named as the backstop, not the obligation.

### Changed

- **`rules/050-session-start.md` §Session Lifecycle** — the raw
  `_memory/handoffs/*.jsonl` backups were mentioned only as a safety net; the
  **recovery direction** is now explicit: an agent reconstructing a session
  starts from the newest raw `.jsonl` and writes the curated result into that
  project's `SESSION.md`. Raw is the source, `SESSION.md` is the product.
- **`rules/050-session-start.md` §Rule step 2** — inbox lifecycle: a triaged
  note is **moved** to `<vault>/workspace/inbox/done/`, never deleted, so that
  whatever remains in `inbox/` is by definition open work.
- **`rules/035-data-vault.md`** — vault trees now show `architect-memory.md`,
  `workspace/inbox/`, `workspace/inbox/done/`, and `_memory/handoffs/`, matching
  the paths the rules above depend on.
- Regenerated `rules/DIGEST.md`.

---

## 2026-07-28 — fix: remove duplicate standalone rule 065

### Removed

- **`rules/065-executor-routing.md`** — deleted. Its executor-routing content was
  already folded into `rules/070-work-orders.md` §Executor Routing (commit
  `d34c87b`, English, refreshed to the `$0`-first ladder). The standalone file
  was accidentally re-introduced when `feat/executor-routing-rule` was merged
  (`76b14ed`) after the fold, leaving a Persian-language duplicate (also a
  root-language-policy violation). 070's section is a superset; nothing lost.
  Regenerated `rules/DIGEST.md`.

---

## 2026-07-27 — docs: add rule 090 written request protocol

### Added

- `rules/090-written-requests.md` — new rule: any complex or lengthy request for
  owner approval is written in full to a file in `<vault>/workspace/inbox/` (or
  the WO file), while the chat carries only a one-line title plus the absolute
  path. `send_to_owner` is used where the harness provides it, with an explicit
  fallback where it does not. Copy-pasteable command blocks are exempt and stay
  in the chat in full (rule 000 §Commands, rule 040 §Review).

### Changed

- `rules/050-session-start.md` — mailbox step upgraded from "announce" to
  **triage**: every unread inbox item must be answered, turned into a WO, or
  closed with a written verdict. Closes the gap where announced-but-unanswered
  notes piled up.

---

## 2026-07-27 — feat: add hash-based rules attestation

### Added

- `bin/ack-rules.sh` — prints `rules/DIGEST.md` to stdout (so the rules enter the
  agent's context) and writes a gitignored `.rules-ack` holding the digest hash.
  The repo root is resolved from the script's own location, so it behaves
  identically when invoked from any working directory.
- `templates/hooks/pre-commit` — new **Rule 7**: blocks a commit when `.rules-ack`
  is missing or its hash does not match the current digest. Hash-based only (a new
  branch needs no fresh ack), skipped on merge commits, and a silent no-op wherever
  `bin/ack-rules.sh` is not installed.
- `templates/gitignore.template` — `.rules-ack` in the personal/local block.
- `rules/045-single-source-docs.md` — `**Rules acknowledgment:**` paragraph in
  `## Digest Mechanism` documenting the attestation layer and its limits.
- `README.md` — `### Short-Form Digest` now documents the attestation step.

### Notes

- The hook ships only through the sanctioned install path (`templates/hooks/`);
  no executor copies it into `.git/hooks` by hand.
- This layer removes the *incentive* to skip the rules, not the capability — the
  hard guarantee remains the CI mirror and `bin/review-gate.sh`.

---

## 2026-07-27 — docs: fold rule 065 executor routing into 070

### Added

- `rules/070-work-orders.md` — new `## Executor Routing (which agent gets which work)`
  section plus `### Routing companion rules`, folding the content of the unmerged
  rule-065 draft (`feat/executor-routing-rule` @ `99d2a3f`) into 070. No clause was
  dropped: the table is refreshed to the `$0`-first ladder (owner ruling 2026-07-13),
  internet/fact checks route through `delegate_research`, and the two review-pass
  clauses now cross-reference rule 076 and `## Post-Execution Review Gate` instead of
  restating them.

### Changed

- `rules/070-work-orders.md` — `## Mandatory Header` item 1 now cross-references
  `§Executor Routing` for which class of work goes to which executor.

---

## 2026-07-24 — docs: codify 3 residual inbox rulings (session.md gate, DRAFT scrutiny, written-request proposal)

### Added

- `rules/076-independent-review.md` — added `## DRAFT Rule Scrutiny` clause requiring architect scrutiny against existing rules before promotion.

### Changed

- `rules/050-session-start.md` — updated the `SESSION.md` gate from "session end" to "Ready to test" and "task done".
- `rules/040-git.md` — added sub-bullet to git step 2 requiring `SESSION.md` update before handing the command block.
- `rules/040-git.md` — Review step 2, test-command bullet: the executor must have run each test command itself (from a fresh CWD) to a clean result before handing it over, and must pass CWD-resolved configs (e.g. `markdownlint --config <abs>`) explicitly.

---

## 2026-07-21 — fix: stop link check failing on exa.ai rate-limit (429)

### Fixed

- **`.github/mlc_config.json`** — added `^https://exa.ai` to `ignorePatterns`.
  The link checker's CI IP is rate-limited by exa.ai (HTTP 429) even after the
  configured `retryOn429`/`retryCount: 5`, producing a false "dead link" and a
  red `Check Internal Links` job. The URL is live; this matches how other
  bot-blocking / rate-limiting hosts (`linkedin.com`, `npmjs.com`, `rentry.co`,
  `x402.org`) are already handled.

---

## 2026-07-21 — docs: reconcile manager governance topology into main

### Added

- **`rules/085-orchestration-topology.md`** — forward-ported five governance
  sections that were stranded on the diverged branch
  `docs/manager-governance-2026-07-19` and absent from `main`: `## Message
  addresses`, `## Manager Charter: The Queue`, `## End-to-End Management
  Workflow`, `## No Submodules & Knowledge Service`, `## No Unauthorized Folder
  Creation`. The superseded `## Four corrections (owner, 2026-07-19)` section was
  replaced (nothing lost: corrections #1/#2/#4 are the "Metadata only" /
  "Not a hard bottleneck" / "Lightweight" bullets; #3's "max 2 review rounds"
  bound is preserved verbatim in the new e2e-workflow step 6). Regenerated
  `rules/DIGEST.md`.

---

## 2026-07-20 — docs: relocate Persian docs to docs/fa/, fix and wire session rotation

### Changed

- **`README.fa.md`, `AGENTIC-CODING-SETUP.fa.md`, `docs/INFORMATION-ARCHITECTURE.fa.md`
  moved to `docs/fa/`** — enforces the root-clean Persian-docs rule (rule 000
  §Language Policy, already in force since 2026-07-15) that this repo itself
  was violating. Every cross-reference repointed both directions, including
  the pre-existing `fa/` localization tree and the English `README.md` /
  `docs/INFORMATION-ARCHITECTURE.md`. English `README.md` keeps its one-line
  «فارسی» pointer, now targeting `docs/fa/README.fa.md`. `.agent/`
  cross-references still point to English files only.
- **`workflows/documentation.md` §B** — codified: "`*.fa.md` lives under
  `docs/fa/`, never at repo root."

### Fixed

- **`bin/rotate-sessions.sh`** — was an empty stub (header comment only, no
  logic), so `--dry-run --keep 4` on a real multi-session `SESSION.md`
  silently printed nothing and exited 0. Rewritten: session boundaries are
  any `##` heading (not just the literal `## Session digest —` prefix most
  real `SESSION.md` files never use), sessions are ranked by parsed date
  (robust to files that are not strictly append-only), archiving is
  idempotent by construction (an archived session becomes a single pointer
  line, never a heading, so it can't be re-selected), and the default keep
  is now N=4 (owner decision, was N=2). Wired into rule 050's closeout-agent
  architecture as the final prune step, after the digest write.
- **`.rules-ack`** — gitignored (local attestation artifact) instead of
  being left untracked with no policy.

---

## 2026-07-20 — docs: add rule 080 knowledge capture

### Added

- **`rules/080-knowledge-capture.md`** — mandates capturing transferable
  judgment (a menu of approaches with trade-offs + the recommended default for
  our project profile) into reusable skills or docs before SessionEnd, with a
  fail-closed `knowledge-capture:` digest field required for MODERATE/CRITICAL
  sessions. Defines the *how/when/where*; complements rule 000
  §"No Knowledge Lost".

## 2026-07-19 — docs: codify manager governance, closeout, and review rules

### Added

- Rule 085: Orchestration topology (Manager / Architect / Worker) codified from draft.
- Rule 000: "No Knowledge Lost" section added, mandating knowledge extraction before archival.

### Changed

- Rule 050: Upgraded closeout-agent draft to rule with a hybrid timing approach (main path on SessionEnd, fallback on SessionStart).
- Rule 070: Fixed markdownlint MD013 and MD025 errors.
- Rule 076: Changed reviewer ladder to be capability-based instead of cost-based, prioritizing Gemini 3.1 Pro as MODERATE. Rejected the Headless Architect Review draft as it contradicts the core principle of cheap reviews.
- Reconciled conflicting WO numbering and emptied quarantine.

### Fixed

- `bin/generate-digest.sh` resolved the repo root from the **caller's cwd**
  (`git rev-parse --show-toplevel`), so running it from inside any other
  repo checked that repo's nonexistent `rules/DIGEST.md` and failed. It now
  resolves from the script's own location — runnable from any directory,
  as rule 000 demands of every handed command. (Found live: owner ran the
  handed test block from the Arix repo.)

## 2026-07-16 — rule 076: independent review & repair

### Added

- **`rules/076-independent-review.md`** — no agent approves its own work
  (recursively: a reviewer's repairs need a third-party verifier); reviewer
  ladder proportional to task difficulty; review-and-repair as the default
  economical pipeline (reviewer amends fixes on the branch, mechanical gate
  re-runs, architect signs off cheaply without re-reading verified diffs);
  DoD is unmet without a named reviewer verdict. Evidence base: Arix Sense
  wo-sense-0004/0005 pilot (13 blocking defects behind a green test suite).

### Changed

- `rules/070-work-orders.md` §Post-Execution Review Gate — reviewer is
  never the author; cross-reference to rule 076; verdict must name the
  reviewing agent.

## 2026-07-15 — rule corrections: docs/ARCHITECTURE.md, Persian-in-docs/fa, command block, router door

### Changed

- **Single technical doc name standardised to `docs/ARCHITECTURE.md`** (English)
  across `workflows/documentation.md`, `rules/045`, `rules/040` docs checklist,
  and the pre-commit reminder — replacing the `TECHNICAL.md` naming introduced
  on 2026-07-13. No `TECHNICAL.md`/`DESIGN.md` variants; repos rename in their
  next WO.
- `rules/000-core.md §Language Policy` — Persian docs live ONLY under
  `docs/fa/` (sub-folders allowed there); no Persian file at the repo root, not
  even `README.fa.md` (→ `docs/fa/README.md`). Root stays clean; the one root
  exception is a single Persian link word inside the English `README.md`.
- `rules/040-git.md §Review` — at "Ready to test" the executor now hands the
  full command block: (1) cwd-independent test command(s) + expected result,
  (2) merge + branch-delete, (3) push — so the owner never round-trips through
  an architect just to get commands. Agent still never pushes.

### Added

- `rules/000-core.md §Worker Delegation` — route all worker-model calls through
  the ai-router door (`delegate_worker`/`delegate_agent`), never a direct
  worker CLI; call it yourself rather than relaying via the owner.

### Fixed

- `CHANGELOG.md` trailing blank lines (markdownlint MD012 was failing CI on main).

## 2026-07-13 — session hygiene, retroactive scan, TECHNICAL hook

### Added

- `bin/validate-wo.sh` — pure-bash script that mechanically validates a work order file against rule 070 (mandatory sections, executor specification, test blocks) and rule 000 (no relative paths or `&&` chains in test commands) before execution.
- `rules/050-session-start.md §Session Lifecycle & Context Hygiene` — codifies
  the session policy: never `/clear` mid-task; externalise state to
  `SESSION.md`/`TODO.md`/memory then clear (raw jsonl backup is automatic, the
  curated `SESSION.md` is the agent's job); architect = one task/session, never
  a fat >150k context; worker = `/clear` freely.
- `rules/040-git.md §Retroactive (Full-Tree) Security Scan` — the per-commit
  scan only sees added lines, so pre-existing leaks are invisible; a full-tree
  scan (`bin/security-audit.sh`) must run before every merge to `main` and
  periodically.

### Changed

- `templates/hooks/pre-commit` Rule 2 reminder now names `TECHNICAL.md`, so
  agents are prompted to update it alongside README.

## 2026-07-13 — generic CLAUDE.md rule + TECHNICAL.md in docs checklist

### Added

- `templates/CLAUDE.md` — the canonical generic agent bootloader. Every repo's
  committed `CLAUDE.md` must be byte-identical to it: a thin, English,
  security-vetted router to `rules/DIGEST.md` → `AGENTS.md` → `rules/`, with
  zero project/personal/session data.
- `rules/035-data-vault.md §Agent-Config Files Must Be Generic` — a committed
  `CLAUDE.md` (and every harness bootloader) is public and must be generic;
  project-specific guidance moves to gitignored `CLAUDE.local.md` (may symlink
  to `<vault>/workspace/`). Mechanical enforcement via pre-commit hash check +
  PII scan; leaked history must be scrubbed and force-pushed.

### Changed

- `rules/040-git.md` — the before-commit docs checklist now names `TECHNICAL.md`
  alongside `README.md`, so agents stop forgetting to update it before merge.

## 2026-07-12 — rule 070: work order standard

### Added

- `rules/070-work-orders.md` — mandatory WO structure: named **Executor**
  model (cheapest-first ladder, `Why premium:` justification required for
  premium models), explicit base-rule references + read-before-coding order,
  script-first bodies, absolute-path Definition-of-Done commands with
  expected results, architect **handoff protocol** (every architect turn ends
  with the paste-ready next command — round-trips to a premium model re-send
  full context), and a **post-execution review gate** (mechanical
  `review-gate.sh` checks + reviewer verdict recorded in the WO) before any
  merge.
- `AGENTS.md` — WO section now points to rule 070; 070 added to the
  on-demand reading list.

## 2026-07-11/12 — auto-generated rules digest (wo-constitution-0002 phase 1)

### Added

- `rules/DIGEST.md` — auto-generated digest of every non-negotiable section
  in `rules/*.md`. Every bootloader (`AGENTS.md`, `GEMINI.md`, `GROK.md`,
  `QWEN.md`, `MINIMAX.md`, `.cursorrules`, `.windsurfrules`, `.clinerules`,
  `.github/copilot-instructions.md`) directs the agent to read
  `rules/DIGEST.md` FIRST before the full rules — cheap models can actually
  finish reading it.
- `bin/generate-digest.sh` — extracts the marked non-negotiable sections from
  `rules/*.md` (HTML-comment markers `<!-- digest:start --> ... <!-- digest:end -->`,
  see `rules/045 §Digest Mechanism`) and produces `rules/DIGEST.md`. Flags:
  `--check` exits 1 if the committed digest is stale; `--print` writes to stdout.
- `rules/045-single-source-docs.md §Digest Mechanism` — documents the marker
  convention and the freshness signal (SHA-256 of `rules/*.md` appended as
  `<!-- digest-hash: ... -->`).
- CI: `.github/workflows/validate.yml` — new `digest-freshness` job runs
  `bin/generate-digest.sh --check` on every push/PR; fails if the committed
  digest does not match `rules/*.md`. This is the cross-check that survives
  `--no-verify` (Phase 5 will mirror the rest of the local hooks here).

### Changed

- `rules/000-core.md`, `rules/035-data-vault.md`, `rules/036-skill-versioning.md`,
  `rules/040-git.md`, `rules/045-single-source-docs.md`,
  `rules/050-session-start.md`, `rules/070-work-orders.md` — wrapped
  every non-negotiable (or "Mandatory") section with
  `<!-- digest:start/end -->` markers. Markers are annotation only — the
  full original text of each section is preserved unchanged. Digest size is
  not capped; it grows with the rules.
- All bootloaders — added the "Read `rules/DIGEST.md` first" line before the
  AGENTS.md redirect.

### Reverted (after owner review)

- 2026-07-12 amendment (this commit): the initial 2026-07-11 phase-1 commit
  had compressed rules text before adding markers, dropping prose and
  examples. Owner rejected that compression — markers must wrap full text.
  This amend restores every rule file from `main` and re-adds the markers
  as pure annotations (`git diff main -- rules/` shows additions only,
  zero deletions).

## 2026-07-11 — language policy: English-only repo content

### Added

- `rules/000-core.md` §Language Policy — all repository content is English
  only, in every project. Translations live exclusively under `docs/fa/` (or a
  legacy root `fa/`) and in `*.fa.md` files; the only exception outside those
  paths is the single linking word in `README.md` pointing to the Persian
  docs. Mechanical enforcement (pre-commit + CI scan for Arabic-script
  characters outside allowed paths) ships separately.
- `AGENTS.md` — English-only added to the Non-Negotiables summary.

## 2026-07-09 — universal agent bootloaders

### Added

- Thin bootloader files for every major non-Claude harness — `GEMINI.md`,
  `GROK.md`, `QWEN.md`, `MINIMAX.md`, `.cursorrules`, `.windsurfrules`,
  `.github/copilot-instructions.md`. Each contains no rules, only a mandatory
  redirect to `AGENTS.md` → `rules/` (single source of truth, rule 045).

### Changed

- `AGENTS.md` promoted to the canonical agent entry point: mandatory reading
  list (`000-core`, `global`, `040-git` + on-demand rules), the non-negotiables
  summary, and explicit obligations for architects/planners writing work
  orders (WOs must cite the rules they were written against).
- `.clinerules` rewritten in English (repo content is English-only;
  translations live under `fa/`) and now routes through `AGENTS.md` like the
  other bootloaders.

## 2026-07-03 — git hooks: merge gate, deletion fix, rule-036 enforcement

### Added

- `templates/hooks/pre-merge-commit` — git never runs pre-commit on automatic
  merge commits, so blocked personal files and secrets could enter main via a
  merge. The new hook execs the pre-commit gate with `CONSTITUTION_MERGE_GATE=1`;
  on merges (also detected via `MERGE_HEAD` for conflicted merges finished with
  `git commit`) Rule 1 (branch protection) and Rule 2 (docs checklist) are
  skipped — merging an approved branch into main is the sanctioned protocol
  step — while the privacy gates still scan the incoming changes.
- pre-commit Rule 5 — skill versioning (`rules/036-skill-versioning.md`) is now
  actually enforced: a staged `skills/**.md` file without `version:`/`updated:`
  frontmatter, or a modified skill whose `version:` is unchanged from HEAD,
  blocks the commit. The untracked-throwaway reminder is now Rule 6.

### Fixed

- pre-commit Rule 3 now checks only Added/Copied/Modified/Renamed files:
  deleting a tracked personal file (`git rm TODO.md`) is the rule-035
  remediation for a past leak and is no longer blocked.

## 2026-07-02 — pre-commit: PII scan operates on clean added lines

- The staged-diff PII scan now strips the leading `+` diff marker before any
  pattern matching. Fixes a false positive where decorators at added-line
  starts (`@pytest.fixture`, `@app.route`) were flagged as email addresses
  (the marker was being consumed as the email local-part). Real emails in
  added code are still caught.

## [Unreleased] - 2026-08-24

### Added

- `bin/run-capped` — universal launcher that runs ANY command under a hard memory
  ceiling and kills the process tree before the machine swaps to death. Two
  triggers: process-tree RSS over `--limit-gb`, or system free memory under
  `--floor-gb` (catches Metal/MPS allocations that RSS under-reports). Symlinked
  into `~/.local/bin`. Exit 137 = the guard killed the run.
- `skills/opensource-tts`: mandatory memory-cap section for every audio-generation
  script (8–12 GB budget, `run-capped` outside + engine knob and watchdog inside).
  macOS does not enforce `RLIMIT_AS`, so `ulimit -v` is not a cap. Documents the
  dtype trap: a checkpoint stored in 16-bit loaded as `torch.float32` doubles to
  15.1 GB for a 3.8B model and freezes a 16 GB Mac — upstream example scripts still
  ship `float32 if device != "cuda"` on the stale assumption that MPS lacks bf16.
- `skills/opensource-tts`: measured RTF matrix (Mac M-series vs Colab T4), license
  matrix, queue of commercially-usable engines to benchmark next (Zonos,
  CosyVoice 2, OpenVoice v2) and the numbers-reading test dimension.

### Fixed

- `bin/run-capped`: measure the **physical footprint** of the child tree, not RSS.
  RSS misses mmap'd weight files and Metal/MPS buffers — a run really holding 8 GB
  reported 0.6 GB of RSS and sailed past the cap. Also replaced the free-memory floor
  (now opt-in, default off — free pages on macOS are mostly evictable file cache, so
  it false-triggered while merely reading a model off disk) with the kernel's own
  verdict, `kern.memorystatus_vm_pressure_level`, requiring ~2 s of sustained critical
  pressure before killing.
- `bin/run-capped`: no longer sets `PYTORCH_MPS_HIGH_WATERMARK_RATIO` behind the
  caller's back. torch rejects a low watermark above the high one, so setting only the
  high ratio made every torch-MPS run die with `invalid low watermark ratio 1.4`. The
  ratio is now opt-in via `--mps-ratio`, which sets both watermarks consistently.
- CI (`Lint Markdown`): the constraints banner in `skills/opensource-tts` used
  indented continuation lines inside a blockquote, which trips MD027
  (no-multiple-space-blockquote) and turned `main` red on push. Rewritten as flat
  blockquote lines. Verified with the exact CI command locally before commit.
- `skills/opensource-tts`: Piper row no longer claims "no Persian" (community
  Mana-Persian-Piper voice exists), and the file now states up front that
  `edge-tts` must not be recommended.

---

## [Unreleased] - 2026-06-30

### Added

- `templates/.clinerules` — generic Cline source-of-truth pointer, seeded per repo by
  `install.sh` so Cline in every project reads the central TODO + vault + git rules.

### Fixed

- `skills/ai-router`: `import anthropic` is now optional (lazy import + guard in
  `ClaudeClient`). Grunt-work providers use `OpenAICompatibleClient` (httpx only), so a
  subscription-only setup with no Anthropic API key can run the router. Documented in
  the router README.
- `skills/ai-router/config_example.py`: corrected DeepSeek model IDs to the v4 names
  (`deepseek-v4-flash` / `deepseek-v4-pro`) and Sonnet 4.6 pricing.

- `skills/ai-router`: `RoutingConfig.roles` dict — maps role names ("planning", "acting"
  or any custom key) to ordered `ModelType` tuples; `generate(role=...)` activates
  role-based model selection (tried before complexity routing, circuit-open models
  skipped, complexity routing is the final fallback). Fallback chain honours the role
  order. Skill version bumped 1.2.0 → 1.3.0.
- `skills/ai-router`: `OpenAICompatibleClient` — generic httpx client for any
  `POST /chat/completions` provider (Grok, OpenAI, MiniMax, future providers).
  Added `ModelType.GROK` (`grok-3`, VERIFY at docs.x.ai) and `ModelType.OPENAI`
  (`gpt-4.1`, VERIFY at platform.openai.com). `_initialize_clients` wires these to
  the new client. Skill version bumped 1.3.0 → 1.4.0.
- `skills/ai-router/configure.py` — interactive wizard: asks planning/acting model
  priorities, writes `~/.config/ai-router/roles.yaml` (overridable via
  `AIROUTER_ROLES_FILE`), and prints a Cline settings snippet (Plan = subscription
  CLI, Act = proxy `http://localhost:8787/v1`). Separate from install.sh (zero-touch
  unchanged). Skill version bumped 1.4.0 → 1.5.0.

- `rules/035-data-vault.md`: added **Layered Secrets Model** section documenting
  the two-layer `_shared/secrets/.env` + `<project>/secrets/.env` resolution
  order, the multiple-Telegram-bots pattern (separate project vaults), and a
  Python `load_secrets()` reference snippet.
- `AGENTIC-CODING-SETUP.md`: updated stale model IDs and names to current values —
  `claude-opus-4-8` ($5/$25), `claude-sonnet-4-6` ($3/$15), `claude-haiku-4-5`
  ($1/$5); `MiniMax M3` / `MiniMax-M3`; removed stale date-stamped Claude ID
  (`claude-sonnet-4-5-20251001`); added deprecation notes for `deepseek-chat`
  (deprecates 2026-07-24); updated `last_updated` to 2026-06-30. Benchmark
  scores for models other than Claude kept as-is (uncertain); OpenRouter slugs
  for MiniMax/Grok flagged with VERIFY comments.

### Fixed

- `templates/hooks/pre-commit`:
  - Rule 2: deletion-only commits no longer require a documentation update.
    The `all_staged` variable (all diff-filter modes) is now computed alongside
    `staged` (ACMR only); if `staged` is empty but `all_staged` is non-empty, the
    docs check is explicitly skipped. This makes the intent clear rather than
    relying on an implicit empty-string exit.
  - Rule 3: added `CLAUDE.md` to the personal-files blocklist (project-level
    CLAUDE.md files may contain personal configuration; use `--no-verify` to
    commit the shared template version intentionally). Rule 3 now iterates over
    `all_staged` (not `staged`) so it also catches personal files in
    deletion-only commits.
  - Added a comment block noting that merge commits bypass pre-commit and
    recommending CI-level secret-scan and branch-protection checks as the
    server-side gate.

## [Unreleased] - 2026-06-09

### Fixed

- CI `Validate Repository`: ignore `id.atlassian.com` in the markdown link-check config — it returns HTTP 202 to the bot checker (handled like the other bot-blocked domains already in the ignore list).

### Added

- `bin/open-branches.sh` + a session-start step — report unmerged / stale git branches (current repo with `--here`, or every repo under `~/@-github`) so half-done branches are not forgotten.
- `templates/hooks/pre-commit` — canonical git pre-commit gate enforcing two
  non-negotiable rules deterministically: no direct commits to `main`/`master`,
  and the Pre-Commit Docs Checklist (code changes must touch a doc; minor
  follow-ups must be `--amend`ed). Bash 3.2 compatible. Installed by
  `amir init-project` into every new project. Bypass: `git commit --no-verify`.
- `workflows/first-session.md` — mandatory onboarding workflow to fill
  `CLAUDE.md`/`README.md`/`.env.example` and verify the skeleton before feature
  work; listed in README.
- `workflows/propagate-constitution.md` — workflow for rolling constitution
  updates (rules/skills/hook) out to every consuming project via
  `amir update-projects`; listed in README.
- `bin/mcp-server/server_http.py` — HTTP server with SSE + Streamable HTTP transports (localhost:8765)
- `bin/mcp-server/com.agent-constitution.mcp.plist` — launchd service for auto-start on login
- `/health` endpoint for status checks
- Full IDE setup docs: Cursor, VS Code, Antigravity IDE, JetBrains, Gemini CLI

### Changed

- `templates/gitignore.template` — replaced the 410-line generic toptal dump
  with a curated 2026 Python/uv ignore. Removes the `[Ll]ib`/`[Bb]in`/`scripts`/
  `include` patterns that silently hid source directories, drops the leftover
  `Roadmap/`, adds `.storage/`, and keeps full macOS/Linux/Windows sections.
- `workflows/init-project.md` — rewritten to match the submodule-based flow
  (was pointing at the retired `bin/scaffold.sh` and `.txt` prompt templates):
  src-layout, `.gitkeep`, storage policy, `uv init`, mandatory first session.

### Fixed

- CI `Check Internal Links` — repaired the long-standing red build:
  - 75 `skills/*.md` files used `](../../README.md)` (one level too deep) → `](../README.md)`.
  - ~115 links to bundled reference files not shipped in this repo (e.g. Angular/
    VideoDB/Remotion `references/*.md`, `reference/*.md`, `rules/*.md`) were
    unlinked to inline code, preserving the text without a dead link.
  - `.github/mlc_config.json` now ignores CI-flaky/external domains (w3.org,
    developer.android.com, npmjs.com, doi.org, patentsview.org, github.com/apps).
- `AGENTS.md` stale skill count updated from 77 to 343

### Fixed

- MCP server now negotiates protocol version (`2025-11-25` and `2024-11-05` supported)
- `prompts/list` returns empty list instead of error
- `resources/list` no longer sends 48KB payload on connect (skills moved to tools)

### Added

- `list_skills` tool — lists all 343 skills so Claude can discover them proactively
- `get_skill` tool — reads any skill by name without requiring the caller to know the resource URI

---

## [1.0.0] - 2026-02-07

### 🎉 Initial Release

#### Added

- **58 Technical Skills** covering:
  - Python, JS/TS, Swift, Kotlin development
  - AI/ML workflows (LLM, RAG, Reinforcement Learning)
  - Data Science pipelines (Polars, DuckDB, Pandas)
  - Creative automation (Manim, Blender, DaVinci Resolve)
  - DevOps & Infrastructure (Kubernetes, Docker, GitHub Actions)
  - Web3 & Blockchain (Solidity, Foundry)

- **6 Workflows** for:
  - Project initialization
  - Documentation standards
  - AI optimization
  - Quality assurance
  - Communication protocols
  - Social media showcase

- **6 Prompt Templates** for:
  - Technical documentation
  - LinkedIn launches
  - Project logos
  - README generation

- **Global Rules** (`.cursor/rules/global.mdc.md`)
- **Scaffolder Script** (`bin/scaffold.sh`) for project initialization
- **Unified Navigation** with "Back to README" links across all files
- **Persian README** (`README.fa.md`) for Farsi-speaking users
- **CI/CD Pipeline** for link validation

#### Changed

- Migrated from root-level files to `.cursor/` directory structure
- Converted all prompts from `.txt` to `.md` format
- Standardized skill files to Anthropic's format

---

## [1.1.0] - 2026-02-14

### Added

- **Subtitle Generator Skill** (`.cursor/skills/subtitle-generator.md`): Professional Persian subtitle pipeline (Whisper, FFmpeg, Manim).
- **Supporting Scripts** for Subtitle Generator:
  - `split_sentences.py`: Optimized Persian sentence splitting.
  - `apply_subtitle.py`: Whisper JSON to stylized ASS converter.

### Changed

- **Manim Animation Skill**: Integrated Section 19 with Persian/Emoji typography protocols and renderer warmup techniques.

---

## [Unreleased]

### Planned

- MCP Server integration
- VS Code extension
- Raycast scripts

---

[Back to README](README.md)
