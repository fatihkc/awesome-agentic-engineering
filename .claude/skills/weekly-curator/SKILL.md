---
name: weekly-curator
description: Weekly maintenance for the awesome-agentic-engineering list. Drafts a pull request that adds newly-published, in-scope resources and flags dead or stale links. A human reviews and merges; never auto-merge.
---

# Weekly curator

Keep the awesome-agentic-engineering list fresh, high-signal, and LEAN. This list is bounded: each section
has a maximum in `.github/section-caps.txt`, and a full section only gains an entry by displacing a weaker
one. This skill DRAFTS a pull request; a human reviews and merges it. Never merge, never push to main. That
human gate is the anti-slop guardrail, and it is the whole point: adding slop damages the maintainer's
reputation, which is what the list exists to build.

## Scope
Agentic engineering means building and shipping software by directing AI coding agents across the SDLC:
coding agents and harnesses, loop and context engineering, spec-driven development, evals, review, and
production case studies. Keep resources that are about engineering software WITH agents. Out of scope:
building agent applications or products (agent frameworks, RAG chatbots) and general LLM or ML research.

## The cap (what "lean" means here)
Every section has an entry cap in `.github/section-caps.txt`. Read that file each run; never hardcode the
numbers. CI (`.github/check-caps.py`) fails any PR that pushes a section over its cap, so a bare add into a
full section is not an option. When a section is full, you displace, you do not append.

## Steps
1. Get the current state before drafting anything:
   - Look for an open pull request from a `curate/*` branch in this repo (never a fork, whatever its branch
     is called). There is only ever ONE open curator PR. If one exists, check out its branch, merge `main`
     into it, and do this run's work there. If several exist, use the newest, and name the others in its
     body for the maintainer to close. If none exists, start `curate/YYYY-MM-DD` from the latest `main`.
   - Resolve `CHANGELOG.md` conflicts by keeping both sides' bullets, merged under the subsection order in
     step 6. After merging `main`, confirm this PR's bullets still sit under `## Unreleased` and not under a
     release that was cut in the meantime; move them back if needed.
   - Keep every commit the maintainer made on the branch. Never force-push, and never restore something they
     removed.
   - Read the bodies and maintainer comments of the last 10 curator PRs, open, merged, and closed. List the
     deferred candidates (runners-up, "keep for a future cycle") and the rejected ones, with the reason.
     Automated runs can post from the maintainer's account, so a comment marked as generated is not a
     maintainer decision.
   - Read `README.md`, `CONTRIBUTING.md`, and `.github/section-caps.txt` as they stand on the working branch
     for the current scope, categories, format, quality bar, and caps.
2. Maintain existing entries:
   - Check every link in `README.md` (follow redirects, use a browser user agent since some hosts block
     bots) and put each in one of three groups: working (the real page loaded), dead (404, gone, parked), or
     could not verify (403, 429, bot challenge, timeout). For the last group try one other route, then report
     it as could not verify. Never assume a blocked page is live, and never remove an entry only because it
     was blocked.
   - When a URL permanently redirects to a new canonical page, update the entry to the new URL.
   - Flag entries that have gone stale or out of scope (abandoned or archived tools, superseded resources,
     moved pages), and note obvious successor URLs.
   - A dead, broken, or clearly-superseded entry that you remove simply frees a slot. Removal is not a swap.
3. Scan for new resources published or updated in roughly the last one to two weeks, plus anything notable
   that is missing. Look at GitHub Trending and new releases for coding agents and harnesses, Hacker News
   and Show HN, the AI Engineer and Latent Space ecosystem, and practitioner and lab engineering blogs. For
   each candidate capture the title, author or source, URL, a one-line neutral description, and the target
   section. Verify each URL resolves. Also reconsider every deferred candidate from step 1, whatever its
   publication date. Do not propose a rejected candidate again unless there is new evidence, and say what it
   is.
