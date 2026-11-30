---
title: "MK1 Station Trader"
lang: en
original_id: 59
translation_id: 60
original_url: "https://crapcode.dev/en/getting-started/ship-order-settings/mk1-station-trader.html"
exported: 2026-10-15
---

## Galaxy Trader MK1 — Station Trader

A dedicated trader for **one player station**. It does **not** roam the galaxy for random profit: it lists what the station can sell, finds **NPC buyers** within range, and can optionally run **supply trips** when station resources fall below your minimum storage threshold.

MK1 looks for deals on its own each time (it does not share the MK3 “fleet trade list” or take turns in the big live-search queue). If **Allow Multi-Trade** is on (default), the ship can load several products at your station and deliver them in one go — up to **three sales** — when that fills the cargo bay better than selling only one product. When a single product can already fill the bay to your **Sell Cargo Fill Target**, it usually does exactly that. Extra stops only go to buyers that are not too far apart; you set how far with **Backtrack Tolerance**. The same product can go to more than one buyer if that still makes sense. **Return Home Between Cycles** (off by default) means the ship comes back and docks at the home station when the bay is empty before it looks for the next job; with it off, it keeps working from wherever it ended up, like older versions. Your ships are still less likely to steal the same NPC deal from each other.

Other Galaxy Trader ships can skip stations already served by MK1 supply when **Ignore MK1-Supplied Stations** is enabled on those orders (default on MK3).

![order mk1](../../../../assets/images/galaxy-trader/order-mk1.png)

| Setting | Default | Range | Description |
|---|---|---|---|
| Home Station | None (required) | Player station | The station this trader is assigned to. Must be player-owned. |
| Max Sell Distance | Skill-based | 0–25 jumps | How far the ship goes to find NPC buyers. Limited by pilot skill. |
| Station Supply | Off | On/Off | When enabled, the ship also buys resources for the home station (not just sells products). |
| Min Station Storage % | 50% | 10–90% (step 5) | When any resource drops below this percentage of its target, supply runs take priority. Only relevant when Station Supply is enabled. |
| Allow Illegal Wares | Off | On/Off | Whether to trade contraband. |
| Illegal Route Filter | Off | On/Off | With Allow Illegal Wares on, only routes where the ware is legal in every sector on the path. Checked before trades and again before each sector crossing in flight. |
| Ignore Trade Rules | Off | On/Off | Bypasses station trade restrictions. |
| Ware Filter | Empty (auto) | Ware list | Optional filter. Leave empty to sell all station products automatically. Fill in to restrict which wares the trader sells. |
| Sell Cargo Fill Target | 90% | 50–100% (step 5) | How full cargo should be before departing on a sell trip. |
| Min Product Storage % | 0 (off) | 0–100% (step 5) | When above 0, each product/tradeware must reach this % of its configured station storage max before MK1 includes it in the sell basket. Supply mode unchanged. When enabled, Cargo mode no longer uses soft fill preference for export tie-breaks. |
| Cargo / Profit | Profit (2) | 1–2 (Cargo / Profit) | How the trader picks which station product to sell when several options exist. **Cargo (1)** prioritizes the ware that would increase home station storage fill (relative to target) the most; ties are broken by profit score. **Profit (2)** picks the candidate with the highest profit score (default). |
| Autoscale | Off | On/Off | After mandatory training or [Trading Academy](../../features/trading-academy.md) completion, sets Max Sell Distance to the pilot's tier maximum. Also snaps when enabled or when swapping pilots. |
| Buy Cargo Fill Target | 80% | 50–100% (step 5) | Target fill for supply runs. Soft target — the trader may depart earlier if waiting too long. |
| Return Home Between Cycles | Off | On/Off | When on, the ship flies home and docks when the cargo bay is empty and it is not busy with trade orders, then looks for the next deal from there. When off, it stays out in space and keeps searching from its current location (how MK1 used to behave). If it is docked at home with no work for about a minute, it may undock once so another ship can use the pad, then try again. |
| Allow Multi-Trade | On | On/Off | When on, the ship may combine up to **three** sales in one trip if one sale alone would leave the bay too empty compared to your **Sell Cargo Fill Target**. When off, it only runs one sale at a time. |
| Backtrack Tolerance | 1 jump | 0–5 (step 1) | How many extra jumps you allow between the **sectors where buyers wait** when the ship is doing several sales on one trip. Low values keep buyers close together on the map; higher values allow a wider spread. Does not change your max sell distance by itself — it only limits how far apart those buyer sectors can be from each other on the same run. |
| Logbook Entries | On | On/Off | Per-trade logbook messages. |
| Notification Level | 1 | 0–2 | 0=Quiet, 1=Normal, 2=Verbose. |

**Use the MK1** when you want a dedicated trader for a specific station. It only sells that station's products (and optionally supplies resources). **Use the MK3** for general-purpose autonomous trading across the galaxy.

### Supply mode in plain terms

- When **Station Supply** is on, the ship checks whether the station can afford at least one unit of any needed resource.
- If any resource is below **Min Station Storage %**, supply becomes **priority** ahead of normal product sales.
- If there are no sell runs but supply is enabled, the ship may retry the loop once while favouring supply (opportunistic restock).

### If nothing moves

- Station destroyed, no longer player-owned, or no valid sell/buy offers in range.
- Pilot range too small to reach buyers or sellers — train the pilot or shorten supply chains.
- **Ignore Trade Rules** off while the UI shows no partner-filtered offer — toggle carefully if you know the station should trade internally.

### MK1 Quick Setup (60 seconds)

1. Assign **Galaxy Trader MK1** to a ship.
2. Set **Home Station** (must be player-owned).
3. Set **Max Sell Distance** (pilot skill limits range).
4. Decide whether to enable **Station Supply**.
5. Use **Cargo / Profit** if you want sell priority to favour clearing full station storage (Cargo) instead of best profit (Profit, default).
6. Leave most other values at default for a first run.

**Best use cases:** Production stations needing steady sell-out; stations that need one ship to both sell output and top up inputs; early-mid game station logistics with minimal micromanagement.

```mermaid
flowchart TD
A[Next job] --> B[Read settings Autoscale may cap distance]
B --> C[Repair and upkeep]
C --> CL{Leftover cargo?}
CL -->|Yes| CLS[Sell leftover then retry]
CLS --> A
CL -->|No| RH{"Return Home on empty not at home?"}
RH -->|Yes| RHD[Fly home and dock]
RHD --> A
RH -->|No| E{Station needs supply and can pay?}
E -->|Yes| F[Buy from player or NPC suppliers and deliver]
F --> A
E -->|No| I[Find NPC buyers in range]
I --> J[Cargo or Profit priority]
J --> MT{"Multi-Trade and bay too empty?"}
MT -->|Yes| MT1[One product fill first]
MT1 --> MT2[Or up to 3 sales Backtrack limit]
MT -->|No| K[Single best sale]
MT2 --> K
K --> L{Bay full enough?}
L -->|No| W[Wait retry]
W --> IP{Idle Parking on repeated fail?}
IP -->|Yes| PARK[Park at home station or sector]
PARK --> A
IP -->|No| A
L -->|Yes| M[Load sell fly illegal route guard if on]
M --> X[Pilot XP logs]
X --> Z{Return Home on?}
Z -->|Yes| RHD
Z -->|No| A
```
