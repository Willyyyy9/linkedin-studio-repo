# LinkedIn Studio

A skill for Claude, Codex and other AI agents that takes you from "what should I post?" to a finished LinkedIn post that sounds like you.

I built it for my own LinkedIn. This is the same workflow, with my personal details replaced by a short setup that learns yours.

## What it does

- **Suggests 4 post ideas** at a time, based on your topics, your experience and recent news
- **Interviews you** with 2-3 short questions before writing, so the story is yours and not invented
- **Writes in your voice**, learned from posts you wrote yourself
- **Designs visuals** when they help: images, PDF carousels and short videos, in 5 saved styles
- **Handles Arabic + English posts**, so mixed text isn't scrambled on LinkedIn
- **Learns what you like** when you rate ideas 👍 or 👎

It never publishes anything without your approval.

## Install

**Claude app**
1. Download [linkedin-studio.zip](linkedin-studio.zip).
2. Upload it as a custom skill. [Claude's guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude) shows where.

**Claude Code, Codex, Cursor, Gemini CLI and other agents**

With [Node.js](https://nodejs.org) installed, run:

```bash
npx skills add Willyyyy9/linkedin-studio-repo -g
```

This uses the open-source [skills CLI](https://github.com/vercel-labs/skills). To install for one tool only, add `-a`, for example `-a claude-code` or `-a codex`.

To install by hand, copy the `linkedin-studio` folder into your tool's skills folder. For Claude Code, that is `~/.claude/skills/`.

## Use

Start with:

> Set up LinkedIn Studio for me

It asks 5 questions, once. After that, just talk to it:

> Give me LinkedIn post ideas

> 2, and make it a carousel

> idea: the bug that took me three days and was one missing line

In tools that can access your files, such as Claude Code and Codex, your profile is saved to `~/.linkedin-studio/profile.md`, so it works from any folder and is shared between tools. A profile from an earlier version (`~/.claude/linkedin-profile.md`) is copied over the first time you use the skill. In the Claude app, your answers are kept in memory if you have it on, and you get a `linkedin-profile.md` file (idea history, plus your answers if memory is off) to keep in your project or attach to a chat.

## Connect LinkedIn through Buffer (optional)

With [Buffer](https://buffer.com), your assistant can read your post stats to improve its ideas, and save posts as drafts.

1. Connect your LinkedIn profile in Buffer.
2. Connect Buffer to your AI tool: in Claude, through connectors; in other tools, through their MCP settings, if supported.

Without it, everything else works the same: copy the post and publish it yourself.

## Regular ideas (optional)

Ask your assistant to schedule "Give me LinkedIn post ideas" twice a week, if your tool supports scheduled tasks.

## Make it yours

The workflow is in [`linkedin-studio/SKILL.md`](linkedin-studio/SKILL.md) and the visual styles are in [`references/visuals.md`](linkedin-studio/references/visuals.md). Change the styles, the number of ideas or the rules as you like.

## License

[MIT](LICENSE). Made by Mohamed Walaa Eldeen.
