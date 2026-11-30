---
title: "Miner"
lang: en
original_id: 67
translation_id: 68
original_url: "https://crapcode.dev/en/getting-started/ship-order-settings/miner.html"
exported: 2026-10-15
---

## Galaxy Miner

An autonomous mining order that picks a resource, flies to a field, mines, and delivers to stations that want that ware. Pilots earn **Galaxy Trader-style XP** on the same progression path as traders. Set a **Home Position** (sector) and/or a **Home Station** — you need at least one. If both are empty when you assign the order, the current sector can be used as home.

**Assign To Station** (default on) makes the ship a mining subordinate of the home station; turn it off for an independent miner that still uses home only for targeting. **Station List** overrides default delivery targets when you need explicit hubs. **Mine Until %** (since v1.0.1; previously Overflow Threshold %) is the fill level where the miner stops gathering a ware for the home station and target stations.

When **Home Station** is set, gather and sell distances are measured from that station’s sector. **Home Position** alone defines the anchor for stationless miners.

### Check Demand First — delivery-first vs stockpile mode

With **Check Demand First** on (default), the miner behaves as before: it lines up buyers before picking a field, scores wares by station need, and waits when nothing can take cargo.

With it **off**, the miner mines from the **Resource Basket** without demand scoring, stockpiles until a buyer appears, and enters full-bay standby when the hold is full and overflow sell is off. Recommended for dedicated single-resource fleets where primary buyers are temporarily full.

### Why idle next to an asteroid?

With demand-first mode on, the ship can float in a rich sector and **still not mine** if no delivery target in range can use the load. Widen **Max Sell Distance**, turn off **Home Sector Only** if you need fields outside the home sector, or turn off Check Demand First for pure stockpile mining.

| Setting | Default | Range | Description |
|---|---|---|---|
| Home Station | None | Station | Delivery target and optional station assignment. When set with Home Position, distances use this station’s sector. |
| Home Position | None | Sector | Operating sector when no home station is set. Required unless Home Station alone defines your anchor. |
| Resource Basket | Ship ware basket | Ware list | Minable wares to gather. Empty uses auto-discovery from target stations, then ship mineable list. |
| Station List | Empty | Station list | Explicit delivery targets only when set. |
| Blocked Stations | Empty | Station list | Excluded from **sell** deliveries — the miner will not sell to these stations. |
| Mine Until % | 90 | 70–100% | Since v1.0.1 (previously Overflow Threshold %). Stops mining a ware for the home station and target stations once storage reaches this percent, including cargo other miners are already bringing. Cargo already aboard is still sold while a buy offer exists. |
| Allow Overflow Sell To Others | Off | On/Off | When the home station and target stations are not buying that ware, sell to other stations in range. **Player Stations Only** limits that search to your stations. Respects **Allow Illegal Wares**. |
| Check Demand First | On | On/Off | On = demand scoring before mining (default). Off = stockpile from Resource Basket until buyers exist. |
| Assign To Station | On | On/Off | Assign as miner subordinate of home station. |
| Player Stations Only | Off | On/Off | Only deliver to player-owned stations. |
| Allow Illegal Wares | Off | On/Off | Whether overflow and sell paths may use contraband. |
| Illegal Route Filter | Off | On/Off | With Allow Illegal Wares on, only routes where the ware stays legal in every sector on the path. Enforced before each sector crossing in flight. |
| Home Sector Only | Off | On/Off | Limits mining to the home sector. Selling uses **Max Sell Distance**. At 0, sales cover the home cluster. |
| Idle Parking | Off | On/Off | After repeated failed work searches, park at home station or home sector (player docks preferred; undock after 60s). |
| Autoscale | Off | On/Off | After mandatory training or Trading Academy completion, snap gather/sell distance sliders to the pilot’s tier max. A stored distance of 0 becomes tier max when enabled. |
| Physical storage abort % | 20 | 0–100% | For pilots level 6+: stop mining the current ware when station physical stock plus fleet miners’ in-flight cargo would exceed current stock by this percentage. Uses live cargo counts. 0 = disabled. Skipped in stockpile mode (Check Demand First off). |
| Mining Drones to Buy | 5 | 0 – unit capacity | Collector drones bought when the ship has **zero** of the needed type. 0 = manage drones manually. |
| Max Gather Distance | 0 (skill cap) | 0–25 jumps | How far to mine. 0 = home/current sector only. Capped by pilot level in GT XP mode. |
| Max Sell Distance | 0 (skill cap) | 0–25 jumps | How far to deliver. 0 = home/current sector only. Home station always reachable. |
| Logbook Entries | On | On/Off | Queue-time cargo sale/delivery logbook messages (XP handling unchanged). |
| Notification Level | 1 | 0–2 | 0=Quiet, 1=Normal, 2=Verbose. |

