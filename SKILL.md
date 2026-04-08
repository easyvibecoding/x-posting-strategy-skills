---
name: x-posting-strategy-en
description: >
  X (Twitter) posting strategy for AI/Tech content. Data-driven rules derived from analysis of 403
  curated posts and 109 oEmbed vs fxtwitter live comparisons. MUST USE when user wants to:
  write X posts or threads, promote projects/products/articles on X, craft viral tech content,
  optimize for the X algorithm, or segment long content into threads.
  Triggers: "tweet", "X post", "thread", "promote on X", "announce on X", "craft a thread",
  "write a post about this project", "Twitter strategy".
  Covers: thread segmentation, oEmbed-safe writing (280-char truncation zone), algorithm timing,
  crawler-friendly formatting, and engagement optimization.
license: MIT
user-invocable: true
argument-hint: "[content-type] [topic] — e.g. '/x-posting-strategy-en product my-new-tool' or '/x-posting-strategy-en article https://blog.example.com/post'"
metadata:
  author: EasyVibeCoding
---

# X Posting Strategy Skill

> Data-driven best practices derived from 403 AI/Tech curated posts + 109 live oEmbed vs fxtwitter comparisons.

---

## Execution Flow

When the user requests help with X posting, follow these steps in order:

**Step 1 — Determine Format**

| User Need | Format | Template |
|-----------|--------|----------|
| Promote project / product | 7–10 tweet Thread | §A |
| Share article / blog post | 2–3 tweet Thread | §B |
| Feature update / changelog | Single or 2–3 tweets | §C |
| Opinion / commentary | Single tweet | §D |
| Major announcement / milestone | 7–10 tweet Thread | §A |

**Step 2 — Gather Info** (if not provided)
- Project name + URL (GitHub / website)
- Target audience (developers / designers / general)
- Core differentiator (one sentence)
- Language (English / Chinese / bilingual)
- Any demo screenshots, GIFs, or videos available?

**Step 3 — Draft** using the matching template.

**Step 4 — Validate** against checklist → §F.

**Step 5 — Output final version** in the format below, with character counts per tweet.

### Output Format

```
📝 X Thread Draft (N tweets)

--- [1/N] Hook (243 chars) ---
[tweet text]

--- [2/N] (267 chars) ---
[tweet text]

--- [N/N] CTA (198 chars) ---
[tweet text]

📊 Checklist: ✅ All items passed
🕐 Best publish window: [suggestion]
```

---

## §A Product / Project Promotion Thread (7–10 tweets)

```
[1] Hook: Product name + one-line value prop + most impressive data point
    ⚠️ The first 280 chars determine the oEmbed preview — core message MUST fit here
[2] Pain point: What problem does this solve? (create empathy)
[3] Core feature 1: Most important differentiator, with concrete data
[4] Core feature 2: Second highlight
[5] Technical highlight: Unique architecture / tech choice
[6] Demo: Attach image / GIF / video (highest reach per tweet)
[7] Differentiation: vs existing solutions (don't bash competitors — focus on own strengths)
[8] Getting started: npm install / git clone / one-click deploy
[9] Roadmap: 1–2 upcoming features
[10] CTA: Link + invite stars / trials + tag 2–3 relevant accounts
```

**Data**: 7–10 tweet threads average 25,037 likes and 11.2M views — the highest of any format.

### Real High-Engagement Examples

**@claudeai — Computer Use (139,523 likes)**
> "You can now enable Claude to use your computer to complete tasks. It opens your apps, navigates your browser, fills in spreadsheets—anyt..."
- Success factors: Direct capability showcase + concrete scenarios + 3-tweet deep dive

**@AnthropicAI — Project Glasswing (22,767 likes)**
> "Introducing Project Glasswing: an urgent initiative to help secure the world's most critical software. It's powered by our newest frontier model..."
- Success factors: Urgency ("urgent") + 8-tweet progressive reveal + security = high attention

**@_chenglou — Pretext (65,109 likes)**
> "My dear front-end developers (and anyone who's interested in the future of interfaces): I have crawled through depths of hell to bring you..."
- Success factors: Emotional connection + mystery + 8-tweet deep thread

---

## §B Article Sharing Thread (2–3 tweets)

```
[1] Lead with the article's most impactful insight or data point
    ❌ "I wrote an article about..."
    ✅ "[Core finding / conclusion]"
[2] 3–5 bullet points summarizing key takeaways
    Reader should get full value even without clicking the link
[3] CTA: "Full article ↓" + link
    Optional: add one personal take or follow-up thought
```

