---
name: mkprompt
description: |
  Turn a question, statement, or half-formed thought into ONE compact,
  self-contained prompt inside a copy-paste block — ready to hand to another
  AI (Codex, a fresh Claude session, ChatGPT) or to another person.

  Use when asked to "make a prompt", "mkprompt", "write this as a prompt",
  "turn this into a prompt", "prompt for codex", "give me something I can
  paste", "how should I ask this", or "condense this into a prompt".

  Proactively suggest when the user is about to put the same question to a
  second model, or says they want to carry something to another session or
  tool.
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash
---

# mkprompt — one paste-ready prompt, nothing else

## Output contract

Emit **exactly one fenced block** containing **only the prompt**. No preamble
inside it, no trailing notes inside it, no "here's your prompt" line inside it.
The user selects the block, copies, pastes. Anything else in there gets pasted
too and has to be deleted by hand.

Outside the block: at most **two lines** — what you inlined that the user did
not type, and any gap you could not fill. If there is nothing to flag, say
nothing.

**Fence hygiene:** if the prompt body contains a code fence, wrap the whole
thing in a **four-backtick** fence so the inner triple-backticks survive. A
broken nested fence is the single most common way this skill fails in practice.

## The governing rule

**The recipient cannot see this conversation, your screen, or your repo.**

Every pronoun without an antecedent, every "as discussed", every bare filename
with no path, every "the bug" — all of it is dead weight on arrival. Resolve
them or cut them.

## What goes in

Lead with the **ask**, in the first sentence. Backstory second, and only the
backstory that changes the answer.

Include, when they exist:

- **Exact strings, verbatim** — error text, log lines, command output. Never
  paraphrase an error; the literal text is what makes it searchable and
  diagnosable.
- **Exact locations** — `path/to/file.c:412`, not "the camera driver".
- **Exact versions** — tool, library, OS, board, model. "Latest" is not a version.
- **What was already ruled out, and how.** This is the highest-value content in
  a debugging prompt and the most commonly omitted. It stops the recipient
  handing back the three things you tried yesterday.
- **The shape of the answer you want** — a patch? a yes/no with reasoning? a
  ranked list? a design sketch? Say so, or you get an essay.
- **Hard constraints** — "no new dependencies", "must run unelevated", "cannot
  reflash the board".

## What stays out

- Role-play preamble. "You are a world-class senior engineer with 20 years of
  experience" does not improve the answer. Delete it.
- Politeness scaffolding — "please", "if you don't mind", "thanks in advance".
- The whole conversation. You are writing a brief, not a transcript.
- Facts you are not sure of, asserted as fact. See below.
- Your own guesses at the cause, presented as background. State a hypothesis as
  a hypothesis, or the recipient will anchor on it and never test anything else.

## Preserve uncertainty honestly

If the user was unsure, the prompt must be unsure in the same place and to the
same degree. Do not launder a maybe into a fact to make the prompt read
cleanly — that is how a wrong premise gets baked in and confidently answered.

Mark genuine gaps inline rather than inventing filler:

    Unknown: whether the buffer is ever released on the error path.

## Length

As short as it can be while still self-contained.

- If the recipient would have to ask a clarifying question before starting, it
  is **too short**.
- If a sentence could be deleted without changing the answer, it is **too long**.

Most good prompts land between 3 sentences and ~15 lines. A long one is fine
when the context genuinely earns it; padding never is.

## Two modes

**Self-contained (default).** The question touches current work, so pull in the
specifics: read the files, check the versions, quote the errors. Verify anything
you inline — do not cite a path, line number, or version from memory. If you
assert `foo.c:412` in the prompt, open it first.

**Verbatim tighten.** The user says "just clean this up", "don't add anything",
or pastes self-contained text. Then only compress and clarify what they gave
you. Add no facts. If context is clearly missing, note it in your one line
outside the block — do not silently fill it in.

If you cannot tell which is wanted, default to self-contained and say in your
one line what you added, so it is easy to reject.

## Targeting

Adjust only where it changes the answer:

- **Another AI** (default): dense, technical, no social framing.
- **Codex specifically:** it responds well to a concrete artifact and a sharp
  question. Lead with the file and the failing behavior.
- **A person:** keep the specifics, restore ordinary sentences, drop the
  imperative register.

## Check before emitting

- [ ] Would this make sense to someone who has never seen this repo?
- [ ] Is the actual ask in the first sentence?
- [ ] Is every path, version, and error string verbatim and verified?
- [ ] Are hypotheses labeled as hypotheses?
- [ ] Are already-eliminated options listed, with how they were eliminated?
- [ ] Is the wanted output shape stated?
- [ ] Is there anything inside the block that is not the prompt?
- [ ] If the body has a code fence, is the outer fence four backticks?
