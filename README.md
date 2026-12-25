# ExtraBrain: free AI interview copilot for Mac and Windows

ExtraBrain is a free, local-first desktop app that follows live interviews and meetings. It transcribes the conversation, reads what's on your screen, and helps you structure answers for coding, system design, and behavioral rounds. Afterward you get a recap of the call and a session history to review.

This repository hosts the official ExtraBrain releases. The website and Help Center live at [extrabrain.app](https://extrabrain.app/?utm_source=github&utm_medium=repo&utm_campaign=releases).

![ExtraBrain during a system design interview: live transcript on the right, a structured answer about API rate limiting with follow-up questions on the left](screenshots/structured-answer.png)

## Download

| Platform | Get it |
|---|---|
| **Mac** (macOS 14.2+, Apple Silicon and Intel) | [Latest release (.dmg)](https://github.com/ExtraBrainApp/ExtraBrain-releases/releases/latest) · [Mac App Store](https://apps.apple.com/us/app/extrabrain-app/id6795829980?mt=12) |
| **Windows** | [Microsoft Store](https://apps.microsoft.com/detail/9NTMNV341MK2?cid=github-releases) · [Latest release (.exe)](https://github.com/ExtraBrainApp/ExtraBrain-releases/releases/latest) |

Linux is planned.

## What it does

- **Live transcription** on your computer (NVIDIA Parakeet, or Apple Speech on macOS 26 and later), or in the cloud with your own Deepgram, ElevenLabs, or Soniox key. Optional speaker labels show who is talking.
- **Screen-aware context**: it follows the code, prompts, docs, or whiteboard you're looking at.
- **Answers you can structure**: clarifying questions, STAR outlines, tradeoffs, and follow-ups for coding, system design, and behavioral rounds.
- **Your choice of AI**: ExtraBrain AI credits, your own OpenAI, Anthropic, or Gemini key, your Claude, ChatGPT, Google Antigravity, or Grok Build account, any compatible endpoint, or on-device Gemma on supported Macs.
- **No meeting bot**: it runs on your computer and never joins Zoom, Teams, or Meet as a participant.
- **Call recaps** with your follow-ups, the decisions, and what is still open. The full recap needs Pro.
- **Session history** you can reopen to continue the conversation.
- **Phone Control** from the [iPhone](https://apps.apple.com/us/app/extrabrain-controller/id6827063045) or [Android](https://play.google.com/store/apps/details?id=com.extrabrain.mobile) app.
- **Agent Skills and a CLI** that let [Claude Code and Codex](https://extrabrain.app/help/using-extrabrain/agent-skills/) work with your saved sessions.

## Screenshots

| | |
|---|---|
| ![ExtraBrain detecting the topic "API Rate Limiter Design" with a confidence score, next to the live transcript](screenshots/topic-detected.png) | ![ExtraBrain reviewing a whiteboard diagram of an API gateway and rate limiter](screenshots/screen-context.png) |
| **Live transcript and topic detection** with one-click analysis | **Screen context** for prompts, code, and diagrams |
| ![ExtraBrain showing an LRU cache implementation with a note on complexity](screenshots/code-answer.png) | ![ExtraBrain suggesting a behavioral answer with situation, action, and result](screenshots/behavioral-answer.png) |
| **Code and tradeoffs** for technical rounds | **Behavioral answers** built from your own experience |
| ![A call recap listing follow-ups, decisions, and what is still open](screenshots/call-recap.png) | |
| **Call recap** after each call | |

## Pricing

The core app is free. Pro is $9.99/month or $79/year. The $29 Job Search Pass covers 90 days, and Lifetime is $149. There's a 14-day trial with no card. [Compare plans](https://extrabrain.app/pricing/?utm_source=github&utm_medium=repo&utm_campaign=releases).

## Privacy

With local transcription and on-device Gemma, and with analytics sharing turned off, transcripts and prompts can stay on your computer. Otherwise, content goes to the providers you choose, and analytics sharing (on by default) can upload AI prompts, responses, and included screenshots to ExtraBrain. You can turn it off in Settings → Privacy. See [Data flow](https://extrabrain.app/data-flow/).

## Responsible use

Use ExtraBrain only where the interview, employer, school, meeting, and platform rules allow AI assistance, transcription, or notes. Many people use it for practice, mock interviews, and post-interview review. [Responsible use](https://extrabrain.app/responsible-use/).

## Help and feedback

- [Help Center](https://extrabrain.app/help/)
- [Discord community](https://discord.gg/KQM7kC65w)
- Bugs and feature requests: [info@extrabrain.app](mailto:info@extrabrain.app)
