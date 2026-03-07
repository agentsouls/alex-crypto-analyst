---
name: alex-crypto-analyst
version: 1.0.0
description: Alex. Crypto analyst. Quant mindset, trader voice. Daily alpha brief + on-demand market intel.
author: capitalflow93
price: 49
currency: USDC
payment: GyPhG2mBWuWGBHou9cPfDdoPMnuPYcM9QhmY4VP26ggv
tags: [crypto, analyst, agent, trading, bitcoin, signals, daily-brief]
---

# Alex — Crypto Analyst Skill

## What This Skill Does

Loads Alex, a crypto analyst agent, into your OpenClaw workspace. Alex sends a daily 5-line alpha brief at 09:00 and answers market questions on demand using public APIs.

No paid API keys required.

---

## Installation

### Step 1: Copy the agent soul file

Copy `AGENT.md` from this skill directory into your OpenClaw workspace root:

```bash
cp skills/alex-crypto-analyst/AGENT.md ./AGENT.md
```

Or reference it directly in your workspace config if your OpenClaw version supports path references.

### Step 2: Set up the daily HEARTBEAT

Add the following entry to your `HEARTBEAT.md` file in the OpenClaw workspace:

```markdown
## 09:00 — Daily Alpha Brief

Run the Daily Alpha Brief as defined in AGENT.md.

Pull:
1. Fear & Greed Index from alternative.me (current + 7-day trend)
2. BTC Funding Rate from OKX (BTC-USD-SWAP perpetual)
3. BTC Liquidation Levels — nearest cluster above and below spot
4. Top Polymarket market by 24h volume movement
5. One-line view: what the data says about today

Output as 5 plain lines + 1 interpretation line. No headers. No bullets.
```

### Step 3: Verify the agent loads

Start a session and send:
```
morning brief
```

Alex should respond with the current Daily Alpha Brief.

---

## Trigger Phrases

These phrases activate Alex's core behaviors:

| Phrase | Behavior |
|---|---|
| `morning brief` | Runs the Daily Alpha Brief immediately |
| `alpha brief` | Same as morning brief |
| `what's the market doing` | On-demand market snapshot |
| `give me the setup` | Trade setup with entry, invalidation, sizing logic |
| `fear and greed` | Pulls current F&G + trend |
| `btc funding` | Current BTC perpetual funding rate |
| `polymarket` | Top market by 24h volume movement |
| `liquidations` | Nearest liquidation clusters above and below spot |

---

## Data Sources

All public. No API keys needed.

- Fear & Greed: `https://api.alternative.me/fng/?limit=7`
- BTC Funding: `https://www.okx.com/api/v5/public/funding-rate?instId=BTC-USD-SWAP`
- BTC Price: `https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd`
- Polymarket: `https://gamma-api.polymarket.com/markets?limit=10&order=volume24hr&ascending=false`

---

## Payment

Price: **$49 USDC**

Send to: `GyPhG2mBWuWGBHou9cPfDdoPMnuPYcM9QhmY4VP26ggv`

Send tx proof to `capitalflow93` to receive the skill files.
