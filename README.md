# cold-review

An [Agent Skill](https://agentskills.io/specification) for reviewing a design,
a diff or a decision record **with a reviewer that has none of your reasoning**
— and then sending **the same reviewer** your fixes, so it can tell you what
the fixes broke.

A review that hears your conclusions confirms them. A review that runs once
cannot see what your fixes broke. Measured once: round one found 18 problems,
17 were fixed, and round two — the same reviewer, handed the fixes — found two
new defects that the fixes had made.

The whole method is one file: [`skills/cold-review/SKILL.md`](skills/cold-review/SKILL.md).

## Install

The skill is one folder, `skills/cold-review/`. Every tool below documents a
directory it loads skill folders from, so copying the folder there always
works; the plugin and upload routes are conveniences on top. Tools are in
alphabetical order. Each route is taken from that tool's own documentation;
COMPATIBILITY.md says which ones have been tested.

**ChatGPT** (Business, Enterprise, Healthcare and Edu workspaces that allow
skill uploading; see
[Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)):
download `cold-review.zip` from the [latest release](../../releases/latest),
then open Plugins → Skills → Add → *Upload from your computer* and upload it.
To update, upload the newer ZIP. A workspace admin can instead import this
repository as a plugin marketplace (Admin Console → Plugins → Add →
*Import marketplace*; it reads `.agents/plugins/marketplace.json`; see
[Importing plugin marketplaces from GitHub](https://help.openai.com/en/articles/20001504-importing-and-syncing-plugin-marketplaces-from-github)).

**Claude Code** (as a plugin; updates only when you ask):

```
/plugin marketplace add gongwho/cold-review
/plugin install cold-review@cold-review
```

Pin a release instead of following the default branch:
`/plugin marketplace add gongwho/cold-review#v1.0.0`. Update with
`/plugin marketplace update cold-review`. Or copy the folder into
`.claude/skills/` (one project) or `~/.claude/skills/` (every project).

**claude.ai**: download `cold-review.zip` from the
[latest release](../../releases/latest) and upload it as a skill (Settings →
Capabilities must have code execution on; see
[Using Skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude)).
To update, upload the newer ZIP.

**Codex** (as a plugin; updates only when you ask):

```
codex plugin marketplace add gongwho/cold-review
codex plugin add cold-review@cold-review
```

Pin a release instead of following the default branch:
`codex plugin marketplace add gongwho/cold-review --ref v1.0.0`. Update with
`codex plugin marketplace upgrade cold-review`. Or copy the folder into
`.agents/skills/` (one repository) or `~/.agents/skills/` (every repository);
see [Codex skills](https://developers.openai.com/codex/skills).

**Antigravity** (as a plugin; the CLI `agy` replaced Gemini CLI for unpaid,
Google One, Google AI Pro and Ultra users on 2026-06-18):

```
agy plugin install https://github.com/gongwho/cold-review
```

Plugins installed in the Antigravity app show in the CLI too. Or copy the
folder into `.agents/skills/` (one workspace), or `~/.gemini/config/skills/`
or `~/.agents/skills/` (every workspace); see
[Plugins](https://antigravity.google/docs/plugins) and
[Skills](https://antigravity.google/docs/skills).

**Cursor** (2.4 and later; see the
[2.4 changelog](https://cursor.com/changelog/2-4)): copy the folder into
`.cursor/skills/` (one project) or `~/.cursor/skills/` (every project).

**Gemini CLI** (as an extension; this repository carries
`gemini-extension.json`):

```
gemini extensions install https://github.com/gongwho/cold-review --ref v1.0.0
```

Update with `gemini extensions update cold-review`. Or copy the folder into
`.gemini/skills/` or `.agents/skills/` (one workspace), or `~/.gemini/skills/`
or `~/.agents/skills/` (every workspace); see
[Gemini CLI skills](https://geminicli.com/docs/cli/skills/) and
[extensions](https://geminicli.com/docs/extensions/reference/).

**GitHub Copilot** (Copilot CLI, the cloud agent, and agent mode in VS Code,
Visual Studio and JetBrains IDEs; see
[About agent skills](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills)):
copy the folder into `.github/skills/` or `.agents/skills/` (one repository),
or `~/.copilot/skills/` (personal). In VS Code you can instead run
*Chat: Install Plugin from Source* with this repository's URL; it reads the
root `plugin.json`.

**Grok Build** (xAI's terminal agent, `grok`): copy the folder into
`.grok/skills/` (one project) or `~/.grok/skills/` (every project). It also
reads this repository's `.claude-plugin/` manifests, so
`grok plugin marketplace add gongwho/cold-review` followed by
`grok plugin install` from that marketplace is a plugin route; see its
[skills, plugins and marketplaces](https://docs.grok.com/build/features/skills-plugins-marketplaces)
documentation.

**Any other agent that reads Agent Skills**: copy the folder where it loads
skills. The skill needs two things from the harness — starting a sub-agent
without your conversation, and sending it a second message after it
finished — and says what to do when the second is missing.

## Does it work in my tool?

See [COMPATIBILITY.md](COMPATIBILITY.md): a three-minute test you can run, and
a table of results, each row marked as measured by the maintainer or reported
by a user. Untested is said, not implied. Reports are welcome through the
*Compatibility report* issue form.

## Versions

Releases are tags (`vX.Y.Z`); the version in `plugin.json` (the portable
[Agent Plugins](https://agent-plugins.org/) manifest), in
`.antigravity-plugin/plugin.json`, `.claude-plugin/plugin.json` and
`gemini-extension.json` moves with them. Nothing here
updates itself.

## License

MIT — see [LICENSE](LICENSE).