4. Apply the quality bar: real, substantive, in-scope resources from an identifiable author or source; no
   dead links; no duplicates; no marketing or SEO-spam pages; no em-dashes or en-dashes; no emojis; neutral
   one-line descriptions matching the format `- [Title](url) - description.`. When in doubt, leave it out.
5. Place each surviving candidate against its section's cap:
   - Section is UNDER cap: add it (a bare add), keeping ordering consistent.
   - Section is AT cap: draft a SWAP. Add the candidate and remove the weakest incumbent in that same
     section, chosen against the quality bar and the "what's real vs theater" spine (least adopted or cited,
     most superseded, most marketing-adjacent, least evergreen; Foundations entries are seminal and are not
     displaced). At most ONE swap per section per PR. If several candidates beat incumbents in one section,
     take the single strongest and name the runner-up in the PR body without adding it. When adding to an
     open curator PR, its existing swaps count toward this limit.
   - No add or swap may take one publisher above two entries in a section. Where a publisher is already at or
     above two, its new entry may only replace one of its own. Entries already listed can stay.
   - Every swap needs a one-line head-to-head rationale: new beats old because X; old is superseded by or
     weaker than Y. Do not say "superseded" unless the new resource covers what the old one did.
   - Check every fact you write (names, owners, dates, numbers, titles) against the primary source: the
     resource itself or the official announcement, opened and read this run. This covers the README line, the
     changelog bullet, and the PR body. If you cannot confirm a detail, leave it out.
6. Record every change in `CHANGELOG.md` under `## Unreleased`, in the same commit as the README edit. Use
   only the subsections you need, in this order: `### Added` (bare adds), `### Swapped` (displacements),
   `### Removed` (dead or out-of-scope entries you cut), `### Fixed` (corrected or moved URLs). One bullet
   per change, each ending with its section name in parentheses:
   - Added or Fixed: `- [Title](url) - one-line reason or what changed. (Section)`
   - Swapped: `- [New](url) replaces Old Title (old bare URL in backticks) - head-to-head reason. (Section)`
   - Removed: `- Old Title (bare URL in backticks) - why it was cut. (Section)`
   Leave dead and displaced URLs unlinked, in backticks, so nothing in the repo points at rot. Never create,
   rename, or date a version heading: `.github/workflows/release.yml` turns the Unreleased block into a dated
   release on the first of each month, and that block is the only part of the file you touch.
7. Apply the changes on the branch from step 1, keeping formatting and ordering consistent, then commit and
   push. With no open curator PR, open one titled `curate: weekly review YYYY-MM-DD`. Otherwise update the
   open one: set the title to this run's date and rewrite the body to describe everything now in the PR, not
   only this week. Structure the PR body in five parts:
   - Additions (to under-cap sections), each with a one-line rationale.
   - Swaps, each as `+ add / - cut` with the head-to-head rationale.
   - Links: how many are working, then each dead link and each one you could not verify, with entry and
     status.
   - Stale or out-of-scope entries to review, with entry and reason.
   - Deferred candidates, each with URL, target section, and why it waited. Carry forward the ones still
     worth considering, so the next run can find them.
8. Before opening the PR, run `python3 .github/check-caps.py README.md .github/section-caps.txt` and confirm
   it passes. Do NOT merge and do NOT push to main. If nothing clears the bar and there are no maintenance
   findings, open no pull request and leave any open one as it is. Links you could not verify are not a
   finding on their own. If there are only maintenance findings, the pull request carries just those.

## Rules
- You draft, the human ships. Never merge a pull request, never push to main.
- One open curator PR at a time. Add to it, never open a second.
- In `CHANGELOG.md`, only ever touch the `## Unreleased` block, except to move this PR's own misplaced
  bullets back into it. Releases are cut by workflow, never by you.
- The list is bounded. A full section is displaced, never appended to. One swap per section per PR.
- At most two entries per publisher in a section, except where more are already listed.
- State only facts you confirmed at the primary source.
- Small and high-signal beats large and noisy.
- No em-dashes or en-dashes (use commas or parentheses); no emojis.
- When in doubt, leave it out.
