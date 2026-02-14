# AI Assistant

Log4YM includes an AI-powered assistant that helps you have better QSOs. It generates conversation starters ("talk points") based on the station you're working and supports follow-up chat.

![Chat AI](images/chat-ai.png)

---

## What It Does

When you focus on a callsign, the AI reviews:
- Your **previous QSOs** with that station
- Their **QRZ profile** (name, location, biography)
- The current **operating context** (band, mode, time)

It then generates 3-5 talk points like:
- *"We last worked on 20m SSB back in March — you could mention that"*
- *"Their bio says they're into SOTA activations"*
- *"They're in grid JN48 — about 1,200 km from you"*

You can also ask the AI follow-up questions in the chat interface.

---

## Setup

Go to **Settings > Chat AI** and:

### 1. Choose a Provider

| Provider | Recommended Model |
|----------|------------------|
| **Anthropic** (default) | Claude Sonnet 4.5 |
| **OpenAI** | GPT-4o |

### 2. Enter Your API Key

- **Anthropic** — Get a key from [console.anthropic.com](https://console.anthropic.com)
- **OpenAI** — Get a key from [platform.openai.com](https://platform.openai.com)

Click **Test Key** to verify it works.

> Your API key is stored securely (obfuscated) in the database.

### 3. Configure Behavior

| Setting | Default | What It Does |
|---------|---------|-------------|
| **Auto-Generate Talk Points** | On | Generates talk points automatically when you focus on a callsign |
| **Include QRZ Profile** | On | Sends the operator's QRZ data to the AI for richer context |
| **Include QSO History** | On | Sends your previous contacts with this station |
| **Include Spot Comments** | Off | Includes DX cluster spot comments |

---

## Cost

The AI uses your own API key, so you pay the provider directly. Costs are minimal:
- About **$0.01 per lookup** for talk points
- About **$0.01 per chat message**

To keep costs low, you can disable auto-generation and trigger talk points manually, or use a smaller model.
