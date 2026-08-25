# Customer Acquisition Automation

A desk for collecting public pain-point posts, writing a day's drafts, and parking them in an approval queue. You decide what goes out. The skill does not log into Reddit or X for you, and it does not promise signups.

Typical loop: public leads → channel-native drafts → you confirm → you (or an official API you already set up) send.

## What you get (lite)

- **ClawHub (free)** and **小报童 (¥19.9)** ship the *same* lite skill content found in this repo: the core collect → write → approve loop, **4 channel-native reply structures (Reddit three-part / X one-observation / outreach cite-then-relate / universal rules)**, anti-AI-smell guardrails, an end-to-end worked example, and **4 CSV templates (lead-pool / approval-log / publish-log / feedback-log)** in `references/`.
- **Agensi (full version, coming soon)** adds: auto-publish API integration, A/B copy testing, conversion attribution, team collaboration (multi-reviewer approval), and a compliance rules reference.
- **License:** Source-available EULA v1.0 — all rights reserved. Personal non-commercial use only. Commercial use / redistribution / sublicensing PROHIBITED without written authorization. [著作权人] 占位未填 — 禁止 push.

## Install

Copy the `customer-acquisition-automation` folder into your agent's skills directory:

- Claude Code: `~/.claude/skills/`
- Codex: `~/.codex/skills/`
- Cursor: `~/.cursor/skills/`

Then say: run today's acquisition pipeline.

## What you get

A CSV lead pool with source URLs, a markdown draft file, and an approval table. Nothing is posted until you say so.

## What you need

Web search and, if you want publishing later, the official API credentials for that network — stored as environment variables, never in this repo.

## Try it now

Minimal call:

> "Run today's acquisition pipeline."

Example approval table (fictional, sanitized):

| id | channel | preview | source URL | confirm / edit / drop |
| --- | --- | --- | --- | --- |
| 1 | reddit-comment | "I ran into the same sync issue — what worked for me was…" | https://reddit.com/r/example/comments/abc123 | ⬜ |
| 2 | x | "Three tools I use to turn a 10-min video into a week of posts:" | https://x.com/example/status/123 | ⬜ |
| 3 | outreach-draft | "Saw your thread on note-taking workflows — we built something that…" | https://reddit.com/r/example/comments/def456 | ⬜ |

Nothing is posted until you mark a row **confirm**.

## Rights

Leads must come from public pages. Drafts are AI-assisted; you are the sender. Do not scrape private contacts. Do not invent prices, gifts, or reviews.

## Full version

This repo is the free lite skill: the core loop (collect → write → approve) with 4 reply structures, per-draft Quality Gate, anti-AI-smell guardrails, end-to-end example, and 4 CSV templates.

The full version on Agensi adds:

- **Auto-publish API integration** — connect to Reddit/X official APIs for scheduled posting (still human-gated)
- **A/B copy testing** — generate two variants per lead, track which gets more replies
- **Conversion attribution** — link published replies to downstream signups/engagement
- **Team collaboration** — multi-reviewer approval workflow with role-based permissions
- **Compliance rules reference** — platform ToS, anti-spam, and ad-law quick reference

Get it on ClawHub: https://clawhub.ai/fsn021920-prog/skills/customer-acquisition-automation

Full version coming soon on Agensi.

## Examples

A sanitized approval table sample (4 fictional rows, AI-generated): [approval-table-sample.md](examples/approval-table-sample.md)

## More from the same creator

- [ZeroUploadPDF](https://www.zerouploadpdf.dev) — private PDF upload and sharing
- [NoteSpark](https://notespark.dev) — AI note-taking
- [TokSpark](https://tokspark.dev) — content research for AI video

⭐ Star this repo if it saved you time — it helps other creators find it.

## License

- **Source-available EULA v1.0:** All rights reserved. Personal non-commercial use (read, study, run, modify for own use) is permitted. Commercial use, redistribution, and sublicensing are **PROHIBITED** without explicit written authorization from the copyright holder. See LICENSE file for full terms.
- **[著作权人] 占位未填 — 禁止 push 至实际权利主体替换。**

## Version

- **0.1.4 — 2026-08-25:** 修正 README lite/full 文案矛盾（4 套回复结构 + 4 个 CSV 模板已属 lite，不再列为付费专属）；full 版重定义。
- **0.1.2 — 2026-08-25:** Shipped `references/` CSV templates + `assets/` runtime dir; unified license wording and added lite-vs-full "what you get" note.
- **0.1.1 — 2026-08-25:** Engineering pass — version + tags, per-draft Quality Gate, privacy operationalization (blur PII, public-URL-only anchors), examples with sanitized approval table, Try-it-now section.
- **0.1.0 — 2026-08-19:** Initial public lite skill (collect → write → approve).

## Repository Structure

```
customer-acquisition-automation/
├── SKILL.md          # main skill definition (5-step pipeline + quality gate)
├── README.md         # install + usage + examples
├── LICENSE           # Source-available EULA v1.0 (all rights reserved, commercial use prohibited)
├── .gitignore
├── references/       # runtime CSV templates (lead-pool / approval-log / publish-log / feedback-log)
├── assets/           # runtime output dir (daily-content-[date].md)
└── examples/
    └── approval-table-sample.md   # sanitized AI-generated sample (4 fictional rows)
```
