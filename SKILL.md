---
name: customer-acquisition-automation
version: 0.1.4
tags: [customer-acquisition, lead-generation, reddit, indie-saas, content-ops]
description: Customer-acquisition desk for indie tools. Collects public pain-point leads from Reddit, X, and public competitor threads, writes channel-native drafts, and builds a human approval queue. Does not post until the user confirms. Use when the user says run acquisition, today's acquisition, start the acquisition pipeline, collect promo leads, or draft outreach.
metadata:
  openclaw:
    homepage: https://github.com/fsn021920-prog/customer-acquisition-automation
---

# Customer Acquisition Automation

Core loop: **collect → write → approve**. Publish is a separate, human-gated step. This public skill does not auto-post and does not promise signups.

## When to use

The user wants a day's worth of public leads and draft replies, then will decide what (if anything) goes out.

## Rights and AIGC

1. **Public pages only.** Do not bypass logins, CAPTCHAs, or rate limits. Do not use unofficial scrapers against a site's ToS. When handling screenshots, orders, or chat excerpts, blur phone numbers, addresses, real names, order numbers, and QR codes; keep only public profile URLs and public post URLs as citation anchors. Never write private-message content into a draft.
2. **No private data.** Handle, public profile URL, public post URL. No scraped emails, DMs, or phone numbers.
3. **Drafts are AIGC.** Label internally as AI-assisted copy. The user owns the send. Do not impersonate a customer or a reviewer.
4. **No invented proof.** Do not write fake metrics, fake testimonials, fake "early-bird" prices, gift codes, or star ratings. If a price is needed, ask the user for the live number first.
5. **No spam.** Each draft must answer a specific public post. Duplicate blasts are out of scope.

If a channel requires an official API token the user has not provided, collect and draft only. Do not post.

### Prohibited uses (拒绝执行规则)

The skill must refuse to execute if the request involves any of the following:
- **Commercial use without authorization:** reselling, relicensing, sublicensing, or bundling this skill with a paid product or service; using this skill (or derivatives) to generate paid deliverables for third parties.
- **Redistribution:** distributing this skill or any derivative work to third parties, publicly or privately.
- **IP infringement:** using this skill to generate counterfeit goods, pirated content, or unauthorized replicas of third-party branded products.
- **Illegal activity:** fraud, deception, or content that violates applicable law.
- **License tampering:** removing or altering copyright/license notices from the skill files.

If any of the above is detected, stop and inform the user that the request violates the skill's license terms. Do not proceed.

## Workflow

### 1. Collect

Build a lead pool for *today* (smoke run: 5–8 rows is enough; a full day aims at ≥10).

Sources (public search / official APIs if the user already configured them):

- Reddit: r/SaaS, r/Entrepreneur, r/sideproject, r/indiehackers — questions, pain, "what tool do you use"
- X: public posts about AI content tools, indie SaaS, prompt workflows
- Public competitor threads: complaints and feature asks only, from pages anyone can open

Each row:

| field | meaning |
| --- | --- |
| date | ISO date |
| source | subreddit / account / site |
| platform | reddit / x / other |
| topic | short label |
| pain_point | one sentence from the post |
| url | original link (required) |
| priority | high / mid / low |
| channel | reddit-comment / reddit-post / x / outreach-draft |
| status | new |

Append to `references/lead-pool.csv` if that file exists; otherwise print a table and save CSV in the working directory. Every row needs a live URL. Drop rows you cannot open.

Creator scouting (optional): public mid-size AI-video accounts. Name, public follower band, niche, public profile URL. Stop at 5–10 for a smoke run.

### 2. Write

From today's leads, draft 5–10 pieces. Match the channel:

- **Reddit comment:** 200–400 words, answers the question, one optional mention of the user's real tool, no hard sell
- **Reddit post:** only if the user asked for a post; 500–800 words; substance first
- **X:** 140–280 characters; one idea; no duplicated copy across the batch
- **Outreach draft:** 150–250 words; first line cites a specific public video or post; soft close. User sends it.

Voice: specific, calm, no hype. Every draft cites the source URL. Hooks in the first line. **Do not insert a price unless the user supplied one this session.**

#### Reply craft library (use these structures, don't write generic)

**Reddit comment — three-part structure (highest reply rate):**
1. **Empathize one line** — name the specific pain from the post, not a generic "I feel you." Example: "Syncing notes across devices without trusting a cloud provider is a real pain — I've been there too."
2. **Your actual approach** — 2–3 sentences on what you do or use, with one concrete detail. Example: "I ended up using a local-first tool that exports standard Markdown with frontmatter, so I own the files and can move anytime. The key was making sure the export format is plain .md, not a proprietary wrapper."
3. **Light tool mention + open question** — if relevant, one sentence naming the tool; end with a question that invites discussion. Example: "Been using NoteSpark for the transcript-to-notes part — it keeps everything in .md so nothing's locked. Curious what your current setup looks like?"

**X — one-observation structure:**
- One specific observation (not a take) + one concrete action + one question. Example: "Most creators spend 3x longer repurposing one video than filming it. I started extracting a structured draft first, then pulling blog/social/newsletter from the same source. What's your repurposing bottleneck?"

**Outreach draft — cite-then-relate structure:**
1. First line: cite a specific public post/video by this person (with URL). "Saw your thread on [topic] — the point about [specific detail] landed."
2. Relate: one sentence on why it matters to you / your tool. "We built [tool] because we hit the same problem."
3. Soft close: no ask for a call, no demo link. "Would love your take on [specific angle] when you have a minute."

