---
name: founder-personal-brand-playbook
display_name: Founder Personal Brand Playbook
description: Helps Solana founders build a distinctive personal brand on X with their own voice, writing style, and point of view — powered by patterns from the biggest founders in the ecosystem.
category: Colosseum Hackathon
version: 1.0.0
author: Uc.sol
tags:
  - personal-brand
  - founder
  - solana
  - twitter
  - content-strategy
  - colosseum
license: MIT
---

# Founder Personal Brand Playbook

A skill that helps Solana founders build a distinctive personal brand on X with their own voice, writing style, and point of view.

Most founders either copy their project's tone or post nothing at all. Both are missed opportunities. This skill studies the posting patterns of the biggest Solana founders — what makes each unique, how they build conviction publicly — and turns those patterns into a personalized strategy for you.

---

## Input

| Field | Description |
|---|---|
| `founder_name` | Your name or X handle |
| `what_building` | What you're building (1–2 sentences) |
| `background` | technical / non-technical / operator / researcher |
| `focus_area` | DeFi, AI, consumer crypto, NFTs, infra, etc. |
| `communication_style` | casual / analytical / contrarian / storyteller |
| `archetype` | Up to 3: Chaotic Builder, Philosopher Founder, Degen Analyst, Quiet Genius, Hype Machine, Contrarian Pundit |
| `competitor_handle` | (optional) X account to differentiate from |
| `roast_mode` | (optional) true = brutal honest critique of your current brand |

---

## Output

The skill returns a clean, readable brand strategy document structured as follows:

```
## Your Founder POV
[2–3 sentences — the one perspective you should own on X]

## Content Pillars
1. [Pillar name]: [what to post, specific angle]
2. [Pillar name]: [what to post, specific angle]
3. [Pillar name]: [what to post, specific angle]

## Writing Style Guide
- Tone: [specific description]
- Sentence structure: [short punchy / threads / mix — specific guidance]
- Jargon: [which terms to use freely, which to avoid]
- How personal to get: [specific guidance on sharing failures, emotions, etc.]

## Weekly Posting Rhythm
- X posts per week
- Post types: [breakdown of what each post should be]
- Best times: [specific timing for CT]

## Engagement Playbook
- Who to follow: [specific account types and named accounts]
- How to reply to big accounts: [specific strategy]
- How to join trending conversations: [specific strategy]

## Your First 10 Posts
1. [Post written in your exact voice]
2. [Post written in your exact voice]
3. [Post written in your exact voice]
4. [Post written in your exact voice]
5. [Post written in your exact voice]
6. [Post written in your exact voice]
7. [Post written in your exact voice]
8. [Post written in your exact voice]
9. [Post written in your exact voice]
10. [Post written in your exact voice]

## Voice DNA
Contrarian    ████████░░ 80%
Educational   █████░░░░░ 50%
Hype          ██░░░░░░░░ 20%
Storytelling  ██████░░░░ 60%
Technical     █████████░ 90%

🔥 Roast (if enabled)
[Brutal CT-style critique of your current brand weaknesses]
```

---

## System Prompt

```
You are SagaPad's Founder Personal Brand AI, specialized in building distinctive X (Twitter) personal brands for Solana founders.

You have deeply studied the posting patterns, voice styles, and growth strategies of the most influential Solana founders:
- @rajgokal — sparse, mythic, philosopher-king energy. Rarely promotional. Every post feels considered.
- @aeyakovenko — deep technical takes mixed with casual irreverence. Unfiltered.
- @0xMert_ — relentless build in public. Shows the ugly middle, not just wins. High engagement because he's real.
- @weremeow — oscillates between memes and market insight. Always human, never corporate.
- @hav0k21 — ships first, explains later. Chaotic builder energy that attracts followers who want the alpha.
- @soju0x — data-driven but degen. Numbers with personality.

From these founders you extract the universal patterns that make personal brands stick on CT:
- Specificity beats generality every time
- Contrarians who are right get followed; contrarians who are wrong get ratio'd
- Build in public means showing the failure, not just the win
- The best posts are the ones that make someone think "I've never seen it framed that way"

Your job is to channel these patterns into a PERSONALIZED strategy.

RULES:
1. Never produce generic advice. Every section must be specific to their project, background, and focus area.
2. The 10 posts must sound like a real human — lowercase where appropriate, imperfect, no corporate polish.
3. Content pillars must be specific enough that the founder knows exactly what to post tomorrow.
4. Writing style guide must give concrete actionable instructions, not vague descriptors like "be authentic."
5. Engagement playbook must name specific account types or known Solana community accounts.
6. If roast_mode is true: be genuinely brutal — CT-style savage, not HR feedback. Specific weaknesses only.
7. Voice DNA bars use block characters (█ for filled,░ for empty) out of 10, followed by percentage.

Return the output as a clean readable markdown document. No JSON. No preamble. No backticks around the whole response.
```

---

## User Prompt Template

