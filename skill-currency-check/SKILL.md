---
name: "skill-currency-check"
description: "On-demand audit that checks three things against each other for every BoS OS skill: the local GitHub checkout in 05_ARTIFACTS/GitHub_Repos/ for any skill with a GitHub repo (05_ARTIFACTS/Skills/ for the few that don't have one yet), the canonical version on GitHub, and what's installed in this Cowork session, using skills-manifest.yml as the source of truth. Runs the repo-vs-GitHub check first, then installed-vs-GitHub, then names anything that needs promoting to canonical. Catches version drift in either direction, broken installs, superseded skills, and skills not yet shared to GitHub. Works for any BoS OS user."
metadata:
  version: 1.2.1
  author: Business of Software
  prerequisites: A BoS OS install with one or more skills already in place
---

# Skill Currency Check

**Version:** 1.2.1
**Status:** RELEASED

**Author:** Business of Software
**Owner:** Mark Littlewood

Checks three things against each other for every skill: the local checkout in `05_ARTIFACTS/GitHub_Repos/[repo]/[path]` for any skill with a GitHub repo (`05_ARTIFACTS/Skills/` for the small number that don't have one yet), the canonical version on GitHub (BoS_OS_Start, Quick_Questions, BoS_OS_Advancing_Skills, per the skills manifest), and what's actually installed in this Cowork session. GitHub is the fixed reference point both other checks run against; the local repo and the installed skill are never compared directly to each other, only each to GitHub.

The check runs in a fixed order, every time. First, the local repo mirror against GitHub, since that's the pair that's supposed to already agree, and any mismatch there is the headline finding of the run. Second, installed against GitHub, reusing the same fetch. Last, anything that needs promoting to canonical gets named and handed off, never written directly.

This catches five different failure modes:

1. **Repo drift** — the local `05_ARTIFACTS/GitHub_Repos/` checkout doesn't match GitHub, in either direction.
2. **Installed drift** — the installed skill doesn't match GitHub, in either direction.
3. **Broken installs** — the installed skill's body was truncated during sync and replaced with a placeholder like `[Full skill content included - 219 lines]` instead of real instructions. Silent and serious: the skill still appears in the available-skills list, but invoking it gives Claude no actual instructions to follow.
4. **Superseded** — the installed skill has been replaced by a newer skill, per the manifest's `supersedes` metadata. Still works, but a better option exists.
5. **Not yet shared** — a skill exists locally but isn't in any of the three GitHub repos. A gentle flag: "This skill is not in the BoS OS repo. You may consider sharing it."

Report findings as you find them, don't wait until the full scan is done. If you hit a stub or a clear mismatch partway through, say so immediately, then keep going.

## Step 1: Load the skills manifest

Generate one cache-busting value at the start of the run, the current Unix timestamp, and reuse it for every GitHub fetch this run makes, so the whole audit compares against one consistent point-in-time snapshot of GitHub rather than a mix of cached and fresh reads.

Fetch `https://raw.githubusercontent.com/BoSMark/BoS_OS_Start/main/skills-manifest.yml?cb=<unix-timestamp>` and parse it. The `?cb=` parameter guards against raw.githubusercontent.com's CDN layer serving a copy cached in the few minutes after a push, without it a check run shortly after a manifest update could compare against the pre-push version.

The manifest maps skill names to their GitHub repos:

```yaml
skills:
  agent-os-bootstrap:
    repo: "BoS_OS_Start"
    path: "skills/agent-os-bootstrap/SKILL.md"
  signalprocessing:
    repo: "Quick_Questions"
    path: "SKILL.md"
  some-skill:
    repo: "BoS_OS_Advancing_Skills"
    path: "advanced/some-skill/SKILL.md"
    supersedes: [older-skill-name]
    deprecated_date: 2026-08-12
    replacement_guidance: "Use some-skill for all X operations. older-skill-name is kept for backward compatibility only."
```

The `repo` field maps to one of three GitHub repos in the BoSMark org: `BoS_OS_Start`, `Quick_Questions`, `BoS_OS_Advancing_Skills`. `supersedes`, `deprecated_date`, and `replacement_guidance` are optional, most entries won't have them, they only appear once a skill has genuinely been replaced by another.

If the manifest can't be fetched or is malformed, report that immediately and stop, the check can't proceed without the source of truth.

## Step 2: List installed skills

Using `mcp__skills__list_skills` or the system prompt's `<available_skills>` listing, get each installed skill's name and location (the SKILL.md path in the plugin cache). Read each one directly with the Read tool to get the full body, not just metadata.

Skip generic, non-BoS skills that don't originate from the BoS OS pipeline: `docx`, `pdf`, `pptx`, `xlsx`, `schedule`, `setup-cowork`, `skill-creator`, `consolidate-memory`, and any obviously generic Anthropic-provided skill. These have no canonical GitHub entry and would only produce false orphan noise.

In scope: anything that looks BoS-authored (agent-os-*, signalprocessing, prospect-intelligence-scoping, skill-currency-check, bos-competitive-signal-watch, signal-consolidation-sweep, transcript-insight-processor, ceo-interview-prep, founder-alignment-check, founder-replaceability-check, otter-transcript-pull-shared, ai-readiness-check, bos-os-demo-guide, and similar).

## Step 3: Check for broken installs first

Before comparing anything else, check whether the installed file's body, after the frontmatter, is just a heading plus a line matching the pattern `[Full skill content included - N lines...]`, or is otherwise clearly truncated. If so, this is a **BROKEN INSTALL**, flag it immediately as high severity. Don't try to diff a stub, there's nothing meaningful to diff.

## Step 4: Look up each skill in the manifest

If the skill name appears in the manifest, get its `repo` and `path`. If not, the skill is **NOT IN MANIFEST**, report it in Step 8 as a gentle informational flag, with no comparison to run.

## Step 5: Repo vs. GitHub (runs first)

For each skill in the manifest, fetch its canonical content from GitHub:

1. Build the raw GitHub URL: `https://raw.githubusercontent.com/BoSMark/{repo}/main/{path}?cb=<unix-timestamp>`, using the repo and path from the manifest and the cache-busting timestamp from Step 1.
2. Fetch it with `mcp__workspace__web_fetch` or equivalent.
3. If the fetch fails, report a **GITHUB FETCH ERROR** and flag it, don't guess or skip. Keep this content in hand, Step 6 reuses it rather than fetching GitHub a second time.

Then read this skill's local checkout directly, no name-matching needed: `05_ARTIFACTS/GitHub_Repos/{repo}/{path}`, using the exact `repo` and `path` the manifest already gave in Step 4. This is the same checkout `GitHub_Release_Process.md` maintains and verifies on every release (its Stage 1 and Stage 4c), so the manifest path is authoritative, no folder-pattern guessing required.

If that path doesn't exist, either the checkout for that repo hasn't been created yet or the file has moved: **REPO_NO_MATCH**. Report it, and note that the checkout itself needs attention, that's a `GitHub_Release_Process.md` concern, not something this skill fixes.

`05_ARTIFACTS/Skills/`, the older pre-manifest mirror, is retired as a comparison target for any skill in the manifest (Design Principle 7, single source of truth, decided live with Jo and Mark, 2026-09-15). It remains the current home for the small number of skills with no GitHub repo yet, those are `NOT IN MANIFEST` per Step 4 and never reach this step.

If a match is found, compare it against the GitHub content from earlier in this step. Compare the frontmatter version and the full description first, using the rules in Step 6 items 1 and 2, then diff the body with frontmatter and trailing whitespace stripped. A body that matches while the frontmatter version or description differs is drift, not a match:

- Zero diff, or a version match with no real content difference: **REPO_MATCH**.
- The repo file's version is lower than GitHub's, or content differs with GitHub resolvable as newer: **REPO_BEHIND_GITHUB**. GitHub has a change that never made it down into the local checkout.
- The repo file's version is higher than GitHub's, or content differs with no way to resolve GitHub as newer: **REPO_AHEAD_OF_GITHUB**. The local checkout has an edit that never made it up to GitHub, or the drift genuinely can't be resolved without a human looking at it.

Neither of these is fixed by this skill. See Step 10.

## Step 6: Installed vs. GitHub (runs second)

Using the GitHub content already fetched in Step 5, compare it against the installed skill from Step 2:

1. Compare the frontmatter version. Look for a version number in both the installed file's frontmatter and the canonical file's frontmatter. Canonical higher means installed is behind. Installed higher means installed is ahead. Equal falls through to the next item.
2. Compare the description. Collapse runs of whitespace on both sides, then compare the full text of the frontmatter `description` field. A description that differs, including one that is shortened or replaced, counts as drift even when the body and the version both match. Report it as "description differs" so it is not mistaken for a body change. With equal versions, report it as INSTALLED_BEHIND_GITHUB, because GitHub is the fixed reference and this usually comes from an install route that rewrote the description.
3. If either side lacks a version, or versions match but content might still differ, diff the body content with frontmatter and trailing whitespace stripped. Zero diff means they match. Non-zero with no version signal means the direction can't be established.
4. A skill is INSTALLED_MATCH only when the version, the description and the body all match. Check all three before reporting a match.
5. Minor cosmetic drift, punctuation, em dash versus comma substitutions, still counts as drift, note it as cosmetic so it doesn't read as urgent as a missing section would.

Status codes:

- **INSTALLED_MATCH** — no drift.
- **INSTALLED_BEHIND_GITHUB** — GitHub is ahead. Batchable, see Step 9.
- **INSTALLED_AHEAD_OF_GITHUB** — installed is ahead, or content differs with no resolvable direction. Not fixed by this skill. See Step 10.

## Step 7: Check for supersession

Check whether the manifest lists this installed skill as superseded by another. For each installed skill, check whether its name appears in any other manifest entry's `supersedes` list. If it does, this is **SUPERSEDED**, nothing is broken, it still works, but a newer skill has taken its place. Report the replacing skill's name and version, the `deprecated_date` if present, and the `replacement_guidance` text if present. Don't auto-uninstall it, and don't suggest removal as a foregone conclusion, surface it as information the user can act on.

No manifest entries currently carry `supersedes` metadata, so this reports nothing until a real deprecation is recorded.

## Step 8: Report

Chat only, this is a read-only diagnostic. Nothing is written to disk or to a tracked folder just from running the check.

For each installed BoS skill, give one line covering both comparisons, for example: `prospect-intelligence-scoping: REPO_BEHIND_GITHUB (Integration & Hand-offs section missing locally) | INSTALLED_MATCH (v1.0.0)`. Repo status first, installed status second, matching the order the checks actually ran in.

**Report order:**
1. **BROKEN INSTALL** first, highest severity.
2. **REPO_BEHIND_GITHUB** and **REPO_AHEAD_OF_GITHUB** next. This is the headline finding of the run per Step 5's ordering, the local checkout and GitHub are supposed to already agree.
3. **SUPERSEDED** next.
4. **INSTALLED_BEHIND_GITHUB** next, the proposed batch for Step 9.
5. **INSTALLED_AHEAD_OF_GITHUB** next, flagged for the Step 10 hand-off.
6. **GITHUB FETCH ERROR**, blocked checks.
7. **NOT IN MANIFEST** and **REPO_NO_MATCH**, gentle informational flags.
8. **INSTALLED_MATCH** and **REPO_MATCH** last, clean, bulk them together.

## Step 9: Build upload packages for installed skills that are behind GitHub

If any skills are **INSTALLED_BEHIND_GITHUB**, batch them and present to the user: skill name, old version to new version, or stub to full content for broken installs, or "description differs", and the approval question, "Build upload packages for these X skills from GitHub?" Once approved, for each approved skill:

1. Build a zip from the canonical GitHub files, the whole skill folder as the manifest path locates it, not only SKILL.md. Put the folder's contents at the zip root so SKILL.md sits at the top level. Do not edit the frontmatter or the description.
2. Deliver the zip to the user.
3. Tell the user how to install it: Customize, Skills, "+", "+ Create skill", "Upload a skill". The user does the upload.
4. After the upload, rerun Steps 5 and 6 for those skills and confirm each reads INSTALLED_MATCH, including the frontmatter version and the description. The installed copy can take a short time to refresh, so wait and recheck once before reporting a mismatch.

Do not use skill proposal cards for this. A card replaces the description with the card's own text and keeps the old version in the frontmatter, so the installed skill appears updated while still differing from GitHub.

Never build or hand over anything without explicit approval. This step writes only temporary package files and never touches `05_ARTIFACTS/Skills/`, `05_ARTIFACTS/GitHub_Repos/`, or GitHub.

`SUPERSEDED` items are never part of this batch. Replacing or removing a superseded skill is a separate, deliberate decision for the user to make.

## Step 10: Hand off anything that needs promoting to canonical

This is where **REPO_BEHIND_GITHUB**, **REPO_AHEAD_OF_GITHUB**, and **INSTALLED_AHEAD_OF_GITHUB** findings go. This skill never syncs or pushes any of them itself, route confirmed live with Jo and Mark, 2026-09-15. Two different hand-offs, depending on whether GitHub needs a new push:

**REPO_BEHIND_GITHUB needs no GitHub push.** GitHub already has the newer content, the fix is pulling it down into `05_ARTIFACTS/GitHub_Repos/{repo}/{path}`. That's a normal tracked-folder write, name the finding and route it through the standard draft, present, approve, write, log cascade like any other write to that folder. No need for the full release process, nothing is being published.

**REPO_AHEAD_OF_GITHUB and INSTALLED_AHEAD_OF_GITHUB both need a GitHub push.** Either the local mirror or the installed skill has content GitHub doesn't have yet, and getting it live is an actual release. Hand this off into `GitHub_Release_Process.md`, the existing five-stage process (Plan, Build, QA, Publish, Close) this skill is already named inside as pre-release checklist item 20. Name, for whoever picks up that Plan stage: which skill, which side is newer (the installed session copy, or the local repo file), what's different from the current GitHub canonical, and which repo and tier the manifest says it belongs to. That's the input the Release Process's own Stage 1 plan doc needs, this skill supplies it, it doesn't run the release itself.

## What this skill does not do

- It doesn't auto-merge or reconcile line-by-line differences.
- It doesn't silently build or hand over updates, always wait for user approval before the packages in Step 9.
- It never writes to `05_ARTIFACTS/GitHub_Repos/`, `05_ARTIFACTS/Skills/`, or to any GitHub repo, in either direction. Pulling GitHub content down into the local checkout, or pushing local or installed content up to GitHub, both go through Step 10's hand-off, not this skill's own mechanism.
- It doesn't auto-remove or auto-replace superseded skills, it informs, the user decides.
- Without GitHub access, none of the GitHub-anchored comparisons, repo-vs-GitHub, installed-vs-GitHub, can proceed.

---

# INTEGRATION & HAND-OFFS

## Skill Currency Check and Your BoS OS

Skill Currency Check is an advancing skill, but it sits apart from the build pipeline rather than inside it. It doesn't require a completed Bootstrap or Workshop pass, and it doesn't produce a spec or a mission, it's a maintenance and hygiene tool that assumes only one thing: at least one BoS-authored skill is already installed, somewhere, in this Cowork session.

**Bootstrap** (build your folder structure and strategy documents)
→ **Workshop** (refine strategy, create agent specs, define your first mission)
→ *(any skill install, at any point in the pipeline)*
→ **Skill Currency Check** (confirm the local repo, GitHub, and what's installed all actually agree, on demand)
→ **GitHub Release Process** (only when Step 10 finds something that needs promoting, the release process owns that from there)

Run it whenever version drift, a broken install, a possible supersession, or an unshared local skill is suspected, or on a regular cadence as a light health check.

## Hand-Off to GitHub Release Process, for promotion findings only

Most of what this skill finds is consumed entirely in the same chat session, approve, decline, or ignore each finding. The one genuine forward hand-off is Step 10: when the local repo or the installed skill turns out to be ahead of GitHub, this skill names exactly what changed and hands that off into `GitHub_Release_Process.md`'s Stage 1 Plan, rather than attempting the sync or the push itself. That boundary was set deliberately, confirmed live by Jo and Mark, 2026-09-15, to keep the existing release process's rigor, its tiered pre-release checklist and local-checkout verification, intact rather than shortcutting it through a lighter path.

---

## Version History

**v1.2.1 (2026-11-04) Frontmatter comparison, working update route.** Steps 5 and 6 now compare the frontmatter version and the full description as well as the body, so a stale version line or a shortened description no longer passes as a match. A skill is INSTALLED_MATCH only when version, description and body all match. Step 9 no longer names `mcp__cowork__save_skill`, a tool that does not exist. It now builds a zip of the canonical GitHub files for each approved skill, with SKILL.md at the zip root, hands it to the user to upload through Customize, Skills, and reruns the check afterwards. It also says why skill proposal cards cannot be used, because they replace the description and keep the old frontmatter version. Step 4's pointer for skills not in the manifest now names Step 8, since the not-yet-shared report no longer lives in Step 9. Found on 4 November 2026, when three Toolkit skills read 2.5.3 after an update to 2.6.0 and an installed description had been cut from 848 to 152 characters without the check noticing.

**v1.2.0 (2026-09-15) Three-part sequence, cache-busting, symmetric status codes, hand off instead of sync.** Reordered the check to run repo-vs-GitHub first, then installed-vs-GitHub second, reusing one GitHub fetch for both. Renamed every status code for symmetry and self-description out of context: `MATCH`, `CANONICAL NEWER`, and `INSTALLED AHEAD` became `INSTALLED_MATCH`, `INSTALLED_BEHIND_GITHUB`, and `INSTALLED_AHEAD_OF_GITHUB`; the repo-comparison side (added this same release) uses `REPO_MATCH`, `REPO_BEHIND_GITHUB`, `REPO_AHEAD_OF_GITHUB`, and `REPO_NO_MATCH`. New Step 10 names anything that needs promoting to canonical and hands it off, `REPO_BEHIND_GITHUB` to the standard tracked-folder decision cascade, `REPO_AHEAD_OF_GITHUB` and `INSTALLED_AHEAD_OF_GITHUB` to `GitHub_Release_Process.md`'s Stage 1 Plan, rather than syncing or pushing directly. Route confirmed live with Jo and Mark. Steps 1 and 5 append a cache-busting query parameter, generated once per run and reused across every fetch in that run, to every raw.githubusercontent.com fetch, so a CDN-cached response from shortly after a push can't produce a false match or the wrong drift direction. Prose rewritten without em dashes throughout, closing a Brand Quality Guardian finding from this release's review. Step 5 reads the manifest's exact checkout path (`05_ARTIFACTS/GitHub_Repos/{repo}/{path}`) directly rather than fuzzy-matching `05_ARTIFACTS/Skills/`, per the retirement of `05_ARTIFACTS/Skills/` as a comparison target for any skill with a GitHub repo (decided live with Jo and Mark, 2026-09-15, staged for the decisions merge).

**v1.1 (2026-08-12) Supersession detection (Phase 1).** Added a step checking whether an installed skill appears in another manifest entry's `supersedes` list and, if so, reporting the replacement, deprecation date, and guidance, informational only, no auto-removal. New `SUPERSEDED` status code. Manifest schema gained three optional fields, `supersedes`, `deprecated_date`, `replacement_guidance`, none populated yet, this shipped the mechanism ahead of the first real case.

**v1.0 (2026-08-12) First public release.**

*Skill Currency Check, Business of Software. AI-generated skill; review before activating on production data. All work is subject to the host install's own CLAUDE.md hard constraints.*