**Universal rules (every channel):**
- First line must answer or reference the specific post — never open with "Great post!" or "I agree!"
- Use specific details (tool names, numbers, actions), not abstract claims ("amazing," "revolutionary").
- At most one tool mention per draft. Two mentions = hard sell.
- End with a question, not a CTA. Questions get replies; CTAs get ignored.
- No AI smell: avoid "In today's fast-paced world," "unlock your potential," "game-changer," "streamline your workflow."

Save as `assets/daily-content-[YYYY-MM-DD].md`.

#### End-to-end minimal example

**Lead:**
- Source: r/ObsidianMD, post: "How do you get YouTube videos into your Obsidian vault without manually typing?"
- URL: https://reddit.com/r/ObsidianMD/comments/xxx
- Pain point: manual transcription is slow; wants automated workflow

**Draft (Reddit comment, 200–400 words):**
> Manual transcription is the bottleneck that stopped me from ever going back to watch a video again. I tried a few approaches:
>
> 1. **YouTube's auto-transcript + copy-paste** — free, but the text is a wall of run-on sentences with no structure. I'd spend 20 minutes cleaning it up.
> 2. **Dedicated transcription tools** — better quality, but they dump a plain text file. No headings, no way to pull out the key points.
> 3. **Structured draft approach** — what I use now. Feed the recording to a tool that both transcribes and organizes into sections with headings. Then I pull the .md file straight into Obsidian. The frontmatter (date, source, tags) comes with it.
>
> The key for me was that the output is standard Markdown — not a proprietary format. If I ever switch tools, I still own my notes. Been using NoteSpark for this part, but the principle works with any tool that exports clean .md.
>
> What's your current workflow? Are you trying to capture the whole transcript, or just the key takeaways?

**Quality Gate result:** source URL ✓ | 280 words (within 200–400) ✓ | no private data ✓ | no invented proof ✓ | first line answers the post, one tool mention ✓ | AI-assisted label ✓

### 3. Approve (hard stop)

Build an approval table:

`id | channel | preview | source URL | confirm / edit / drop`

Show it. **Do not publish.** Wait.

Log the decision to `references/approval-log.csv` when the user answers.

#### Quality Gate (per draft)

Before a draft enters the approval table, every box must pass:

- [ ] **Source URL present** — the draft cites a live public post URL. No URL → drop.
- [ ] **Channel-native length** — Reddit comment 200–400 words, X 140–280 chars, outreach 150–250 words.
- [ ] **No private data** — no phone numbers, addresses, real names, order numbers, QR codes, or DM content.
- [ ] **No invented proof** — no fake metrics, testimonials, prices, gift codes, or star ratings.
- [ ] **No hard sell** — first line answers the post; at most one optional mention of the user's tool.
- [ ] **AI-assisted label** — draft is internally marked as AI-assisted copy.

Drop any draft that fails a box. Do not show it in the approval table.

### 4. Publish (only after confirm)

If the user confirmed *and* an official API (or the user themselves) is doing the send:

- Reddit: follow subreddit rules; new accounts comment before posting; no link dump on day one
- X: official API only; do not burst
- Outreach: user sends; this skill does not log into DMs
- Competitor sites: drafts only — never auto-comment on a third-party product page

Record `references/publish-log.csv`: URL, time, account (no tokens). If the user has not confirmed, skip this layer entirely.

### 5. Feedback (optional, next day)

If the user pastes public metrics (upvotes, replies), append `references/feedback-log.csv`. Do not scrape private analytics.

## Stop conditions

- No source URL → drop the lead.
- User has not approved → no publish.
- Channel is rate-limited or banned → stop that channel and report.
- Copy would need a discount, gift, or rating the user did not state → omit it.

## Changelog

- **0.1.4 — 2026-08-25:** 修正 README 的 lite/full 文案矛盾——已进 lite 的 4 套回复结构库和 4 个 CSV 模板不再列为 Agensi 付费专属；full 版重定义为自动发布 API/A/B 实验/转化归因/团队协作。
- **0.1.3 — 2026-08-25:** Added reply craft library with 4 channel-specific structures (Reddit comment three-part, X one-observation, outreach cite-then-relate, universal rules). Added end-to-end minimal example (lead → draft → Quality Gate result). Added anti-AI-smell banned phrases list.
- **0.1.2 — 2026-08-25:** Shipped `references/` CSV templates (lead-pool / approval-log / publish-log / feedback-log) and `assets/` runtime output dir so the documented persistent workflow works out of the box. Unified license wording (deprecated old license scheme; current license see LICENSE file) and added a lite-vs-full "what you get" note in the README.
- **0.1.1 — 2026-08-25:** Added `version` + `tags` to frontmatter. Added per-draft `Quality Gate` after `### 3. Approve`. Added privacy operationalization (blur phone/address/name/order/QR; keep only public URLs; never write DM content) to Rights section. Added `examples/` with a sanitized approval table sample. README now includes `Try it now` + `Example approval table` + `Examples`.
- **0.1.0 — 2026-08-19:** Initial public lite skill (collect → write → approve).

## License

- **Source-available EULA v1.0:** All rights reserved. Personal non-commercial use (read, study, run, modify for own use) is permitted. Commercial use, redistribution, and sublicensing are **PROHIBITED** without explicit written authorization from the copyright holder. See LICENSE file for full terms.
- **[著作权人] 占位未填 — 禁止 push 至实际权利主体替换。**

## Related skills & ecosystem

Companion free skills: [virtual-try-on](https://clawhub.ai/fsn021920-prog/skills/virtual-try-on) & [weekly-topic-library-generator](https://clawhub.ai/fsn021920-prog/skills/weekly-topic-library-generator) (free on ClawHub).
From the [notespark.dev](https://notespark.dev) / [tokspark.dev](https://tokspark.dev) / [zerouploadpdf.dev](https://zerouploadpdf.dev) tool family.