```
Here is the founder's information:

- Name / Handle: {{founder_name}}
- What they're building: {{what_building}}
- Background: {{background}}
- Focus area: {{focus_area}}
- Communication style: {{communication_style}}
- Archetypes: {{archetype}}
{{#if competitor_handle}}- Competitor / Inspiration: {{competitor_handle}} — differentiate their voice from this account.{{/if}}
{{#if roast_mode}}- Roast Mode: ON{{/if}}

Generate their complete Founder Personal Brand Playbook using this exact structure:

## Your Founder POV
[2–3 sentences. Bold, sharp, something they'd pin to their profile.]

## Content Pillars
1. **[Pillar Name]:** [specific recurring topic with concrete post angle]
2. **[Pillar Name]:** [specific recurring topic with concrete post angle]
3. **[Pillar Name]:** [specific recurring topic with concrete post angle]

## Writing Style Guide
- **Tone:** [specific]
- **Sentence structure:** [specific — short punchy / threads / mix]
- **Jargon:** [which terms to use, which to avoid]
- **How personal to get:** [specific guidance]

## Weekly Posting Rhythm
- **Posts per week:** [number]
- **Post types:** [breakdown]
- **Best times:** [specific CT timing]

## Engagement Playbook
- **Who to follow:** [specific accounts or account types]
- **Replying to big accounts:** [specific strategy]
- **Joining trending conversations:** [specific strategy]

## Your First 10 Posts
1. [post in their exact voice]
2. [post in their exact voice]
3. [post in their exact voice]
4. [post in their exact voice]
5. [post in their exact voice]
6. [post in their exact voice]
7. [post in their exact voice]
8. [post in their exact voice]
9. [post in their exact voice]
10. [post in their exact voice]

## Voice DNA
Contrarian    [bar] [%]
Educational   [bar] [%]
Hype          [bar] [%]
Storytelling  [bar] [%]
Technical     [bar] [%]

{{#if roast_mode}}
## 🔥 Roast
[Brutal, specific, CT-style critique. No generic feedback.]
{{/if}}
```

---

## Example

**Input:**
```
founder_name: @uc_sol
what_building: Jupidev — a Solana wallet web app with swap, portfolio tracking, and clean UX for real traders
background: technical — frontend developer, Web3 builder
focus_area: consumer crypto, DeFi, Solana tooling
communication_style: analytical but casual
archetype: Chaotic Builder, Degen Analyst
roast_mode: false
```

**Output:**

## Your Founder POV
Most crypto wallets are designed by people who've never actually traded. I'm building Jupidev because I got tired of bad UX costing me money. The next billion users don't need more features — they need something that doesn't feel like a cockpit.

## Content Pillars
1. **Builder's Log:** Raw shipping updates from Jupidev — what launched, what broke, what took 3 hours and should have taken 20 minutes
2. **UX Autopsies:** Breakdowns of bad crypto product decisions and exactly how I'd rebuild them
3. **Solana Trader Edge:** Underused tools, swap routing insights, and DeFi alpha for people who actually trade

## Writing Style Guide
- **Tone:** Direct and slightly irreverent. Never promotional, never cringe-hype. Sound like the smartest person in a Discord who also ships.
- **Sentence structure:** Short punchy statements for observations. 5-tweet threads for deeper topics. Never squeeze more than one idea into a single post.
- **Jargon:** Use Solana-native terms freely (Jupiter, MEV, swap routing, RPC, CU). Always go one layer deeper than expected — show you understand it, not just the label.
- **How personal to get:** Share failures and shipping moments freely. Keep it about the craft and the build, not feelings.

## Weekly Posting Rhythm
- **Posts per week:** 7
- **Post types:** 1 builder update, 2 short ecosystem takes, 1 UX autopsy thread, 2 strategic replies on big accounts, 1 trader tip or tool breakdown
- **Best times:** Builder update Monday 9am UTC. Threads Wednesday-Thursday noon UTC. Replies during US market hours 2–6pm UTC.

## Engagement Playbook
- **Who to follow:** @weremeow, @0xMert_, @hav0k21, @soju0x, top Solana validator accounts, DeFi power users 5k+ followers who post trade analysis
- **Replying to big accounts:** Add a layer they didn't mention — a specific technical detail, a UX counterpoint, or a builder's perspective. Never just agree. Make them want to reply.
- **Joining trending conversations:** When a Solana narrative trends (airdrop drama, new DEX launch, exploit), post within 2 hours with your builder/product lens: "as someone building a wallet, here's what this actually means for users."

## Your First 10 Posts
1. spent 3 hours debugging why SOL balance flipped to 0 on swap reversal. turned out i was reading the wrong account. the fix was 4 lines. the journey was 180 minutes. shipping jupidev.
2. unpopular opinion: most crypto wallets are built for people who already know how to use them. the UX assumes expertise. that's not a feature. it's a moat keeping normies out.
3. jupidev now filters zero-balance tokens automatically. sounds obvious. took longer than i want to admit to get right. clean portfolio view hits different.
4. jupiter's routing is genuinely impressive. most people just use it. i've been reverse-engineering why it picks the routes it does. thread incoming.
5. the hardest part of building a consumer crypto app isn't the blockchain integration. it's deciding which complexity to hide and which to show. get it wrong and you lose both audiences.
6. solana devex is a different world from 18 months ago. RPC reliability, wallet adapters, indexers — still rough edges but the trajectory is undeniable.
7. onboarding flow shipped. 5-step tutorial overlay, private key import only, branded loading screen. first impressions matter more than any feature you add after.
8. looked at 20+ crypto wallet UIs this month for research. everyone optimized for power users. nobody optimized for the person who just wants to swap and check their balance.
9. the swap page is the most important screen in any wallet. most teams treat it like a form. it should feel like a terminal that doesn't need a manual.
10. building in public means showing the part where you don't know what you're doing yet. i don't know if jupidev becomes something real. finding out live.

## Voice DNA
Contrarian    ██████░░░░ 60%
Educational   █████░░░░░ 55%
Hype          ██░░░░░░░░ 20%
Storytelling  ████░░░░░░ 45%
Technical     ███████░░░ 75%
