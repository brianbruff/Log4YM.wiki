# AI Assistant

Log4YM includes an AI-powered assistant that generates talk points and provides conversational context about stations you're working. This helps you have more engaging QSOs by surfacing relevant information.

## Overview

The AI assistant uses large language models (LLMs) to analyze:
- Previous QSO history with the station
- QRZ profile data (name, location, biography)
- Current operating context (band, mode)
- Optionally, DX cluster spot comments

It generates 3-5 conversation starter points and supports follow-up chat.

## Setup

### 1. Choose a Provider

Go to **Settings > AI** and select your provider:

| Provider | Models | Notes |
|----------|--------|-------|
| **Anthropic** (default) | Claude Sonnet, Claude Haiku, etc. | Recommended for quality |
| **OpenAI** | GPT-4, GPT-4o, GPT-3.5-turbo, etc. | Alternative option |

### 2. Enter API Key

Paste your API key from the provider's dashboard:
- **Anthropic**: Get key from [console.anthropic.com](https://console.anthropic.com)
- **OpenAI**: Get key from [platform.openai.com](https://platform.openai.com)

Use the **Test Key** button to verify the key works before saving.

> **Security**: API keys are stored obfuscated in MongoDB.

### 3. Configure Behavior

| Setting | Default | Description |
|---------|---------|-------------|
| **Auto-Generate Talk Points** | On | Automatically generate talk points when focusing on a callsign |
| **Include QRZ Profile** | On | Send QRZ profile data (name, grid, bio) to AI for context |
| **Include QSO History** | On | Send previous QSO records with this station |
| **Include Spot Comments** | Off | Include DX cluster spot comments for additional context |

## AI Chat Panel

The **AI Chat** panel provides two features:

### Talk Points

When you focus on a callsign (enter in Log Entry, click a spot), the AI generates talk points such as:

- References to previous QSOs ("We last worked on 20m SSB in March")
- QRZ profile insights ("I see you're active in SOTA")
- Operating context suggestions ("Good conditions on 40m tonight")
- Common interests or notable achievements from the biography

### Chat Interface

Below the talk points, a chat interface lets you ask follow-up questions:

- "What bands have we worked before?"
- "Tell me more about their QTH"
- "What contests might they be participating in?"

The AI maintains conversation context including the QRZ profile and QSO history.

## Model Selection

Choose the specific model for your provider:

**Anthropic Models:**
- Claude Sonnet 4.5 (default, good balance of quality and speed)
- Claude Haiku (faster, lower cost)

**OpenAI Models:**
- GPT-4o (recommended)
- GPT-4 Turbo
- GPT-3.5 Turbo (fastest, lowest cost)

## Cost Considerations

AI features use your own API key and incur usage costs:
- Talk point generation: ~$0.01 per lookup
- Chat messages: ~$0.01 per exchange
- The 1024 token completion limit keeps costs low

To control costs:
- Disable "Auto-Generate Talk Points" and trigger manually
- Use a smaller/cheaper model
- Disable "Include QRZ Profile" to reduce input tokens
