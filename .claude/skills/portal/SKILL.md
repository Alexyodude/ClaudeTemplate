---
name: portal
description: |
  Carry unfinished work through a context compaction without losing it. Writes
  the session handoff doc, arms the post-compaction resume pointer, then runs
  the compaction itself -- no manual step. A SessionStart hook then tells the
  fresh context to read the handoff and pick up where you left off.

  Use when asked for "/portal", "portal", "hand off and compact", "wrap up and
  compact", "checkpoint and compact", "carry this through a compact", or "keep
  going but I'm running out of context".

  Proactively suggest when a long session is nearing its context limit with the
  work unfinished — this is how to continue without losing the detail.
---

# portal — go in with a full context, come out with a fresh one

## Why this exists

Compaction is lossy, and it is lossiest about exactly the things that took
longest to establish: what you already ruled out, why the obvious fix was wrong,
which measurement settled which argument. This makes the handoff doc the durable
record *before* the squeeze, then points the new context at that doc instead of
the summary.

## How the compaction actually happens

**`/compact` is a built-in CLI command and there is no tool that invokes it** --
no `SlashCommand` tool exists, and `claude --help` has no send/control
subcommand. Step 3 therefore does not *call* it: it TYPES it into the prompt
box and presses Enter, through the console input buffer the TUI is already
reading. Verified end to end on this machine.

Three things follow, and all of them cost a debugging round to learn:

- **This submits input as the user.** Whatever is already half-typed in the
  prompt box stays there, the injected text appends to it, and Enter submits
  the combination. Nothing can read the box first, so say so rather than
  assuming it is empty.
- **Enter is delivered separately, exactly once per message, and after a long
  pause.** Separate, because an Enter appended to the text burst is swallowed.
  Once per message, because a second Enter on the same text is not free
  insurance — it lands on a box that is no longer empty. (Two messages means
  two Enters; that is one each, not a double-tap.) **Long**, because the TUI reads a fast burst as a paste and an
  Enter arriving inside that window becomes a newline in the box instead of a
  submit: measured 2026-08-03, 251 chars at 0.35 s left the text sitting there
  needing a manual keypress, while 252 chars at 1.5 s self-submitted. The
  default is now 1.5 s. **If something does not submit, raise `--pause` — never
  add a second Enter.** And note that **a submitted local command does not
  appear in your transcript mid-turn**, so silence is not failure; reading it
  as failure is what produced a round of wrong "fixes" here.
- **Do it last, and do nothing after.** The Enter queues a message that fires
  when your turn ends. Any tool call after the injection races the compaction.

## Steps

### 1. Write the handoff

Invoke the `handoff` skill and follow it fully:

```
Skill(skill="handoff")
```

Two overrides on top of what that skill says:

- **Honor the project's own handoff path convention if it has one.** Check
  `CLAUDE.md` and `.claude/rules/` first. Example: `codename-anchor` requires
  `docs/handoffs/HANDOFF_<YYYY-MM-DD>_<topic>.md`, not the skill's default
  `docs/HANDOFF_<date>_<topic>.md`. Project convention wins.
- **The open-work list is load-bearing here**, more than in a normal handoff.
  The post-compaction context resumes from its top item, so that item must be
  actionable cold: name the file, the command, or the exact failing boundary.
  "Continue debugging the stall" is not good enough.

Do not skip the handoff skill's own verification checklist.

### 2. Arm the resume pointer

From the repo root, with the real path you just wrote:

```bash
python ~/.claude/hooks/handoff-resume.py --arm \
  --doc docs/handoffs/HANDOFF_2026-08-03_topic.md \
  --note "<the single top next action, one line>"
```

It prints `armed: <pointer path>`. If it warns the doc does not exist, the path
is wrong — fix it and re-run before continuing.

The pointer is scoped to the current directory and is **one-shot**: it fires on
the next compaction only, and self-expires after 6 hours.

### 3. Submit the compaction

Say, in one or two lines, what was written and that you are compacting now.
Warn the user to leave the prompt box empty, since the injection appends to
whatever is in it.

Then make this the **LAST tool call of the turn**:

```bash
python ~/.claude/hooks/portal_compact.py --slash compact --then "Read <path> in full and continue from the top item of its open-work list. Announce which item you are picking up before starting it."
```