**Data**: Short threads (2–3 tweets) average 12,398 likes — 1.87× single tweets.

---

## §C Feature Update Announcement

```
[Single tweet — 1 core highlight]
[Product] [Version]

[Most important new feature in one sentence]

• Highlight A
• Highlight B
• Highlight C

[link]

[Thread — multiple highlights]
[1] [Product] [Version] is here. [Biggest change + concrete data]
[2] What's new:
    • Feature A: [effect]
    • Feature B: [effect]
[3] [link] + Breaking changes (if any)
```

**Insight**: "Feature update" is the most frequent tag (41 posts) but averages only 2.2 heat.
Key to breaking through: **Focus on 1 biggest change > listing every change.**

---

## §D Single Tweet Rules

- One point, one data point, one CTA
- First 280 characters must contain the complete core message (oEmbed cutoff)
- Attach an image or GIF for 2–3× reach; native video = 10× engagement vs text-only
- Add personal experience for credibility in opinion tweets
- 55%+ of X traffic is mobile — keep text scannable and visuals strong

---

## §E Core Rules

### 1. The oEmbed 280-Character Truncation Rule (Critical Finding)

**Live test data: 31.2% of posts are truncated in oEmbed (34/109 posts).**

X's oEmbed API truncates tweet text at ~280 characters. Curation platforms, embedded previews, and social sharing cards all use oEmbed.

- First 280 chars = everything visible when your tweet is embedded or shared
- Content beyond 280 chars is **completely invisible** in embedded previews
- Worst case observed: oEmbed shows 329 chars vs full tweet of 10,136 chars (97% missing)

**Writing rules**:
- The **first 250 characters** of tweet 1 must contain: product name + core value + key data
- Links and @mentions should come after the 250-char mark
- If a tweet exceeds 280 chars, verify the truncation point falls at a complete semantic boundary

### 2. Thread Segmentation Rules

| Format | Share | Avg Likes | Avg Views | Median Likes |
|--------|-------|-----------|-----------|--------------|
| Single tweet | 37.6% | 6,616 | 4.49M | 2,293 |
| Short thread (2–3) | 42.2% | 12,398 | 4.54M | 4,832 |
| Long thread (7–10) | 5.5% | **25,037** | **11.2M** | — |
| Very long thread (10+) | 1.8% | 13,528 | 2.14M | — |

- **Thread median likes = 2.1× single tweets; median views = 3.5×**
- **Threads get ~3× total engagement vs single tweets** (external benchmark confirms our data)
- **8–12 tweets perform 47% better than shorter threads** (aligns with our 7–10 sweet spot)
- **Beyond 12 tweets, returns diminish — strictly avoid**
- Each tweet = one complete concept, independently understandable and retweetable
- First tweet = Hook (never start with "Thread 🧵")
- Last tweet = CTA + link

### 3. Algorithm Best Practices (2026 Updates)

> Since Jan 2026, X uses a **Grok-powered transformer model** that reads every post and watches every video to match users with content — replacing the legacy recommendation system.

**X Premium impact (critical since March 2026)**:
- Premium subscribers get **2–4× reach boost** (up to 10× in some analyses)
- **Non-Premium accounts posting links see near-zero median engagement** since March 2026
- If you're serious about X presence, Premium is no longer optional

**Engagement value weights** (from algorithm source code):
- **Reply = 150× a Like** — replies are by far the most valuable signal
- **Bookmark = 5× a Like** — bookmarks indicate deep value
- Retweet and Quote Tweet also carry high weight
- Optimize for replies: end tweets with questions or provocative takes

**Timing**:
- Best: Mon/Tue, UTC 18:00–21:00 (US afternoon)
- Worst: Sunday (likes = 1/9 of Monday)
- **First hour is critical** — tweets that don't generate engagement in the first 60 minutes get suppressed
- Use scheduling tools to hit optimal windows

**Link placement (2026 shift)**:
- **External article links are now algorithmically boosted** — articles make up 45% of top-performing posts (reversed from previous suppression)
- For non-Premium accounts: links in tweet 1 may still hurt reach — put them in replies
- For Premium accounts: links in the main tweet are now viable
- Alternative: write "Link below ↓" in tweet 1

