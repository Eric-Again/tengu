# Tengu 天狗

**The spirit that punishes arrogant traders.**

A fun perps terminal on Solana, built for the [Solana Perps & Prediction Markets Hackathon](https://hackathons.solana.com/hackathons/perps-and-prediction-markets) ($50,000 main track, submissions close 8 December 2026).

Live demo: **https://eric-again.github.io/tengu/**

## What it is

In the mountains of Japan, the tengu punishes the proud — warriors who overreach get humbled. In the markets, it does the same. Tengu is a perps terminal that watches that reckoning live, with a sense of humour about it. No wallet, no signup, no backend — a single static page that reads live data in your browser.

## What it shows

- **Live prices** — SOL, BTC, ETH, JUP from CoinGecko, refreshed every 30 seconds.
- **Tengu mood (fear gauge)** — a 0–100 read on the day, from the market's own moves.
- **Longs vs Shorts** — the tug-of-war on [Jupiter Perpetuals](https://jup.ag/perps), Solana's live perps venue. Short open interest is read straight from the chain (Jupiter custody accounts, `globalShortSizes`); borrow rates come from the on-chain jump model and Jupiter's public API; the JLP pool (AUM, APR) is live too. Long open interest is a snapshot (`long-oi.json`, labelled with its as-of time) because counting every long position on-chain is too heavy for a phone browser.
- **Would you survive?** — pick a coin, a side and a leverage; it shows the price that liquidates you and how far away it is.
- **Most rekt today** — the day's biggest losers across the top 100 coins.
- **The lore** — why a mountain spirit is the right mascot for leverage.

## Data sources

- Prices: [CoinGecko](https://www.coingecko.com/) (free API, no key)
- Perps: Solana mainnet via the public RPC (Jupiter Perpetuals program `PERPHjGBqRHArX4DySjwM6UJHiR3sWAatqfdBS2qQJu`) and Jupiter's public perps API (`perps-api.jup.ag/v1`, no key)
- Nothing is traded here and no funds are held. Not financial advice.

## The lore

> 驕る者久しからず — "The arrogant do not last long."

Tengu (天狗 — "heavenly dog") are the mountain spirits of Japanese folklore: half-bird, half-man, masters of the sword, and utterly unimpressed by pride. Leverage is the modern overreach. This terminal watches the answer.
