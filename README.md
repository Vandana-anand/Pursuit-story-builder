# Pursuit Story Builder

**Turn an RFP or client brief into the core story of a winning bid, in minutes.**

Large B2B deals are won on the story: what the client really needs, why you, and why now. Bid teams usually spend days in workshops getting there. Pursuit Story Builder uses Claude to produce a strong first draft of that story, so the team starts sharpening instead of staring at a blank page.

![Pursuit Story Builder screenshot](screenshot.png)

## What it produces

From an RFP (plus a few lines on your firm and the competition) it drafts:

1. **What the client really wants**: stated needs, unstated needs and the risks the buyer fears
2. **Win themes**: each with the client benefit and the proof to show
3. **Value proposition**: a full statement plus a two-line elevator version
4. **Executive summary outline**: led by the client's outcome, not your credentials
5. **Orals storyboard**: slide-by-slide action titles, content and speakers
6. **Competitive angles**: including against the incumbent and "do nothing"
7. **Questions to close before submission**

It works only from what you give it and flags missing information instead of inventing client facts.

## Try it

- **Demo mode (no key needed):** open the app, click **Load sample RFP**, then **Build the story**.
- **Your own brief:** paste your RFP and add an [Anthropic API key](https://console.anthropic.com/). The key stays in your browser tab and is sent only to Anthropic's API.

To run it locally, download `index.html` and open it in any modern browser. There is nothing to install.

## How it works

- A single HTML page with no build step and no backend
- Calls Claude (Claude Opus 5.5) through the official [Anthropic TypeScript SDK](https://github.com/anthropics/anthropic-sdk-typescript), streaming the answer as it is written
- The prompt encodes a bid strategist's method: client outcome first, themes backed by proof, action-titled slides, and explicit gaps instead of made-up facts
- Output is rendered as Markdown and can be copied or downloaded as a `.md` file

## Why I built it

I've spent five years shaping the positioning and executive storytelling for large enterprise pursuits, contributing to deal wins of about US$20 billion. This project turns that method into a tool any pursuit team can use, and shows how AI can speed up the strategy work of a bid, not just the writing.

## Notes

- The output is a first draft for a bid team to review, not a finished proposal.
- Don't paste confidential client documents unless your organisation's policy allows it.
- Calls made with your API key are billed to your Anthropic account.

## Licence

MIT