**Media attachments**:
- **Native video = 10× engagement** vs text-only (X is competing with TikTok/YouTube Shorts)
- Demo GIF > screenshot > text-only
- Optimal video length: 30–60 seconds
- Key info must be in text, not only in images (crawlers can't read images)
- **Always add alt text with keywords** — affects X's internal search ranking

**Engagement tactics**:
- Reply to your own thread within 30 minutes of posting (boosts signals)
- Reply to substantive comments — each reply adds 150× signal value
- Tag 2–3 relevant KOLs or official accounts
- Max 2 hashtags: #AI #LLM #OpenSource #BuildInPublic

### 4. Crawler-Friendly Writing & X SEO

Curation platforms (e.g. EasyVibeCoding) and AI tools use the fxtwitter API to extract full tweet content. Google and X's internal search also index tweets. Make your content discoverable:

- **Lead with primary keyword in the first line** — X search surfaces tweets with keywords near the start more reliably than those that build up to it
- **Text over text-in-images** — crawlers read text only
- **Use full URLs** (not bit.ly) — lets crawlers directly resolve the target page
- **Add keyword-rich alt text to images** — affects X search ranking and accessibility
- **@mention original authors** — builds knowledge graph connections
- **Spell out project names explicitly** — don't just write "check out my project"
- **Bullet markers (• -) + Arabic numerals** — machine-parseable structure
- **First 140 chars carry the core message** — many previews truncate here
- **Thread = topical authority signal** — X treats a thread as a content cluster, boosting it in search over standalone posts
- **Embed your tweets in blogs/newsletters** — generates backlinks and strengthens E-E-A-T signals for both Google and AI-driven results
- **55%+ of X traffic is mobile** — short text + strong visuals + easy-to-tap links

### 5. Style Guide

**Tone**: Authoritative yet approachable. Data over adjectives. Objective statements first, personal perspective optional.

**Formatting**:
- 0–2 emojis per tweet as visual anchors; pick one theme emoji for the whole thread
- Feature lists: • or 🔹 | Warnings: ⚠️
- X doesn't support Markdown — use CAPS or 【brackets】 for emphasis
- Use Arabic numerals: "3x faster" not "three times faster"

**Language**:
- English audience → all English
- Chinese audience → Chinese body, keep English tech terms
- Bilingual → publish English and Chinese threads separately

**Never do**:
- ❌ Start with "Thread 🧵"
- ❌ "Exciting news!" / "We're thrilled to announce"
- ❌ More than 1 link per tweet
- ❌ "1/N" numbering (X has native thread UI)
- ❌ Repost news without adding your own perspective
- ❌ Publish multiple unrelated threads at once

### 6. High-Engagement Topic Rankings

| Topic | Avg Heat | Avg Likes |
|-------|----------|-----------|
| Computer Use / AI controlling UIs | 2.8 | 60,762 |
| Claude core features | 2.7 | 41,744 |
| LLM breakthroughs | 2.7 | 9,170 |
| Research papers | 2.5 | 8,814 |
| Industry trends / major events | 2.5 | — |
| IDE / dev tools | 3.0 | 3,017 |

**Engagement multiplier ranking**:
Concrete data > Demo/screenshot > Industry impact > Security incident > Open-source & available now > Announcement only

---

## §F Pre-Publish Checklist

```
oEmbed Safety
□ Do the first 250 chars contain the complete core message?
□ Is the meaning intact if truncated at 280 chars?
□ Are links and @mentions placed after char 250?

Content Quality
□ Can tweet 1 spark curiosity within 2 seconds?
□ Is there at least 1 concrete data point?
□ Is each tweet a standalone, complete concept?
□ Is there a clear CTA?

Formatting
□ Every tweet ≤ 280 chars?
□ Thread ≤ 10 tweets?
□ Emojis ≤ 2 per tweet?
□ Hashtags ≤ 2 total?
□ Link in last tweet?

Algorithm
□ Publish time UTC 18–21 (or scheduled)?
□ No external link in tweet 1 (unless Premium)?
□ Media attachment included (video = 10× boost)?
□ Tagged 2–3 relevant accounts?
□ X Premium account? (non-Premium + links ≈ zero reach since Mar 2026)

Crawler-Friendly & SEO
□ Key info in text (not image-only)?
□ Full original URLs (not shortened)?
□ Project name explicitly written out?
□ Primary keyword in first line?
□ Alt text added to images with keywords?
```
