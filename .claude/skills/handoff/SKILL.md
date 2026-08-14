---
name: handoff
description: |
  Write a comprehensive session handoff doc covering everything needed for the
  next session to pick up cleanly. Captures: what works (with evidence), what's
  open, root-cause narratives for each non-trivial fix, exact reproduce commands,
  file inventory (artifacts + scripts + docs), board/system state, commit list,
  and a prioritized next-actions list.

  Use when asked to "write a handoff", "session handoff", "document this", "write
  it all up", "next-session doc", or whenever a long autonomous session is ending
  and the next operator (or future you) needs to resume without context.

  Proactively suggest when a session ends with significant non-obvious learnings,
  or before the user goes idle for hours and another instance might pick up.
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Glob
  - Grep
---

# Handoff skill — write the doc the next session actually needs

## Trigger

User says one of: "write a handoff", "write the handoff", "session handoff",
"write it all up", "document this for next session", "next-session doc",
"hand it off". Or proactively at the end of any autonomous session that:

- Hit a non-trivial root cause that took multiple hypotheses to find
- Produced deliverable artifacts a future operator must locate quickly
- Left hardware in a non-default state
- Has open hardware blockers a future session can't solve from software alone

## What "comprehensive" means here

A handoff is not a status update. It is the **complete instruction set** the
next instance needs to (a) understand what state the world is in, (b) verify
that for itself, (c) keep going. If you write a handoff and the next session
has to dig through the git log or run exploratory commands to figure out the
basics, the handoff failed.

The next session will NOT have access to your conversation history. They have
the doc, the repo, and (maybe) a board to talk to.

## Required sections (in this order)

1. **Header**: date, target board / system, IP/credentials, active overlay or
   service state, kernel version, last commit hash. One block, scannable.

2. **TL;DR scorecard**: a markdown table with one row per goal from the
   project's PROGRESS.md or stated requirements. Columns: Goal, Status,
   Evidence (file path + line if possible, or measured metric, or commit
   hash). Status = ACHIEVED / BLOCKED ON <thing> / NOT STARTED. Don't write
   PARTIAL — split into separate rows.

3. **Root-cause narratives**: one subsection per non-trivial bug fixed this
   session. Each narrative MUST contain:
   - The symptom as first observed (verbatim error/log if possible)
   - The wrong hypotheses you ruled out and HOW you ruled them out (so the
     next operator doesn't burn time re-running them)
   - The actual root cause with evidence (file:line, dmesg snippet,
     diagnostic command output)
   - The fix as a copy-pasteable command
   - "Generalization" — one paragraph on what class of bug this is, so the
     pattern is recognizable next time

4. **Reproduce-the-result runbook**: numbered shell commands the next
   operator runs from a cold-boot or post-power-cycle state to get back to
   the working configuration. Include expected output for each command so
   they can spot drift.

5. **File inventory**: tables for (a) deliverable artifacts in build/ or
   equivalent, (b) scripts written or modified this session, (c) board-side
   files (paths under /home/, /lib/firmware/, /mnt/, etc.). Include sizes
   and one-line descriptions.

6. **Open work / next priorities**: numbered list, highest priority first.
   Mark each as `requires hardware` / `requires reboot` / `software-only`.
   Anything blocked on physical access goes here even if software is ready.

7. **Commits this session**: `git log --oneline` of just this session's
   commits, newest first.

8. **Stream-verification rule compliance** (if the project has visual
   outputs): for each rendered frame, the file path AND a one-paragraph
   honest description of what's actually in the frame. Not "looks good" —
   describe the objects.

9. **Known limitations / quirks not worth fixing tonight**: anything you
   noticed that future sessions should not waste time on.

## Anti-patterns

- "This works now" without a path to the evidence file. Always cite the
  artifact.
- "We tried X" without saying WHAT specifically X was and what the OUTPUT
  was. Reproduce-the-failure is as important as reproduce-the-fix.
- Hiding hardware-blocker reality behind "achieved" status. If a sink can't
  light up because of a cable, write that.
- Restating the obvious project README. The handoff is for what's NOT in
  the README.
- "See the commit message". The handoff exists BECAUSE commit messages
  scatter context.
- Markdown collapsed sections. Reading order matters; put the important
  stuff up top, not behind a `<details>`.

## Process

1. **Read** the project's PROGRESS.md, the latest CLAUDE.md, the most
   recent commits (`git log --oneline -10`), and the modified-files list
   from `git status`. Cross-reference what's in the working tree against
   what was committed this session.

2. **Read** any session-relevant evidence files (logs, captured frames,
   measured artifacts) and verify they are still on disk where you said
   they are.

3. **Inventory the board / external system state** if applicable. Don't
   write "the board has X loaded" without checking that it actually does.

4. **Draft the handoff** as a single markdown file in the project's
   `docs/HANDOFF_<date>_<topic>.md`. The filename should be searchable —
   include date and a 1-2 word topic that makes the file findable months
   later.

5. **Update PROGRESS.md and progress_ui.html** in the same pass if those
   exist in the project. The handoff doc and the progress trackers must
   not contradict each other.

6. **Commit** the handoff + tracker updates as a single atomic commit
   titled `docs: handoff for <topic> (<date>)`.

7. **Tell the user** the new doc's path and the one-line summary of what
   the next session must do first.

## Check before claiming the handoff is done

- [ ] Does the doc tell a stranger what the system looks like RIGHT NOW?
- [ ] Can a stranger reproduce the working result by following the runbook
      command-by-command without asking questions?
- [ ] Is every "achieved" claim backed by a file path or measurement?
- [ ] Are root causes attributed to evidence, not hand-wavy guesses?
- [ ] Are hardware blockers separated from software TODOs?
- [ ] Is the next first-action explicit and at the top of the open list?
- [ ] Is the doc filename searchable by date AND topic?
- [ ] Is the commit atomic (handoff + tracker updates only)?
