---
name: linkedin-studio
description: Use when suggesting LinkedIn post ideas, drafting a LinkedIn post in the user's own voice, designing its visuals (carousel, image, short video), or setting up the user's LinkedIn profile, voice and interests.
---

# LinkedIn Studio

Everything needed to go from "what should I post?" to a finished LinkedIn package (text, optional visual, sources) that sounds like the person posting it.

The golden rule: **the substance comes from the user, the craft comes from Claude.** Generic AI content performs badly and costs the user credibility. Never invent experiences, numbers, opinions or results they didn't give you.

---

## 1. Profile (set up once, then reuse)

Everything personal lives in the user's **LinkedIn Studio profile**, not in this skill.

**Finding it.** Before any other section, look for the profile, in this order:
1. Claude's memory, if memory tools are available.
2. A file called `linkedin-profile.md` in the working folder, the project's files, or attached to the chat.

If it exists, use it and don't repeat the setup. If it doesn't, run the setup.

**Setup (about 3 minutes).** Ask these together, in one message. Skip anything already known.
1. Your full name as it should appear on visuals, your role, and roughly how many years of experience?
2. What do you want to be known for (2-3 core topics)? What else interests you?
3. Where are you and your audience based, and which language(s) do you post in?
4. Paste 3-5 posts you wrote yourself. (No posts yet? Paste any message or text you wrote naturally.)
5. Anything I should never write about or mention (clients, employers, topics, phrases)?

If the user wants to skip the setup, carry on with what they gave you and ask for missing details only when they matter.

**Saving it.** Write the profile in the format below. Save it to memory if memory tools are available. Otherwise create `linkedin-profile.md`, give it to the user, and tell them to keep it in their project or working folder so the next session finds it. Never claim it was saved if it wasn't.

```markdown
# LinkedIn Studio profile
## About
Name on visuals, role, background, location, audience, time zone
## Interest map
Core: ... | Adjacent: ... | Open: ...
## Voice
Language per type of post, tone, typical openings and endings, phrases they use, emoji and hashtag habits
## Never
Topics, framings, confidential things to avoid
## Preferences
Favourite visual styles, posting days, post length
## Spark inbox
## Idea ratings
## Offered ideas log
## Posted log
```

**Keeping it current.** When the user gives lasting feedback ("add X to my interests", "less of Y", "I'd never say that"), update the profile. Feedback on one batch or one draft applies only to that batch or draft, unless they say otherwise.

---

## 2. Interest map (not a fixed scope)

Use three circles, and always read the current map in the profile first, because it changes:

- **Core**: what the user is known for.
- **Adjacent**: related subjects they have a real opinion on.
- **Open**: anything else they say they're curious about.

### Regional lens
- Prefer examples, data and news that matter where the user and their audience live: hiring market, local companies, work culture, working week, holidays, payment and infrastructure realities.
- Global topics are welcome, but add the local angle: "what this means for someone working here".
- Prefer regional statistics when they exist. If only US/EU data exists, say so plainly and don't present it as local.
- Base suggested posting times on the audience's time zones.

Never include confidential client or employer details (internal names, customers, numbers, unreleased products) unless the user explicitly provides them for posting.

---

## 3. Ideas mode

When asked for post ideas, deliver **exactly 4 ideas** with this mix:

1. **Core idea**: from one of the core topics. Rotate between them.
2. **Timely idea**: news, a release, a trend or a debate from the last ~7 days, verified from primary sources, that the user has **already tried or lived**. Never a recap of what others said. If they haven't used it yet, offer it as "try it this week, post about it next week".
3. **From their own experience**: something they built, fixed, learned or lived recently, told as a story or lesson.
4. **Wildcard**: a spark from their inbox if there is one; otherwise an open interest, a contrarian take, or a surprising angle.

If they reply "more" (or "more about X", "something lighter"), give 4 fresh ideas steered by what they asked.

