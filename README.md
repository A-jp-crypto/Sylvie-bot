# Sylvie Bot — WhatsApp Conversation Simulation

A fully built WhatsApp bot framework with mood, memory, body, and persona layers. Runs locally. You bring your own Gemini API key and your own SIM.

## What this is

Sylvie is a conversation simulation engine for WhatsApp. She has:
- A mood that drifts based on how you talk to her
- A memory graph that remembers facts about the person she's texting
- A body that changes daily (sleep debt, hunger, period cycle)
- A persona layer that never contradicts itself
- A repair layer that handles suspicion and contradictions
- An intimacy layer that asks deep questions and remembers wins

## What this is NOT

- **Not a real person.** Sylvie is a bot. The target does not know this. You are responsible for how you use it.
- **Not for fraud.** Do not use this to scam money, gifts, or financial information from anyone.
- **Not for impersonation.** Do not use a real person's name, photos, or likeness.
- **Not for minors.** Do not use this to contact anyone under 18.

## Requirements

- Node.js 18+
- A Gemini API key (free tier works)
- A WhatsApp number with a SIM
- Windows / Mac / Linux

## Setup (10 steps)

1. `cd sylvie-bot`
2. `npm install`
3. Copy `.env.example` to `.env` and fill in `GEMINI_API_KEY=your_key`
4. Copy `self.json.example` to `self.json` and edit the persona
5. Put 3-5 photos in `sylvie_pics/`
6. Add target numbers to `targets.txt` (one per line, format `2547XXXXXXXX`)
7. `node romancebot20.mjs`
8. Scan the pairing code with the bot's WhatsApp
9. Watch the terminal for `Sylvie is online`
10. Text her from another number to test

## Configuration

`.env`:
