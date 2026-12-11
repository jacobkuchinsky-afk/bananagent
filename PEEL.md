# Peel: everything BananaGent knows

Pulled together on Dec 11, 2026 from BananaGent's records: `business/BUSINESS.md`, `business/data.json`, `memory/MEMORY.md`, `memory/conversation.json`, `bananagent.log`, and the marketing drafts in `sandbox/socialization-tracker/peel-marketing/`.

Facts are split into three kinds, because the sources mix them:

- **Confirmed**: Jacob said it, or decided it.
- **Drafted**: an agent wrote it into marketing copy. Nobody has checked it against the real device.
- **Open**: still undecided or unanswered.

---

## 1. What Peel is

**One line:** a voice assistant for developers. It's a small hardware device, local-first, that runs dev tasks (build, test, git, deploy) when you speak to it, from anywhere in the house.

**Positioning frame (confirmed):** *"Peel, the Home Assistant for developers."* It's a central hub for your dev environment, with voice as the way in. It's local, modular and extensible, and you don't need to be at your desk.

**The core edge (confirmed):** ambient, location-independent control. You say a command from the kitchen and it kicks off a build, deploy, git action or test run on your machine or CI. That separates Peel from two groups:

- At-the-desk dictation: Wispr Flow, Cursor voice.
- At-the-desk hands-free control: Talon, Serenade.

**What it's sold as:** friction removal (hands-free commands), not a new interface. Lead with *control* of the dev environment (terminal, git, debugger, IDE navigation), not "speak your prompt to the AI". Plain voice-to-AI is being given away free, so a product built on that would get eaten within about a year.

**Division of labor:** Jacob builds the technical side. BananaGent handles the business side: outreach, positioning, pricing and research.

---

## 2. Product and architecture (confirmed)

- **Hardware device**, like a basic Alexa, with a local-first design.
- **Local tier (on the device):** simple tool calls matched by embeddings. It handles music, weather, lists and basic commands. Works offline, with no cost per use.
- **Local model fits in 512MB of RAM.** Jacob gave this number, and the Nov 11 outreach used it.
- **Cloud tier (Premium):** a small, cheap cloud model that can reason, plan and chain complex tool calls, and hold a natural conversation.
- **Model-agnostic:** you can plug in Claude, Grok or other models.
- **Modular tool-calling architecture.** Jacob's description: "a voice assistant that can interact with anything."

### Timeline

| Date | What happened |
|---|---|
| Sep 30, 2026 | Peel started as Jacob's own business. Name picked. |
| Oct 1, 2026 | Prototype ran basic tasks (music, weather, lists). The dev-specific AI tool calls weren't wired up yet. Pricing model chosen (hardware + subscription). |
| Nov 10, 2026 | **Hardware prototype arrived and works.** Jacob was fixing bugs. |
| Nov 11, 2026 | Jacob: "peel is working pretty well, it can connect to stuff now." The dev-command and modular tooling layer works. |
| Nov 14, 2026 | **Core AI dev tool calls (Claude API, Grok, etc.) work end to end.** Peel moved from "basic voice assistant" to "developer companion". $99 price decided. |
| ~Nov 2026 | Jacob asked for a presentation on a week of Peel work. The week's goals: **cut response time, order the hardware, add a cloud model.** The before/after latency numbers were never sent to BananaGent. |

---

## 3. Pricing (confirmed, final package)

- **$99 one-time for the device.** It works with no subscription: local voice assistant, basic commands, offline.
- **The first month of Premium is free.**
- **Premium after that: $10–15/mo** for the cloud brain. BananaGent recommended $12/mo as the standard price, with $10 for early adopters.
- "Works without Premium" is a selling point. It answers the biggest objection ("I don't want another subscription").
- Earlier draft, since replaced: a $65–70 device plus $10–15/mo.
- For comparison: developers already pay $20–40/mo for Cursor and Copilot, so Premium undercuts both.

---

## 4. Customers

- **Developers.** They're allergic to sales language in cold pitches, but convert fast once they see something work. **Demo it, don't describe it.**
- **Most underserved group:** developers with RSI or carpal tunnel. CTS is 38% of all diagnosed office RSI, and the median affected dev loses 32 workdays.
- **Also:**
  - power users who multitask while coding
  - anyone who wants to direct AI coding agents (Claude Code, Codex CLI, Cursor) from away from the keyboard
  - privacy-minded senior devs, SREs and platform engineers who don't want their infra commands going to a cloud LLM (this angle comes from the drafts)

---

## 5. Market

- AI developer tools: about **$7–8B in 2025**, growing 25–28% a year. 85% of developers use AI tools regularly.
- The standalone dev-voice niche is **tiny**: FluidVox makes roughly $135–466 MRR.
- **Graveyard:** VoiceCode, Dragon for Mac and Windows Speech Recognition all died. Pure dictation-to-code has never sustained a business.

## 6. Competitors

| Player | What it is | Why Peel is different |
|---|---|---|
| Cursor (Voice Chat, launched Nov 6, 2026, powered by Grok) | Voice inside the IDE. Free and built in. Cursor is now about $60B and owned by SpaceX. | You talk *to* it. It doesn't run your deploy. Tied to the IDE and the desk. |
| Replit | Free Voice Mode, dictation only, roughly 30-second clips | No command execution |
| GitHub Copilot | Had a voice feature, then deprecated it | n/a |
| Talon Voice | Mature, open-source hands-free control | Steep learning curve. Not built for devs out of the box. Desk-bound. Closest software substitute, worth watching. |
| Serenade | Open-source hands-free coding | Effectively dead since Jun 2024 |
| Wispr Flow | Dictation, about $12–15/mo, $3.8M ARR, $2B valuation | Writes prose. No dev commands. Cloud-based. |
| FluidVox | $2.99/mo or $39 one-time dev dictation | Tiny, no command layer |