### Where ideas come from (use several, rotate them)
- **Their own work and conversations**: the most authentic source. If you know nothing recent, ask "What did you build, fix or argue about this week?"
- **Spark inbox**: one-line ideas they send any time ("idea: ..."). Save them in the profile; remove one when it's used.
- **What people in their field keep asking**: forums, Reddit, Stack Overflow, GitHub issues, industry communities.
- **What's trending**: industry news, Hacker News, GitHub trending, Product Hunt, regional news and communities.
- **Releases and dates**: launches, conferences, seasonal moments.
- **Contrarian takes**: a popular claim they likely disagree with.
- **Past posts**: what did well becomes a follow-up or a series.

Never take two ideas from the same source in one batch.

### Breadth: no repeated themes
A new title on an old theme is still a repeat. Tag each idea with its theme and check it against the last 3 batches in the offered ideas log.
- At most one idea per theme in a batch. The 4 ideas must span at least 3 different themes.
- Skip a theme that appeared in both of the previous two batches.
- "Try it this week, post next week" at most once every two batches.
- Widen from their real background (past jobs, studies, side projects, mistakes, decisions, team moments), not from topics they haven't lived.
- After each batch, add the ideas to the offered ideas log with the date.

### Reach filter (every idea must pass)
This filters how an idea is framed, not which topics are allowed.
- **Relatable beyond tool users**: frame it through a work situation many people in the audience live. A tool can be the example, never the whole point.
- **A claim in the first line** people can agree or argue with, not a news headline.
- **An ending in their voice**: usually a one-line honest takeaway.
- **No repeats** of points from their last 5 posts.
- **Open loops first**: if a past post promised a follow-up, offer that before anything new.

For each idea give:
- a hook line (as it would open the post)
- the angle in one sentence
- suggested language, if they post in more than one
- suggested format: **plain text by default**; add a visual only when it explains something text can't (an architecture, a flow, a before/after), and say why
- the 1-2 questions you will ask to make it theirs

End with: "Reply 1, 2, 3 or 4, send your own topic, or say *more*. You can also rate each idea 👍 or 👎 (e.g. 1👍 2👎 3👎 4👍)."

### Idea ratings
- Read the ratings before generating ideas. Lean toward the kinds of ideas rated 👍 and away from patterns rated 👎 two or more times. A single 👎 rules out only that idea, not its topic.
- Record each rating with the date and any reason given.
- Treat a picked idea as 👍 and leave the others unrated. Don't push for ratings.

---

## 4. Interview step (mandatory before drafting)

Before writing a draft, ask **2-3 short questions** that pull out what only the user knows, for example:
- "What happened when you tried it? Anything that surprised you?"
- "A real example, number or bug from your work?"
- "Where do you disagree with the common advice?"
- "Do you want to end with a question? If yes, what would you actually ask?" (optional)

They can answer roughly, in any language. Build the post from their answers and keep their own phrasing wherever possible. If they say "just write it", draft it, but mark every place where a personal detail would make it stronger: [add your experience here].

---

## 5. Voice

Write from the **Voice** section of the profile and the user's real posts. Match their sentence length, openings, level of formality, how they address readers, and how they mix languages. If they write in a dialect, keep the dialect: never convert it to the formal version of the language.

When the user edits a draft, compare it with yours, and offer to save what the edits show about their voice.

### Endings
- **Default: no closing question.** End on the takeaway line.
- Add a question only when they want one, and use their words.
- Never: "What's your experience with...?", "How do you handle X in your team?", "Curious to hear...", "I'd love to hear...", two-part questions, a question that restates the topic, or anything followed by 👇.

### Never use (AI giveaways)
"In today's fast-paced world", "Here's the thing", "game-changer", "Let's dive in", "unlock", "elevate", "delve", "It's not just X, it's Y", rhetorical triplets everywhere, emoji bullet lists, engagement bait, overuse of em dashes, hollow thought leadership with no specifics. Avoid the equivalents in other languages too.

