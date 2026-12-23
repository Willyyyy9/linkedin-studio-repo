# LinkedIn Studio

A Claude skill that takes you from "what should I post?" to a finished LinkedIn post that sounds like you.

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

**Claude Code**

Copy the `linkedin-studio` folder into `~/.claude/skills/`.

## Use

Start with:

> Set up LinkedIn Studio for me

It asks 5 questions, once. After that, just talk to it:

> Give me LinkedIn post ideas

> 2, and make it a carousel

> idea: the bug that took me three days and was one missing line

In Claude Code, your profile is saved to `~/.claude/linkedin-profile.md`, so it works from any folder. In the Claude app, your answers are kept in memory if you have it on, and you get a `linkedin-profile.md` file (idea history, plus your answers if memory is off) to keep in your project or attach to a chat.

## Connect LinkedIn through Buffer (optional)

With [Buffer](https://buffer.com), Claude can read your post stats to improve its ideas, and save posts as drafts.

1. Connect your LinkedIn profile in Buffer.
2. Connect Buffer in Claude's connectors.

Without it, everything else works the same: copy the post and publish it yourself.

## Regular ideas (optional)

Ask Claude to schedule "Give me LinkedIn post ideas" twice a week, if your version supports scheduled tasks.

## Make it yours

The workflow is in [`linkedin-studio/SKILL.md`](linkedin-studio/SKILL.md) and the visual styles are in [`references/visuals.md`](linkedin-studio/references/visuals.md). Change the styles, the number of ideas or the rules as you like.

## License

[MIT](LICENSE). Made by Mohamed Walaa Eldeen.
