---
title: "Galaxy Trader for X4: Foundations"
lang: en
original_id: 1
translation_id: 41
original_url: "https://crapcode.dev/en/index.html"
exported: 2026-10-15
---

Galaxy Trader is an automated trading mod for X4: Foundations. You assign a ship an order. It looks for trades, flies them, and the pilot gains experience.

## What Does It Do?

The trade cache is what keeps a fleet from scanning the whole market on every ship. The first ship at a home sector does that scan. Ships that share the home reuse those routes. A short reservation stops two ships from taking the same deal. [Fleet Coordination](features/fleet-coordination.md) does this, and it is on by default in [Global Settings](management/global-settings.md). Most of the fleet then reads the cache. Only a few ships search live at the same time. How the search, the cache, and the reservation fit together is in [How Trading Works](getting-started/how-trading-works.md).

- **Trade cache** — Shared routes for ships with the same home. Later ships skip the full market scan.
- **Pilot Progression** — Pilots earn XP with every trade, level up through six ranks (Apprentice to Long-Distance Merchant), and unlock new abilities as they grow. Higher-level pilots trade farther, avoid threats, repair themselves, and restock defensive equipment automatically.
- **Trading orders** — **MK3** roams for profit. **MK4** supplies your stations. **MK2** moves wares between stations you list. **MK1** sells the products of one of your stations. **Galaxy Miner** gathers resources and delivers them.
- **Threat Intelligence** — Pilots detect hostile ships, blacklist dangerous sectors, and reroute around threats.
- **Automatic Maintenance** — Ships repair themselves when damaged, restock countermeasures and drones.
- **Ship Modifications** — Engine and ship mods are automatically installed based on pilot level.
- **Dynamic Ship Naming** — Ship names show rank, level, XP, and current activity in real time.
- **In-Game Fleet Management (in development)** — A dedicated fleet panel shows all traders at a glance.
- **Powerful Diagnostics** — Right-click any trader for a full diagnostic report.
- **MK3 Faction Filter** — Fleet commanders can block trading with specific factions.

## Getting Started

If you're new to Galaxy Trader, start here:

1. [Installation](getting-started/installation.md) — How to install the mod
2. [Quick Start Guide](getting-started/quick-start-guide.md) — Get your first trader running in five minutes
3. [Ship Order Settings](getting-started/ship-order-settings/index.md) — All per-ship settings explained

## Feature Guides

Every feature, with a link to its guide, is listed under [Features](features/index.md).

## Management & Configuration

- [Global Settings](management/global-settings.md) — The central settings menu
- [Fleet Management UI](management/fleet-management-ui.md) (in dev)— The fleet overview panel
- [Pilot Exchange](features/pilot-exchange.md) — Assign highest-level pilots to largest ships
- [Diagnose Tool](features/diagnose-tool.md) — Diagnostics for individual ships
- [Performance Tuning](help/performance-tuning.md) — Optimizing for large fleets

## Help

- [Frequently Asked Questions](faq.md) — Frequently asked questions
- [Troubleshooting](help/troubleshooting.md) — Common problems and solutions
- [Support](support.md) — Where to get help
- [Privacy Policy](../privacy.md) — Data protection and GDPR information
