# treeshakeprose

A writing skill for AI coding agents. A tree shaker drops every module nothing imports. treeshakeprose does the same to prose: a sentence ships only if the reader needs it.

Text written with it puts the point first. It uses short paragraphs, prose for reasoning, and bullets for parallel items. It names the real function, flag, or number instead of describing it. It has none of the usual AI tells: not-X-but-Y contrasts, one-line closers, forced triads, dashes everywhere, bold list labels, inflated words, or chatbot wrappers.

It works for docs, READMEs, RFCs, PR descriptions, commit messages, notes, status reports, and replies.

## What's in it

```text
skills/treeshakeprose/
  SKILL.md                       the rules and the editing process
  references/ai-tells.md         26 AI-writing patterns, with before and after examples
  references/elements-of-style.md  Strunk (1918), for grammar and usage questions
```

The agent loads `SKILL.md` when it writes or edits prose. It reads the two reference files only when it needs them.

## Install

### Claude Code

As a plugin:

```bash
claude plugin marketplace add javid-gulamaliyev/treeshakeprose
claude plugin install treeshakeprose@treeshakeprose
```

Or copy the skill folder into your personal skills (all projects) or one project's skills:

```bash
git clone https://github.com/javid-gulamaliyev/treeshakeprose
cp -r treeshakeprose/skills/treeshakeprose ~/.claude/skills/        # all projects
cp -r treeshakeprose/skills/treeshakeprose .claude/skills/          # this project only
```

### Codex, Cursor, GitHub Copilot, Gemini CLI, and others

The [skills CLI](https://github.com/vercel-labs/skills) detects your agents and installs into each one's skills folder:

```bash
npx skills add javid-gulamaliyev/treeshakeprose
```

To install by hand, copy `skills/treeshakeprose` into the folder your tool reads:

| Tool | All projects | One project |
|---|---|---|
| Codex | `~/.agents/skills/` | `.agents/skills/` |
| Cursor | `~/.claude/skills/` or `~/.codex/skills/` | `.cursor/skills/` or `.agents/skills/` |
| GitHub Copilot (VS Code, CLI) | `~/.copilot/skills/` | `.github/skills/` |
| Gemini CLI | `~/.gemini/skills/` | `.gemini/skills/` |

These paths are current as of December 2026. If your tool doesn't pick up the skill, check its skills documentation for the current folder.

### Tools without skill support

Paste the body of `SKILL.md` (everything below the front matter) into the tool's standing instructions. Examples are `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md`, a Cursor rule, or a system prompt. Remove the two links to `references/`, or copy those files next to it.

## Use

Most agents load the skill on their own when they write prose. To call it directly, name it in a prompt:

```text
Use treeshakeprose to write the PR description.
Run treeshakeprose on docs/architecture.md.
```

In Claude Code, `/treeshakeprose` also works.

When it edits an existing file, it changes prose only. Code, commands, paths, front matter, and link targets stay as they are. If you give it a sample of your own writing, it matches your voice over its defaults.

## Credits and license

treeshakeprose merges six sources:

- The AI-tell catalog is adapted from [humanizer](https://github.com/blader/humanizer) by Siqi Chen (MIT).
- The document-mode and sentence rules are adapted from the [pstack technical-writing skill](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan (MIT).
- The hedge-preservation rules and the strict mode for text that programs and agents parse are adapted from [asd-ste100-skill](https://github.com/danyuchn/asd-ste100-skill) by Dustin Yuchen Teng (MIT).
- The composition rules come from William Strunk Jr.'s *The Elements of Style* (1918, public domain).
- The ideas, outline, and details layers and the rules for choosing details are adapted from Prashanth Rao's [A framework for technical writing in the age of LLMs](https://thedataquarry.com/blog/a-framework-for-reading-and-writing/).
- The paragraph, list, code, and emphasis rules are my own.

MIT. See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