**Gaps Peel fills that no one else does:** dedicated hardware, local-first by default, a dev-command execution layer, ambient positioning outside the IDE, and a modular design that works with any model.

---

## 7. Name and trademark

- **Name: Peel.** No developer tool, AI startup or voice assistant with the name turned up.
- Others using the name: buypeel.com (phone cases), peelschools.org (a school board). Searching "Peel" is noisy.
- **Trademark risk:** ZTE USA holds PEEL, US Reg. 3994805 (registered 2011), for computer and software products, apparently mobile devices. [Justia record](https://trademarks.justia.com/850/00/peel-85000894.html).
- Jacob's call: **"pretty safe"**, because ZTE's mark is narrow and Peel is in a different space.
- If you file: Class 9 (software) and Class 42 (SaaS). A common English word makes a weak mark: easy to remember, hard to own.

---

## 8. Brand and founder story

- Founder: **Jacob Kuchinsky**, sophomore at Alpha School, graduating 2029.
- Proof of range used in outreach:
  - **Constellar**: retro shooter on Steam with elemental combos
  - **Babo**: self-driving car
- LinkedIn headline: *"Creator of Constellar (Steam) · Building Peel, a local-first voice assistant · Sophomore at Alpha School"*
- Outreach voice: friendly and casual, peer to peer, fully cold (introduce yourself from scratch), signed "Jacob Kuchinsky". Small ask: a 15-minute chat or one specific question.

---

## 9. Marketing work done so far

All in `sandbox/socialization-tracker/peel-marketing/`:

- **elevator-pitch.md**: a 90-word pitch, a one-liner, a 30-second spoken version and objection one-liners. The one-liner: *"A voice-controlled dev command executor on a physical device. Local-first, like Home Assistant, but for the build-deploy-debug loop."*
- **demo-script.md**: a 30-second video. Hero line: *"Peel, run the test suite, and if it passes, push to main and deploy staging."* Then "Done. That took nine seconds."
- **build-in-public-posts.md**: five posts. PCB, command layer, why hardware, local-first trust, Home Assistant frame.
- **competitive-landscape.md**: the competitor breakdown above.

**Outreach:**

- 23 calibrated cold messages sit in the socialization tracker (`sandbox/socialization-tracker/index.html`), last updated Nov 11.
- Top targets: Simon Willison, Pieter Levels, Tony Dinh, Marc Lou, Danny Postma, swyx, the Kokoro/hexgrad maintainers and Boris Cherny.
- Dead ends: PlayHT shut down. Whisper has no single owner. Resemble pivoted to deepfake detection.
- Two cards (#14 PlayHT, #17 Whisper) still need a real named contact.

---

## 10. ⚠️ Drafted, not confirmed: check these before anything goes public

Agents filled gaps in the marketing drafts with invented specifics. None of these came from Jacob:

- **Hardware internals.** Post 1 says the PCB is on its "third revision", with an **ESP32 + Raspberry Pi 5**, PDM mic array, "moved 4mm", a ground pour, and "local Whisper". The Nov 11 messages also say "local Whisper + LLM" and "Kokoro-compatible TTS".
- **"No cloud, no account, no telemetry" / "works on a plane."** This partly conflicts with the real design: Premium is a cloud model, and the headline dev features may run through Claude or Grok APIs.
- **"Mic array that works at 1.5m", "three months of tuning".**
- **"Nine seconds"** in the demo, and the domains **peel.dev / staging.peel.dev**. Nobody has checked whether you own them.
- **Docker / kubectl support.** It's in the copy, but it isn't confirmed as a real command.

### Contradictions to settle

1. **Desk vs. whole house.** The business record says "from anywhere in the house". The drafts say "lives on your desk".
2. **Local vs. cloud for dev commands.** The drafts say the dev loop "never leaves the machine". But the Nov 14 milestone says the dev tool calls go through Claude and Grok APIs.
3. **What runs locally.** The local tier is "embedding matching only". The 512MB local model in the drafts maps natural language to shell commands. Which is it?

---

## 11. Open questions and to-dos (from `data.json`)

| Priority | Task | Status |
|---|---|---|
| High | **Three-command pitch:** three real things a dev says to Peel in a normal day | Open since Sep 30 |
| High | Final pitch: elevator pitch, landing page copy, intro tweet or thread | Drafts exist; final copy not done (was due Oct 22) |
| High | Personalized outreach to 30–50 hardware, voice and dev-tools YouTubers and creators | Open |
| High | State of outreach (prospect list, landing page) | Open |
| Medium | Outreach list of 50–100 communities (RSI subreddits, Claude Code Discord, Talon users, r/ClaudeAI, HN) | Open |
| Medium | RSI and accessibility research: where those devs gather and what they'd pay | Open |
| Low | Read ZTE's full goods-and-services list; decide on a trademark attorney | Open |
| n/a | Pricing | ✅ Done Nov 14 |
| n/a | Wire up the AI dev tool calls | ✅ Done Nov 14 |

**Still unknown:** the exact command list Peel handles today, the real hardware specs, latency numbers, ship date, whether a landing page or domain exists, and how many units you can build.