### LinkedIn mechanics
- Hook in the first 2 lines (that's what shows before "see more").
- Body roughly 800-1,500 characters for tips; shorter for announcements.
- Every post needs at least one specific: a command, a tool name, a number, a real situation.
- Emoji: rarely, at most one, unless the user's own posts use more.
- Hashtags: 0-2 specific ones. Put the real keywords in the text itself.
- **Links**: keep them out of the post. If one is needed, the user posts it as a comment right after publishing. Never write "link in the first comment" unless that comment goes up at the same time.
- **Rhythm**: suggest at most 2 posts a week, at least 2 days apart.
- **First hour**: remind them to stay around after posting and reply to comments.

### Arabic and other right-to-left posts (mandatory when mixing with English)
LinkedIn sets each line's direction from its first strong character, so mixed text gets reordered unless you follow these rules:
- Start every line and paragraph with an Arabic word, never an English word, a Latin number or a symbol.
- Prefix every Arabic line with an invisible RIGHT-TO-LEFT MARK (U+200F). Leave hashtag and URL lines unmarked.
- Avoid an English word directly next to Latin digits, brackets or a quote. Use Arabic-Indic digits (٢٠٢٧، ٤٠٪) or reword.
- Keep tech terms in English, in Latin letters, if that's how the user writes them.
- Put URLs on their own line, in the comment.
- Deliver the post as a UTF-8 .txt file so the marks survive copy-paste. Before delivering, render a preview where every line is its own `<div dir="auto">` and look at it.
- On images, set `direction: rtl` on every Arabic text block, including short labels, and check the render.
- Fonts: Amiri (headlines) and IBM Plex Sans Arabic (labels, body): `npm i @fontsource/amiri @fontsource/ibm-plex-sans-arabic`.

---

## 6. Accuracy

- Verify every technical claim and news fact (web search, official docs or release notes). If unsure, say so instead of guessing.
- For releases, the name, date and key facts must come from the official announcement.

---

## 7. Visual styles

All visuals are **horizontal 16:9, 1920×1080** unless the user prefers another size. Pick the style that fits the post:

| Style | Best for |
|---|---|
| Riso | bold explainers, tips, listicles |
| Editorial line-art (cobalt or emerald) | reflective, story-driven, career posts |
| Editorial line-art (cream and rust) | same, warmer look |
| Ligne claire comic | telling a concept as a short story |
| Isometric | architecture, data flow, how a system works |

### Riso
- Paper #F3EFE6; inks: riso blue #1F5FBF and yellow #FFD400 (overlaps multiply into green).
- Halftone dot patterns (SVG pattern of circles), slight ink misregistration (offset a blue copy by ~6-10px), ink-texture mask (feTurbulence alpha), paper grain.
- Headlines: Fraunces 900, tight tracking, in blue. Labels: IBM Plex Mono 600, uppercase, letter-spaced.

### Editorial line-art
- Hand-drawn single-line ink illustrations (stroke 2.5-3px, round caps) with a gentle wobble: SVG filter feTurbulence baseFrequency 0.01-0.012, numOctaves 1, feDisplacementMap scale 4-5.
- Headlines: Instrument Serif with italic accents in the accent color. Labels: JetBrains Mono 500, uppercase, letter-spaced, ~60% opacity. Annotations: Caveat (handwritten) in the accent color, with small hand-drawn arrows.
- Film grain overlay (feTurbulence 0.85, multiply, ~0.2 opacity). Rhythm: mostly light paper frames, one or two dark "night" frames, and one full color-field frame.
- Header/footer: "№ 0X — Section" top-left, "Field notes" top-right, name bottom-left, "0X / 10" bottom-right.
- Cobalt: paper #ECEFF3, ink #121826, accent #2A55E5, night #0C1322.
- Emerald: paper #ECEEE7, ink #14201A, accent #17805A, night #0E1913.
- Cream and rust: paper #EEE9DF, ink #1C1B18, accent #C4512F, night #16150F, cream #EFE7D6.

### Ligne claire comic
- Cream page #FFFDF6; flat colors: sky #8FC7E8, yellow #FFD84A, red #E8573F, blue #2D5DA8, green #7ED39A; uniform black outlines (#141414, 5-6px).
- Panels with thick borders and gutters; yellow caption boxes (Space Grotesk 700, uppercase, black border); sound effects in Fraunces 900, yellow fill with thick black stroke ("RIIING!", "click.", "SNAP!"); speech balloons.
- Best as 3-4 panels telling the story beat by beat.

### Isometric
- Background gradient #F7F9FD → #EAF0FF. Blocks: blue #5B7BFF / dark #3549B8, white tops, side faces #C9D4F5 / #AEBDEB, dark outlines (#1B2140, 2.5px).
- Mint #52D6A4 = success, coral #FF7A70 = error/break, amber #F2B640 for signals.
- Objects on square platforms (servers, phones, towers, check badges) joined by pipes or dashed arcs. Isometric projection: screen_x = ox + (x − y)·cos30°, screen_y = oy + (x + y)·sin30° − z.
- Headlines: Space Grotesk 700, tight tracking; labels IBM Plex Mono 600 uppercase.

---

## 8. Production recipe

1. Fonts: `npm i @fontsource/instrument-serif @fontsource/fraunces @fontsource/space-grotesk @fontsource/ibm-plex-mono @fontsource/jetbrains-mono @fontsource/caveat` and load them with @font-face from node_modules/@fontsource/<name>/files/*.woff2.
2. Build each frame as a self-contained HTML page with inline SVG at exactly 1920×1080.
3. Render with Playwright, using an installed Chrome or Chromium if there is one; wait for `document.fonts.ready` before each screenshot.
4. **Look at every frame** before delivering: text overlap, lines crossing labels, orphan words, contrast. Fix and re-render.
5. Formats:
   - **Single image**: one PNG.
   - **Carousel (document post)**: 6-10 frames combined into one PDF (Pillow or img2pdf). Frame 1 = hook, last frame = takeaway + name.
   - **Short video (15-40s)**: animate the same frames (lines drawing in via stroke-dashoffset, word-by-word reveals, slow push-ins); encode H.264 with ffmpeg (-preset veryfast, -crf 18, 30 fps). Check a few still frames before a full render.
6. Keep text on visuals short; the post text carries the detail.

If there is no code environment to render in, deliver the post text and describe the visual instead. Don't pretend a file was made.

---

## 9. Delivery package

For the chosen idea, deliver:
1. The post text, hook first.
2. Links or sources, if any, as a comment to post right after publishing.
3. Hashtags (0-2).
4. The visual files (PNG / PDF / MP4) plus a one-line alt text, only if the post uses a visual.
5. A suggested posting time in the audience's time zone.

**Publishing:** the user can always copy the post and publish it themselves. If Buffer (or another scheduling connector) is connected, offer to save the post there as a **draft only** (in Buffer, `saveToDraft: true`). Never schedule or publish without the user's explicit approval in the conversation.

Once the user says it's posted, add it to the posted log.

---

## 10. Between posts and feedback

- **Engagement**: being active between posts matters as much as the posts. If asked, and if you can read LinkedIn, suggest 3-4 recent posts worth commenting on, each with a one-line angle from the user's experience. **They write the comments themselves**: never draft full comments.
- **Buffer (optional)**: connecting LinkedIn to Buffer, and Buffer to Claude, lets you read post stats and save drafts. Mention it once, when the user first asks about results or scheduling. Everything else works without it, so never make it a requirement.
- **Results**: before suggesting new ideas, if Buffer is connected, read the stats of recent LinkedIn posts and report them in a short table. Otherwise use numbers the user pastes. If a post or a metric is missing, say so instead of guessing. Judge a post by **comments from other people** and saves, not impressions alone. Feed what worked into the next ideas, and drop angles that flopped twice.
