---
name: cold-review
description: Review a design, a diff or a record with a reviewer that has none of this session's reasoning, then send the SAME reviewer the fixes, the changed prescriptions and the rejections for a second pass. Use before approving or deploying a decision record, a change with --apply or another irreversible path, or when the person asks for a review "without context", a "cold" or "blind" review. Not for a quick lint of a small diff — /code-review does that.
---

# Cold review: two rounds, one reviewer

A review that hears your conclusions confirms them. A review that runs once
cannot see what your fixes broke. This skill removes both.

The price of skipping the second round, measured once, 2026-12-11: round one
found 18, 17 were fixed — and round two, the same reviewer handed the fixes,
found **two new defects the fixes had made**. A single round would have shipped
both.

## 1. Round one: cold

Write the reviewer's prompt with exactly three things in it:

1. **The target** — the diff (`git diff <base>..`), the record, the document. Give
   paths it can open, not your summary of them.
2. **The contract** — the decision record, the rule, the docstring it must keep.
3. **What is most expensive if it is wrong** — one sentence, concrete:
   «`--apply` can delete the only copy». This is the one judgement you hand over.

Leave out your conclusions, your reasoning, which parts you think are fine, and
which parts worry you. Each of those steers the reviewer toward your answer.

**Cold means without this conversation, not isolated.** The reviewer still
reads the repository, its instructions, and any record of earlier reviews kept
there. Point it at what to review; do not assume it has not seen what is on
disk.

**How many reviewers.** One by default. Split only when being wrong is costly
**and** the target carries more than one kind of risk; then one reviewer per angle,
in parallel, picked from:

- irreversible loss (what can be destroyed or overwritten)
- reach (a rule keyed on a name or a place that silently does not run)
- record versus code (the decision record says one thing, the code does another)
- checks that stay green when the thing they guard is broken

**What each finding must carry** — ask for these five fields, sorted by
severity times likelihood:

| field | why |
|---|---|
| location | `file:line` |
| input → wrong result | a finding without a failure scenario cannot be judged |
| severity | data loss / wrong behaviour / wrong message / nit |
| **ran it or read it** | a probe that was run outranks a reading |
| direction of the fix | a direction, not a patch |

Ask it to **keep the probe inputs** in its report: round two re-runs them, and
if the reviewer cannot be continued (last section) they are all that survives.

Start the reviewer as a subagent you can send a second message to, and **keep
whatever addresses it** — its id or its name. Round two depends on it. In
Claude Code and claude.ai that is the `Agent` tool to start it and
`SendMessage` to continue it (`SendMessage` may need loading through tool
search first); another harness has its own pair. Being able to read a finished
reviewer's result is not being able to continue it: what counts is that a new
message reaches it and it answers from its earlier work. If neither is
possible, see the last section. A sub-agent that inherits your conversation (a
«fork») is not a cold reviewer, whatever it says about itself. Which tools pass
these tests:
<https://github.com/gongwho/cold-review/blob/main/COMPATIBILITY.md>.

## 2. Judge each finding (you)

Each finding gets exactly one of:

- **taken** — fixed as proposed
- **taken, other fix** — fixed differently; write why
- **rejected** — with the evidence, not «out of scope»

Before rejecting, check the reviewer could see what you are relying on: if it
had no access to a file, its silence about that file is not agreement.

«Ran it» is the reviewer's report, not your observation. And what a subagent
says about itself — that it will not remember, that it cannot run something —
is not evidence either; judge it by what it does.

**Prefer a fix that removes to one that adds.** A new state, rule, flag or
refusal is new surface for round two to find defects in; taking away the
premise the finding stood on usually is not. Measured 2026-12-15, over five
reviews of three decision records: of the defects rounds two and three found,
all but one came from a fix that added something; the one exception was a
removed refusal that had been the only guard on one path. Before adding, ask
whether the finding exists only because of an earlier addition, or of a
capability nobody asked for; before removing, ask what else covers the path
the removed thing guarded.

Show the person the table: finding · verdict · one line of reason. Do not ask
them to approve it unless a verdict is theirs to make (a contract change, a
deployment).

## 3. Round two: the same agent

Send the round-one reviewer a second message, by the id or name you kept — not
a new agent. A finished subagent can normally be continued from its own record.
It still has its own probes and its reading of the code; a new agent starts
from zero and re-reviews instead of checking.

Give it three things: the fix diff, each changed prescription **with its
reason**, each rejection **with its evidence**. Never a bare verdict: «we
rejected H2» invites agreement; «we rejected H2 because the caller already
holds the lock, see `x.py:40`» invites a check.

Ask it three things:

1. Is each finding fixed? Re-run the probe, do not re-read.
2. Does each changed prescription and each rejection hold, on its evidence?
3. **What did the fixes break?** This is where round two earned its keep.

## 4. Round three, and when to stop

- Round two found a new defect at «wrong behaviour» or worse → round three, on
  that defect only, same agent.
- Round three still finds new defects → stop fixing and tell the person the
  design needs another look. Fixes producing fixes is the signal.

## 5. Record it

Every cold review leaves **one line**, and the line is not optional: it is how
reviews are counted, and a review without it counts as never having happened.

- It starts with exactly `cold review:` — lower case, a space, a colon.
- It goes in the **body of the commit that lands the fixes**, on a line of its
  own. If there is a decision record for the change, the same line goes there
  too.
- A review that changed nothing still gets the line, in the commit that records
  the decision it reviewed.
- Where there is no commit — a chat, a document outside version control — the
  line goes at the end of the reviewed document, or of your report to the
  person.
- A round run by a substitute reviewer (last section) says so:
  `round 2 (substitute) new 1, fixed`.

```
cold review: round 1 18 — taken 15, other fix 2, rejected 1 (held in round 2) · round 2 new 2, fixed
```

Keep every count, a zero included (`other fix 0`): a missing field reads as
unknown, not as none. Without a round two, end at round one and say so
(`· round 2 not run`).

Never «N findings, all taken». It erases whether the reviewer was right or
simply never contradicted: five reviews ended «all taken» and none of them
could tell which.

## 6. Report to the person

Sorted by priority or effect, not by the reviewer's order. Each item carries a
recommendation. Lead with what is still open; what was fixed is one line.

## When the reviewer cannot be continued

The exception, not the rule: a harness with no way to message a finished
subagent, or a reviewer started in another session. Imitate «the same
reviewer»: start a new one and paste the full round-one report, probe inputs
included, into its prompt with the three things of §3. It loses the reviewer's
live state; that is why §1 asks for the probe inputs to be written down. It is
also a second reviewer, not the same one: record it as a substitute (§5) and
do not report that the same reviewer checked its own findings.

Where no subagent can be started at all, a fresh chat is the reviewer: give it
the three things of §1, and paste its report back yourself.
