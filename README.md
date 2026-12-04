# Creative strategy skills for Meta ads

Agent skills for creative strategists who make Facebook and Instagram ads:
competitor research, personas, hooks and angles, ad concepts and creative audits, each backed by real ads from the
[Ad Swipe File ad library](https://adswipefile.com/?utm_source=github&utm_medium=referral&utm_campaign=creative-strategy-skills).

Ask Claude, ChatGPT, Codex or Cursor for a creative strategy and the agent
searches the library, reads the ads and writes from them, with a link to every
ad it cites.

## Install

With [skills.sh](https://skills.sh), in any agent it supports (Claude Code,
Codex, Cursor and others):

```bash
npx skills add adswipefile/creative-strategy-skills
```

Or copy a folder from `skills/` into your agent's skills directory
(`~/.claude/skills/` for Claude Code).

## Connect the ad library

The skills read the Ad Swipe File ad library through its MCP server, so connect
it once:

```bash
claude mcp add --transport http adswipefile https://adswipefile.com/api/mcp
```

On claude.ai or ChatGPT, add `https://adswipefile.com/api/mcp` as a custom
connector. Other clients: [MCP setup](https://adswipefile.com/docs/mcp?utm_source=github&utm_medium=referral&utm_campaign=creative-strategy-skills).
Connecting opens a browser sign-in to your Ad Swipe File account
([plans](https://adswipefile.com/pricing?utm_source=github&utm_medium=referral&utm_campaign=creative-strategy-skills)).

Prefer one install for the skills and the connection? The
[Ad Swipe File plugin](https://github.com/adswipefile/adswipefile-plugin) ships
both for Claude Code, ChatGPT, Codex, Cursor and Grok.

## The skills

Start with `creative-strategy`: it routes research, ideas, making, review and
learning to the right skill.

| Skill | What it does |
| --- | --- |
| [`audit-ad-creative`](skills/audit-ad-creative/SKILL.md) | Audit one ad creative (yours or a library reference) from a stranger scrolling at speed, returning a short ranked note where every problem ends in a fix. |
| [`clone-winning-ad`](skills/clone-winning-ad/SKILL.md) | Clone one winning ad for your brand as a variant matrix (hook swap, format swap, language, your niche) from its remix spec, filed as one brief. |
| [`competitor-ads`](skills/competitor-ads/SKILL.md) | Summarize what ads one competitor runs on Ad Swipe File (formats, hooks, angles, offers, landing pages) with a link to every cited ad. |
| [`competitor-landscape`](skills/competitor-landscape/SKILL.md) | Compare the top 10 most-shown ads of every followed brand on Ad Swipe File side by side (persona, format, angle, hook, offer, landing page) with linked ads. |
| [`concepts-by-tomorrow`](skills/concepts-by-tomorrow/SKILL.md) | Build a batch of ad concepts on a deadline (10 by default) for one brand or client from niche and competitor winners, each filed as a brief. |
| [`creative-sprint`](skills/creative-sprint/SKILL.md) | Run a full paid social creative sprint from one sentence: find and follow competitors, read their winners, write 10 concepts as briefs and build one shareable board. |
| [`creative-strategy`](skills/creative-strategy/SKILL.md) | Route paid social creative strategy across research, ideation, briefs, reviews and learnings using Ad Swipe File as evidence. |
| [`find-winning-ads`](skills/find-winning-ads/SKILL.md) | Find winning ads on Ad Swipe File by niche, visual format, brand or keyword, and return them with links. |
| [`generate-ad-concepts`](skills/generate-ad-concepts/SKILL.md) | Generate ad concepts step by step (anchor, persona, stage, moment, angle, offer, mechanic, format, hook) with reference ads from Ad Swipe File. |
| [`get-started`](skills/get-started/SKILL.md) | Verify the Ad Swipe File MCP connection after setup and suggest a first question about winning ads, competitors or hooks. |
| [`map-competitors`](skills/map-competitors/SKILL.md) | Map a brand's direct, indirect and admired competitors with reasons, websites and Ad Swipe File library coverage. |
| [`map-personas`](skills/map-personas/SKILL.md) | Extract customer personas from product reviews (identities, verbatim quotes, overlaps, filmable trigger moments) and pull matching reference ads on Ad Swipe File. |
| [`pick-creative-mechanic`](skills/pick-creative-mechanic/SKILL.md) | Choose or name an ad's creative mechanic (the structural move between angle and format) matched to awareness stage, with built examples on Ad Swipe File. |
| [`record-creative-learning`](skills/record-creative-learning/SKILL.md) | Turn own-ad test results (Win & Scale, ads manager exports, pasted numbers) or audits into a scoped learning (the why) written into next concepts and matched to Ad Swipe File references. |
| [`review-saved-ads`](skills/review-saved-ads/SKILL.md) | List your saved ads on Ad Swipe File and summarize what they share across formats, niches, hooks, angles and offers. |
| [`teach-ad-breakdown`](skills/teach-ad-breakdown/SKILL.md) | Coach a daily direct-response rep on one ad: name the principles behind what the learner noticed, show what they missed and save one takeaway. |
| [`track-competitor-ads`](skills/track-competitor-ads/SKILL.md) | Follow competitors on Ad Swipe File so new ads arrive, and summarize what each keeps running (patterns, hooks, formats, offers). |
| [`we-need-new-ads`](skills/we-need-new-ads/SKILL.md) | Find what your niche and followed competitors launched this month that your brand has not tried, ranked with reference ads. |
| [`weekly-competitor-review`](skills/weekly-competitor-review/SKILL.md) | Summarize what your followed brands launched, stopped, climbed with and kept from tests this week against their usual patterns, with linked ads and three ideas. |
| [`write-hooks-from-ads`](skills/write-hooks-from-ads/SKILL.md) | Read winning ads on Ad Swipe File, name each hook and angle pattern, and write original hooks and ad copy for your product. |

## What you can ask

- "Build a creative strategy for my skincare brand."
- "Who are my competitors, and what ads are they running?"
- "Which hooks and formats are rising in my niche?"
- "Give me five ad concepts for cold traffic, with reference ads."
- "Write hooks for my product from ads that kept running in my niche."
- "Audit this ad and tell me what to fix."

## About this repo

The skills are plain Markdown instructions: no scripts, hooks or executables.
This repo is generated from the Ad Swipe File source and overwritten on every
release, so open an issue rather than a pull request for a change to a skill.

MIT licensed. Made by [Ad Swipe File](https://adswipefile.com/?utm_source=github&utm_medium=referral&utm_campaign=creative-strategy-skills).
