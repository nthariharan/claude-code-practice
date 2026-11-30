# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this exercise is

A comparison experiment: the same landing-page brief (`Requirements.md`) for "Mindful Paws", a pet grooming salon, built twice — once with no skill (`promptWithoutSkill.md`) and once with the frontend-design skill (`promptWithSkill.md`). Keep the two builds independent; don't copy design choices from one into the other, since the point is to compare them.

## Skills

- The frontend-design skill is installed at `.agents/skills/frontend-design/` (via `npx skills add https://github.com/anthropics/skills --skill frontend-design`), not `.claude/skills/`. It is pinned in `skills-lock.json` — don't edit the vendored `SKILL.md` or the lock file by hand.
- In the "without skill" build, use only HTML, CSS and vanilla JavaScript and do not invoke any skill.

## Output conventions

- Each deliverable is a single self-contained `.html` file (inline CSS/JS, no build step), named exactly as the prompt's `file Name` input, e.g. `MindfulPaws_Landing_WithSkill_v1.html`. Bump the `_vN` suffix for new iterations instead of overwriting.
- Prompts are written in CIIO format: Context, Instructions, Input, Output.
- After running a prompt, **append** (never overwrite) a run entry to `sessionDetails.txt`, separated from the previous entry by a dashed line, in this format:

  ```
  #################
  Date : <YYYY-MM-DD>
  Prompt Start Time : <HH:MM:SS IST>
  Prompt End Time: <HH:MM:SS IST>
  Tokens used : <estimate; note that /cost gives the exact figure>
  Run : <output file name> (<skill used or "no skill">)
  ##################
  ```

## Git

Never commit to `main`. Work on a `feature/<name>` branch and merge via a GitHub pull request.
