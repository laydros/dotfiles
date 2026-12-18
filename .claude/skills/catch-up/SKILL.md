---
name: catch-up
description: Use when Jason says "catch up" or "catch me up" in a thread, branch or task he has been away from.
---

# Catch up

Jason has been away from this work. Tell him, in something he can read in 15 seconds, whether it is still needed and where it stands.

Change nothing while doing this: no commit, push, rebase, close, comment or cleanup.

What this thread remembers is old. Check the live state before saying anything about it.

## 1. Check

- `git fetch`. How far has the default branch moved since this branch left it? Did any of that touch the same files, or change something this work relies on?
- The pull request and issue on the repo's forge (Forgejo or GitHub): open, merged or closed, and the state of checks and review.
- Does the problem still exist on the default branch, or has other work fixed it or made it pointless?
- Has another thread, branch or issue taken this work over?
- For work with no branch, such as an investigation or a setup job: is the problem still happening, and what do the logs or monitoring show since then?
- What this work left behind: uncommitted changes, worktrees, branches, running servers, databases, watched pull requests.

## 2. Report

Plain words. No commit log and no walk through the diff.

- **What this is:** one sentence on the problem and why it mattered.
- **Still needed:** yes, no, or unclear, with the one fact that decides it.
- **Where it stands:** what is built, the pull request or issue link, how far behind the default branch it is, checks and review.
- **What's left:** one to three bullets.
- **Left behind:** what a cleanup would remove.
- **What you need to do:** if something needs Jason, explain it in a sentence or two, then give him the exact thing to act on: the command to run, the setting to change, the person to ask, or a yes-or-no question whose yes lets you do it. Recommendation first. If nothing needs him, say so and say what happens next.

## 3. Ask

When the work is no longer needed, recommend dropping it and ask before closing or removing anything. When it is still needed and the branch is behind, ask before rebasing. On his yes, do it and close the work out the way his instructions say.
