# claude-skills

A curated collection of five Claude skills for 3D explainers, animated diagrams, app building and prompt writing. Each one is packaged so it can be added to Claude (claude.ai or the desktop app) or used in Claude Code.

None of these skills were written by me. Each folder keeps its original license, and the credit for each one goes to its author (see the table and [Credits](#credits)).

## The skills

| Skill | What it does | Original author and source | License |
| --- | --- | --- | --- |
| [teardown](skills/teardown) | Builds an interactive 3D simulator of a real machine (an engine, landing gear, a linkage) as one offline HTML page you can take apart, and can record it to video | [elvarofficial/teardown](https://github.com/elvarofficial/teardown) | MIT |
| [seecode](skills/seecode) | Turns a short JSON spec into an animated, explorable diagram (45 types: architecture, flowchart, sequence, gantt, sankey and more), exported as HTML, SVG, PNG, GIF or MP4 | [Aryanutkarsh/SeeCode](https://github.com/Aryanutkarsh/SeeCode) | MIT |
| [tinycharts](skills/tinycharts) | Draws a process as a hand-drawn, clickable statechart sheet (28 diagram types) | [tunglt1810/tinycharts](https://github.com/tunglt1810/tinycharts), a fan-made remake of [tinycharts by April Zhu](https://april-zhu.com/tinycharts) | PolyForm Noncommercial 1.0.0 (personal and non-commercial use only) |
| [anima](skills/anima) (link only) | Builds and publishes web apps through Anima / Agent Grid, including from a Figma design or by cloning a website | [AnimaApp/mcp-server-guide](https://github.com/AnimaApp/mcp-server-guide) | No license published, so only a link and install steps are kept here |
| [prompt-factory](skills/prompt-factory) | Writes production-ready prompts for any role or task through a 7-question flow, with 69 presets across 15 domains | [alirezarezvani/claude-code-skill-factory](https://github.com/alirezarezvani/claude-code-skill-factory) | MIT |

## How to install

**claude.ai or the Claude desktop app:** download a file from [`dist/`](dist) (for example `seecode.skill`) and upload it in the Skills section of Claude's settings, if your plan and organization allow custom skills.

**Claude Code:** copy a folder into your personal skills folder:

```bash
git clone https://github.com/rvskishore28/claude-skills
cp -r claude-skills/skills/seecode ~/.claude/skills/
```

## What each skill needs

| Skill | Requirements |
| --- | --- |
| teardown | Node.js; on first run `npm install` and `npx playwright install chromium`; `ffmpeg` and Python 3 for video |
| seecode | Node.js; Chrome or Chromium only for image and video exports |
| tinycharts | [Bun](https://bun.sh); Chrome for PNG and GIF exports |
| anima | The Anima / Agent Grid MCP server (`https://api.agentgrid.io/v1/mcp`) and an Anima account |
| prompt-factory | Nothing extra |

## Changes from the originals

- **teardown:** removed the three demo GIFs in `docs/` (14 MB) to keep the package small. They are in the original repository.
- **tinycharts:** added the repository's root `LICENSE` file to the skill folder.
- **anima:** not copied, because its source repository publishes no license; `skills/anima/README.md` has the install steps.
- **prompt-factory:** removed the `outputs/` sample folder and added the repository's root `LICENSE` file.

## Credits

- Teardown by [elvarofficial](https://github.com/elvarofficial), MIT License.
- SeeCode by [Aryanutkarsh](https://github.com/Aryanutkarsh), MIT License.
- Tinycharts skill by [tunglt1810](https://github.com/tunglt1810), PolyForm Noncommercial License 1.0.0; diagram types and look from [tinycharts by April Zhu](https://april-zhu.com/tinycharts). See `skills/tinycharts/NOTICE.md` for third-party notices.
- Anima skill by [Anima](https://github.com/AnimaApp) (linked, not copied).
- Prompt Factory by [Reza Rezvani](https://github.com/alirezarezvani), MIT License.

Collected by [rvskishore28](https://github.com/rvskishore28).