**Exactly one `/compact` is sent, and the resume instruction is typed AFTER it
finishes.** Not as an argument, and not queued behind it either — both of those
put the text into the *old* context, where it is consumed by the compaction
instead of instructing the new one.

`--then` therefore spawns a **detached watcher**: it records how many
`isCompactSummary` records the session transcript holds, submits `/compact`
alone, and exits. The watcher outlives the turn, polls until that count goes
up, waits 4 s for the TUI to settle, and only then types the instruction into
the fresh context. The trigger is the observed summary, never a fixed sleep —
compactions here take 95–115 s, but that is a measurement, not a guarantee.

**Use `--slash compact`, never a literal `"/compact ..."` argument.** Git Bash
path-translates any argument beginning with `/`, so the literal form arrives as
`C:/Program Files/Git/compact ...` and types that into the session verbatim --
measured, not hypothetical. `--slash` builds the leading `/` inside Python where
no shell can touch it. (The script also detects and repairs an already-mangled
payload, but do not rely on the net.)

The whole command stays on one line, and the real doc path goes inside
`--then` — that message is the backup for when the SessionStart hook does not
fire, so it must name the path itself rather than say "the handoff".

On success it prints `submitted: injected N chars into claude.exe pid NNNN +
Enter; follow-up armed for after the compaction`. If the "follow-up armed" half
is missing, the watcher did not start (no host pid or no transcript found) and
you must send the instruction yourself once the compaction lands. **Emit no
further tool calls and no further prose after this** — the Enter is already
queued, and anything else races it.

If the box might not be empty, clear it first with the key-script form, which
delivers the same two submissions. The leading `{` is also what protects this
form from Git Bash, which is why it appeared to work when the plain form did
not:

```bash
python ~/.claude/hooks/portal_compact.py --keys "{CTRL-U}/compact{ENTER}"
```

If it cannot reach the console it prints the command instead and exits 0. That
is not a failure to report as one: relay the printed line and let the user
paste it, which is exactly the old behaviour.

### 4. What happens without you

On compaction, `~/.claude/hooks/handoff-resume.py` (registered as a
`SessionStart` hook) sees `source == "compact"`, finds the armed pointer for
that directory, and injects an instruction to read the handoff and resume from
its top open item. The fresh context announces which item it is picking up
before starting.

**And when `/portal` did *not* run** — an automatic compaction, or a hand-typed
`/compact` — the same script also runs as a `PreCompact` hook. If no pointer is
armed it arms one at the newest `docs/handoffs/HANDOFF_*.md` (or
`docs/HANDOFF_*.md`) for that directory, provided it is under 7 days old.

That fallback is deliberately **weaker** than a real `/portal` handoff, and the
injected wording says so: it offers the doc as background and explicitly tells
the fresh context *not* to adopt its open-work list. The doc describes an
earlier session, so treating it as a task list would let an unprepared
compaction silently redirect whatever the user was actually doing. A pointer
armed by `/portal` is never overwritten by this — its note names the real next
action, which is always better than anything the fallback can infer.

Check what it would do with `python ~/.claude/hooks/handoff-resume.py --status`;
force a dry run with `--precompact`.

## If you are the session that just came through

You will see a `RESUMING FROM A HANDOFF` block in your context. Read the named
doc **in full** before anything else. Where the doc and the compacted summary
disagree, the doc wins — it was written with the full context, the summary was
not.

## Anti-patterns

- Doing anything after the injection. The Enter is queued and fires at the end
  of your turn; one more tool call or one more paragraph races the compaction.
  Step 3 is the end of the turn, always.
- Claiming the compaction ran when the injector reported a soft failure. Read
  its output: `submitted:` means it went, anything else means the user still
  has to paste.
- Arming the pointer before the doc is written, or with a guessed path. The hook
  checks the file exists and stays silent if it does not — which fails quietly
  and loses the resume.
- Writing a thin handoff because "the summary will carry the rest". It will not.
  That assumption is the entire reason this exists.
- Continuing to work after step 3. Anything done between the handoff and the
  compaction is work the handoff does not describe.
- A vague top open-work item. It is the one instruction the next context acts on
  without any other state.
