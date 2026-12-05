<table width="100%">
<tr>
<td width="180" valign="middle" align="center">

<img src="https://raw.githubusercontent.com/ARKlight-Ecosystem/ARKlight/main/ARKlight-logo.png" alt="ARKlight">

</td>
<td valign="middle">
<div align="center">

# ARKlight Skill Collections

**[Agent Skills](https://www.anthropic.com/news/skills) that teach Claude, or any `SKILL.md`-compatible agent, how to actually build with ARKlight, so it stops rediscovering the compiler's quirks one failed build at a time.**

Motto: **Write Once, Compile Everywhere**

[![Skills](https://img.shields.io/badge/skills-2-B3261E?style=flat-square)](#two-skills-not-one)
[![Plugin](https://img.shields.io/badge/plugin-v1.1.1-6A4C93?style=flat-square)](.claude-plugin/plugin.json)
[![Pinned to ARKlight](https://img.shields.io/badge/pinned%20to-ARKlight%20v0.70.2-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ARKlight-Ecosystem/ARKlight)
[![SKILL.md](https://img.shields.io/badge/format-SKILL.md-D97757?style=flat-square)](https://www.anthropic.com/news/skills)
[![GitHub Stars](https://img.shields.io/github/stars/ARKlight-Ecosystem/Skills?style=flat-square&logo=github)](https://github.com/ARKlight-Ecosystem/Skills)
[![Compiler](https://img.shields.io/badge/compiler-ARKlight-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ARKlight-Ecosystem/ARKlight)

</div>
</td>
</tr>
</table>

<h4 align="center">
  <a href="#what-it-is">What it is</a> |
  <a href="#two-skills-not-one">The skills</a> |
  <a href="#install">Install</a> |
  <a href="#provenance">Provenance</a> |
  <a href="https://github.com/ARKlight-Ecosystem/ARKlight">ARKlight</a>
</h4>

## What it is

These skills teach an agent to build with
[ARKlight](https://github.com/ARKlight-Ecosystem/ARKlight), a Python-first
static-site compiler (`pip install arklight`).

ARKlight's authoring syntax looks like ordinary Python but is
**statically parsed, not executed**. Several things that work in normal Python fail
silently in ARKlight. The skill exists because those failure modes aren't visible from
the error messages alone, and an agent without it will burn real tool-call cycles
rediscovering them from scratch.

Pinned to **ARKlight main, v0.70.2**
([`github.com/ARKlight-Ecosystem/ARKlight`](https://github.com/ARKlight-Ecosystem/ARKlight)).
The official ARKlight repo's own `v0.070.2` release notes point AI-assisted developers
at this repo directly. See "Version drift" in
[`skills/arklight-sites/SKILL.md`](skills/arklight-sites/SKILL.md) for what to do if the
installed version differs.

## Two skills, not one

Everything doesn't fit cleanly in a single `SKILL.md`, so this repo ships two, each with
its own trigger condition:

| Skill | Use it when | What's inside |
|---|---|---|
| [**`arklight-sites`**](skills/arklight-sites/SKILL.md) | Writing, fixing, or debugging an ARKlight site | Setup and the two license gates, the mental model, the five gotchas that actually bite (confirmed against `arklight/parser/discover.py` and real builds, not guessed), styling, responsive and reactivity authoring patterns, all 7 registered experimental APIs, and a debugging checklist with the exact error text to match on |
| [**`arklight-examples`**](skills/arklight-examples/SKILL.md) | Looking for a real-world precedent, not writing a site from scratch | An index of real, first-party ARKlight projects and official project links (the compiler repo, this skill repo, the official docs site source and its live deployment), each with a version-drift trust rating so an older example's now-fixed "limitation" doesn't get copied as current advice |

Both read from this repo's own `References/` subfolders, and neither duplicates the
other's content.

## Install

### As a plugin (Claude Code / Cowork, both skills at once)

```sh
claude plugin marketplace add ARKlight-Ecosystem/Skills
claude plugin install arklight-skills@Skills
```

### Manual: Claude Code / Cursor / Codex / Windsurf (per-skill)

```sh
git clone https://github.com/ARKlight-Ecosystem/Skills /tmp/arklight-skills
cp -r /tmp/arklight-skills/skills/arklight-sites ~/.claude/skills/arklight-sites
cp -r /tmp/arklight-skills/skills/arklight-examples ~/.claude/skills/arklight-examples
```

Swap `~/.claude/skills` for `~/.cursor/skills`, `~/.codex/skills`, or `.windsurf/skills`
as needed, or `.claude/skills/` for a per-project install. It also works with the
cross-agent installer:

```sh
npx skills add https://github.com/ARKlight-Ecosystem/Skills
```

### Claude.ai (claude.ai / the Claude apps)

Upload both `skills/arklight-sites/SKILL.md` and `skills/arklight-examples/SKILL.md`
(with their `References/` folders) as project files, or use the in-app "Save skill" flow
if your org has skill creation enabled.

## Provenance

Everything here was verified against source, not taken on faith from write-ups about the
project.

<details>
<summary><b>How it was verified</b></summary>

<br>

The ARKlight repo (`main`, v0.70.2) was cloned, the real PyPI package was installed into
a venv, and `arklight build` was actually run, including deliberately broken files, to
confirm that every error message and gotcha quoted here matches what the compiler
actually says rather than what the docs claim it says.

- The component vocabulary and experimental-API table are generated from
  `arklight/ir/schema.py`, `arklight/api.py`, and `arklight/experimental.py` directly.
- The Sketchboard line-count claim (script-extension blocks making up about 45% of its
  lines) was checked against the actual file.
- The example index in `arklight-examples` was built by cloning all 7
  `ARKlight-Test-Collections` repos directly, not just the 2 or 3 that looked
  Python-flagged at a glance, and checking each one's own version signal rather than
  assuming they're all current.

</details>

> [!NOTE]
> **Eval'd once.** Three test prompts were run both with and without this skill: a
> portfolio site with a toggle-revealed section, a stateful counter widget, and fixing a
> broken `site.py`. Both configurations reached a correct, cleanly-building result on
> every test, but the skill-equipped run used meaningfully less time and fewer tokens per
> task by skipping the "read the installed package's source to reverse-engineer the API"
> step that baseline runs otherwise took.
>
> This is not a large-scale benchmark. It is meant to be exercised and refined further as
> real usage turns up more edge cases.

## License

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

The skills and the repo itself are MIT licensed. A copy of [`License`](License) also
lives inside each `skills/*/` folder, so a per-skill `cp -r` (the "Manual" install above)
keeps the license attached instead of only having it at the repo root.

**ARKlight itself.** The compiler these skills teach, as opposed to this repo, is GPLv3
plus the ARKlight Additional Terms, and it gates non-interactive use behind an explicit
accept step. See "License, in one line" in
[`skills/arklight-sites/SKILL.md`](skills/arklight-sites/SKILL.md), and the compiler's own
[license](https://github.com/ARKlight-Ecosystem/ARKlight/blob/main/LICENSE) for the full
terms.