Global option **Scale Resource Probe Scan by Pilot Level** (off by default, in [Global Settings](../../management/global-settings.md) → Galaxy Miner) shortens scan wait for high-level GT pilots when GT XP mode is on. **Auto-deploy resource probes** was removed — manually deployed probes still help discovery scans.

### One loop in plain terms

- Refresh home and sector. **Home Sector Only** keeps gathering in the home sector; sales still follow **Max Sell Distance**.
- If **Check Demand First** is on, resolve delivery targets and score wares by need (requires a **discovered** mineable field per ware); if off, pick from Resource Basket and stockpile.
- Find a mineable field in gather range; mine; **Physical storage abort %** may stop the current ware when fleet fill would exceed station headroom.
- Deliver or overflow-sell within distance limits; restock collector drones through GT Maintenance when needed.

### If the ship idles or wanders wrong

- No home configured — set **Home Position** and/or **Home Station**.
- Demand-first: no buyers in range — widen sell distance or enable overflow.
- Demand-first with mixed cargo — if one ware is blocked at all primary stations, the miner sells that overflow cargo **before** resuming mining for the selected ware.
- Stockpile mode: hold full and no overflow — enable overflow sell or wait for demand.
- **Home Sector Only** keeps mining in the home sector. Sales still use **Max Sell Distance**, and 0 covers the home cluster.
- Missing collector drones on capital miners — set **Mining Drones to Buy** or restock manually.

### Galaxy Miner Quick Setup (60 seconds)

1. Assign **Galaxy Miner**.
2. Set **Home Station** and/or **Home Position**.
3. Tune gather/sell distance or enable **Autoscale**.
4. Restrict wares with **Resource Basket** if needed.
5. Enable overflow or turn off **Check Demand First** for dedicated stockpile fleets.

```mermaid
flowchart TD
X1[Next mining cycle] --> X1a{Home position or station set?}
X1a -->|No| ERR[Stand by configure home]
ERR --> X1
X1a -->|Yes| X2[Maintenance drones training Autoscale distances]
X2 --> FULL{Hold cannot take another unit?}
FULL -->|Yes| SELL[Sell cargo already aboard]
SELL -->|Sold| X11
SELL -->|No buyer| WAITSELL[Wait and retry the sale]
WAITSELL --> X1
FULL -->|No| X2a{Check Demand First?}
X2a -->|Yes| X3[Plan delivery who needs ore in sell range]
X2a -->|No| X4[Resource Basket stockpile no demand scoring]
X3 --> X5[Score need match wares]
X4 --> X6
X5 --> X6{Mineable field in gather range?}
X6 -->|No| X10{Idle Parking on repeated fail?}
X10 -->|Yes| PARK[Park at home]
PARK --> X1
X10 -->|No| WAIT[Wait recheck]
WAIT --> X2a
X6 -->|Yes| X8[Mine. Home Sector Only stays in the home sector]
X8 --> PS{Physical storage gate exceeded?}
PS -->|Yes| SW[Sell existing cargo or rescore ware]
SW --> X2a
PS -->|No| X9{Bay full demand off no overflow?}
X9 -->|Yes| STBY[Full bay standby notify]
STBY --> X2a
X9 -->|No| X7[Sell to home and targets while they buy. Other stations only if none are buying and overflow is on]
X7 --> X11[Earn XP]
X11 --> X1
```
