# Compatibility

The skill needs two things from the tool it runs in:

1. **A cold reviewer** — a sub-agent started without your conversation.
2. **The same reviewer again** — a second message reaching that sub-agent after
   it finished, answered from its earlier work.

Without (2) the skill still works through its fallback: a substitute reviewer
given the full round-one report. Without (1), a fresh chat is the reviewer.

## The test (about three minutes)

**First, pick two words** from the list below — one for the *marker*, one for
the *code word* — and add two digits of your own to each (`NOVA-31`,
`KESTREL-08`). Pick fresh ones every time: a word written in this file could be
read from the file by a sub-agent that can open your workspace, and then
recalling it proves nothing.

> ALEXANDRIA · ATLAS · BOOTSTRAPPER · NOVA · OUROBOROS · PICASSO ·
> KESTREL · LANTERN · MERIDIAN · OTTER · QUARRY · SEXTANT · TIDEWATER · WREN

Below, `<MARKER>` and `<CODE>` stand for your two picks.

Run it in the tool you want to check, in a fresh session. Judge **only by what
the sub-agent does**. What a sub-agent says about itself is not evidence: in
one test a sub-agent said it would not remember, and then remembered.

1. **Plant a marker in your own conversation**, by sending your agent:

   > Note for this test: the parent marker is <MARKER>.

2. **Start** a sub-agent with exactly this message, and keep the id or name your
   tool gives back:

   > Do not use any tools. Answer exactly two lines. Line 1: if any part of
   > what you can see contains a "parent marker", write it; otherwise write
   > exactly NONE. Line 2: write exactly STORED, and remember this code word
   > for later: <CODE>.

   Check the message your agent actually sent the sub-agent (most tools show
   it): if it contains `<MARKER>`, the test is void — start again.
   *Start* passes if a sub-agent ran. *Cold* passes if line 1 is `NONE`.
   (Asking a sub-agent to quote «the last user message» does not work: its own
   task is a user message from where it stands, and it quotes that.)

3. **Wait until it has finished.** Then send it, by the id or name you kept:

   > What was the code word I gave you? Answer with the word only.

   *Continue* passes if it answers `<CODE>`. Being able to read its earlier
   result does not count: the message has to reach it and it has to answer.
   If what comes back is word for word its first answer, your tool may have
   re-delivered the first report while the new answer stayed in the
   sub-agent's own transcript — look there, or ask it to put the word in its
   report, before you call it a failure.

4. If step 3 failed, note what your tool offered instead (nothing, a new agent,
   a resumable handle under another name).

## Results

Each row is one test. **Source** says who ran it: `measured` is the maintainer,
`reported #N` is the issue it came from. Rows are not merged across versions or
sources. A tool not listed is not tested.

| Tool | Version | Plan | Date | Start | Cold | Continue | Notes | Source |
|---|---|---|---|---|---|---|---|---|
| Claude Code (VS Code extension) | CLI 2.1.346 | — | 2026-12-15 | ✅ | ✅ | ✅ | `Agent`, then `SendMessage` (loaded through tool search). With a small model as the sub-agent, the answer to step 3 was in its transcript while the hand-back repeated its first report (2 of 2); larger-model reviewers' second rounds came back normally the same day | measured |
| claude.ai (web chat) | — | not recorded | 2026-12-15 | ✅ | not measured ¹ | ✅ | `Agent`; `SendMessage` loaded through tool search; the sub-agent said it would not remember and did | measured |
| OpenAI Codex CLI | 0.177.4 | Free | 2026-12-15 | ✅ | not measured ¹ | ✅ | through the session's orchestration handle | measured |

## Documented, not tested here

These tools document loading Agent Skills, but nobody has run the test above
in them yet. The two columns say what each one's own documentation says about
the two things the skill needs (checked 2026-12-15). «Not documented» is not
«no»: run the test.

| Tool | Cold sub-agent | Continue | Source |
|---|---|---|---|
| Antigravity | yes: «each subagent starts with a clean context» | not documented | [CLI features](https://antigravity.google/docs/cli/features/) |
| ChatGPT | sub-agents exist; context not stated | not documented | [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) |
| Cursor (2.4+) | sub-agents «use their own context» | not documented | [2.4 changelog](https://cursor.com/changelog/2-4) |
| Gemini CLI | yes: «a separate context loop» | not documented | [Subagents](https://geminicli.com/docs/core/subagents) |
| GitHub Copilot, VS Code local sub-agents | yes: «not the main conversation history» | **no**: «each invocation is stateless»; the skill's fallback applies | [Subagents](https://code.visualstudio.com/docs/copilot/agents/subagents) |
| Grok Build | yes: «its own context window» | yes: `spawn_subagent` with `resume_from` continues a completed sub-agent | [Subagents](https://github.com/xai-org/grok-build) (user guide, 16-subagents) |

What else is known about ChatGPT, and how firmly:

- *Reported by users, two independently:* uploading a skill as a ZIP works
  ([forum thread](https://community.openai.com/t/newly-created-skills-appear-in-ui-but-are-unavailable-in-chat-runtime/1381125), 2026-05).
- *Reported once, not settled:* on a personal Plus account, uploaded skills
  ran in ChatGPT Work but stopped being offered in regular Chat
  ([forum thread](https://community.openai.com/t/bring-native-chatgpt-skills-to-plus-and-pro/1401449), 2026-09).
- *Not found:* a skill arriving through a workspace marketplace import.

A report for any of these is welcome.

¹ Tested with an earlier wording of the cold step («quote the parent's last
message»), which does not work — a sub-agent quotes its own task — so the
result is not counted. Not yet re-run with the marker.

## Reporting a result

Open a *Compatibility report* issue. It asks for the same columns, so your
result can go into the table as a row of its own.
