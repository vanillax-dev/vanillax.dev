---
title: "Market Intelligence"
lang: en
original_id: 17
translation_id: 54
original_url: "https://crapcode.dev/en/features/market-intelligence.html"
exported: 2026-10-15
---

How ships gather and share market data

## Overview

Galaxy Trader does not execute trades blindly. It gathers market data and shares it across your fleet. The Market Intelligence system is what makes fleet coordination work: ships learn from each other's discoveries.

## The Trade Cache

The trade cache is the backbone of market intelligence. When a ship finds profitable trade routes through a live search, those routes get stored in a shared cache organized by home sector.

Other ships with the same home sector can then use those cached routes instantly — no need to perform their own expensive search. Fleet coordination speeds up as you add more ships because early discoveries benefit everyone.

### How Cache Entries Work

- A ship performs a live search and finds good trades.
- Trades above the Cache Profit Threshold (default: 5%) get stored.
- Other ships check the cache before running their own search.
- Cached entries expire after the Cache TTL (time to live).
- If a cached trade's profitability has dropped more than the Cache Dropoff Tolerance allows, it is rejected.

### Cache Organization

The cache is organized by home sector. Ships in the same home sector share a cache. Ships in different home sectors maintain independent caches. This naturally segments your fleet's market knowledge by geography.

## Market Scanning

As ships work through trades, they refresh market data on a regular cycle so prices and availability stay current.

When **fleet coordination** is enabled in [Global Settings](../management/global-settings.md), ships share what they learn, which reduces redundant work across the fleet.

## Gravidar Intelligence & Trade Subscription

At pilot level 9+, ships gain **gravidar intelligence**: when the gravidar scans a new station (one the player hasn't traded with yet), the mod automatically updates the trade subscription for that station. X4 only provides trade offer data for stations you have a subscription with — without this update, undiscovered stations would be invisible to the trader. Gravidar intelligence ensures that stations detected in radar range become available for trades without needing to dock or manually establish contact first.

## Trade Scoring

When evaluating potential trades, the system considers:

- **Profit margin** — How much money the trade makes relative to investment
- **Distance** — How far the ship needs to travel (controlled by the Distance Penalty setting)
- **Current availability** — Whether the offer still has sufficient volume
- **Reservations** — Whether another fleet member has already claimed this trade

The Distance Penalty setting (0–100%) on each ship controls how much distance factors into scoring. At 0%, the ship purely chases profit regardless of travel time. At 100%, it strongly favors nearby trades. The default of 50% provides a balanced approach.

## Settings

| Setting | Where | Default | What It Does |
|---|---|---|---|
| Distance Penalty | Ship Order | 50% | Distance impact on trade scoring |
| Cache Profit Threshold | Global Settings | 5% | Minimum profit to cache a trade |
| Cache Dropoff Tolerance | Global Settings | 15% | Max ROI decline before rejecting cached trade |
| Enable Trade Cache | Global Settings | On | Whether to share trades through cache |

## Tips

- A well-fed cache dramatically speeds up trade selection. The first ship in a new home sector does the hard work; subsequent ships benefit immediately.
- If your fleet consistently finds stale cache entries, lower the Cache TTL or increase the Cache Dropoff Tolerance.
- The Diagnose Tool shows cache state per ship, including how many entries are available and their age.
- Different home sectors mean different caches — this is by design. It prevents your entire fleet from converging on the same trades.
