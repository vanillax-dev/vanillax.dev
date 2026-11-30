---
title: "MK3 Galaxytrader"
lang: en
original_id: 63
translation_id: 64
original_url: "https://crapcode.dev/en/getting-started/ship-order-settings/mk3-galaxytrader.html"
exported: 2026-10-15
---

## Galaxy Trader MK3

The main **autonomous roaming trader** order. Ships look for profitable buy-and-sell pairs on their own, queue vanilla trade orders, earn **XP from profit**, and respect pilot skill limits on jump range (unless you override with global XP options).

Compared with **MK1** (one station in/out) and **MK2** (your own source and destination lists), MK3 optimizes **open-market profit**. It uses the fleet **trade cache** (per home sector), **live search** when the cache misses, optional **fallback** search with relaxed filters, and a **scheduler** so large fleets do not all scan the universe in the same frame.

### What happens on each trading cycle

- **Search:** Prefer a fast cache hit; otherwise take a scheduled live slot, build reachable space from **home**, scan offers, score trades (distance penalty, priority wares, optional faction-priority bonus for your own stations).
- **Validate:** Check docking, blacklists, trade rules (unless ignored), fleet reservations, and threat routing where applicable.
- **Execute:** Buy, fly, sell. After a completed trade the ship looks for the next one immediately. It pauses between attempts when a search finds nothing or a trade does not finish. Then it refreshes shared data, logs if enabled, and runs maintenance when needed.

For the big-picture pipeline (cache vs live vs fallback, isolated mode, scheduler), see [How Trading Works](../how-trading-works.md).

[![](../../../../assets/images/galaxy-trader/order-mk3.png)](../../../../assets/images/galaxy-trader/order-mk3.png)

| Setting | Default | Range | Description |
|---|---|---|---|
| Home Base | Current sector | Sector or Station | Where the trader operates from. Determines which trade routes are in range. |
| Max Buy Distance | Skill-based | 0–25 jumps | How far the ship travels to buy goods. Limited by pilot management skill. |
| Max Sell Distance | Skill-based | 0–25 jumps | How far the ship travels to sell goods. Limited by pilot management skill. |
| Allow Illegal Wares | Off | On/Off | Whether the ship trades contraband and illegal goods. |
| Illegal Route Filter | Off | On/Off | When Allow Illegal Wares is On, only routes where the ware is legal in every sector (buy, sell, and intermediates). Checked before committing a trade and again before each sector crossing — the ship may abort mid-route and search again if a sector becomes illegal. |
| Blocked Stations | Empty | Station list | Excluded from MK3 buy and sell trades. |
| Idle Parking | Off | On/Off | After repeated failed searches with empty cargo, park at home station or home sector (player docks preferred; undock after 60s). |
| Autoscale | Off | On/Off | After mandatory training or [Trading Academy](../../features/trading-academy.md) completion, sets **Max Buy Distance** and **Max Sell Distance** to the pilot's tier maximum. Also snaps when you enable Autoscale or swap pilots while it is on (not on passive trade XP alone). No effect when **Use Vanilla XP Only** is enabled in Global Settings. |
| Ignore Carrier/Aux Ships | Off | On/Off | Excludes carriers and auxiliary ships from trading. |
| Ignore Build Storage | Off | On/Off | Excludes build storage targets from trading. |
| Ignore Trade Rules | Off | On/Off | Bypasses station trade restrictions when searching for offers. Use with caution. |
| Ignore MK1-Supplied Stations | On | On/Off | Skips player stations that already have an MK1 Station Trader in Supply mode. Prevents your traders from competing with each other. |
| Ignore Player Pricing | Off | On/Off | Biases liquidation from your stations — **not** a hard "only buy from player" rule. When on: (1) the ship will **not sell to your player stations** (NPC buyers only); (2) when the **supplier** is your station, the buy-side cost is treated as zero for scoring and min-profit/ROI gates are skipped for that pair, so NPC sell prices count as income; (3) your station sell offers stay in the search pool. **NPC-to-NPC trades still run normally** and can still win if they score higher. Does not force every run to pull from your surplus stock. |
| Logbook Entries | On | On/Off | Enables per-trade logbook entries with immersive pilot messages. |
| Auto Wares | On | On/Off | Automatically selects profitable wares. Turn off to use a manual Ware Basket. |
| Ware Basket | Empty | Ware list | Manual ware selection. Only used when Auto Wares is off. The ship will only trade the wares you specify here. |
| Priority Wares (0.11.3) | Empty | Ware list | Wares that get a score boost when trading. Higher-priority wares are preferred over others when both are profitable. |
| Priority Score % (0.11.3) | 150% | 125–300% (step 25) | Score multiplier for Priority Wares. At 150%, priority wares get 50% higher trade score. |
| Sector Whitelist | Empty | Sector list | Sectors in this list are always allowed, even if blacklisted by threat intelligence. |
| Distance Penalty | 50% | 0–100% (step 5) | How much distance affects trade scoring. 0% ignores distance entirely (may cause long trips). 50% is balanced. 100% strongly favors nearby trades. |
| Notification Level | 1 (Normal) | 0–2 | 0=Quiet, 1=Normal, 2=Detailed messages per ship. |
| Cargo Fill Target | 0% (disabled) | 0–100% (step 5) | Minimum hold fill required to accept a trade. **0 = disabled** (accept any volume). Higher values skip small loads. Ships at 0 do not pull the shared cache floor down for other ships. |
| Prioritize Player Stations | Off | On/Off | Score bonus for empire feeding — **not** a guarantee your stations win. When on: routes where **either** the buy station **or** the sell station is player-owned get a **2× trade score** multiplier. All candidates are still scored and ranked; a much better NPC-to-NPC route can still beat a weaker player-station route. Also lists player-owned suppliers first during pairing so they are considered before per-ware limits. Combine with **Ignore Player Pricing** if you want liquidation runs to score more competitively. |

### Practical tips

- **Home base:** The home **sector** selects which **cache bucket** the ship shares with others. Same home sector = same cache; different homes spread the fleet across markets.
- **Buy vs sell distance:** Tight **Max Sell** keeps deliveries local; wide **Max Buy** lets the ship chase cheap supply. New pilots cannot use high values until they level.
- **Ignore Player Pricing vs NPC runs:** This is **not** "only buy from my stations." It makes player-supplier liquidation routes viable (zero buy cost in scoring, NPC buyers only) while **NPC-to-NPC trades remain eligible**. If a plain market run scores higher after distance and profit gates, the ship takes it.
- **Prioritize Player Stations:** A **2× score nudge** when either leg touches your station — not a forced route. Turn on when you want empire feeding to matter; leave off for pure credit chasing.
- **Ware control:** Turn off **Auto Wares** and use **Ware Basket** for specialist ships (e.g. only energy cells). **Priority Wares** nudges scoring without hard-blocking other goods.
- **Threats:** If ships stop entering sectors, check threat / blacklist settings and the **Sector Whitelist** escape hatch for safe corridors.

### If the ship rarely trades

- No profitable loop inside current ranges, or **Min Player Money** / money-cap logic is blocking searches (see Global Settings).
- Pilot skill still at 1–3 jumps — expand home-adjacent industry or train the pilot.
- Scheduler backlog: other ships are using live-search slots; wait briefly or tune performance limits in Global Settings.
- Use the in-game **GT Diagnose** tool on the ship for a concrete reason string.

### MK3 flow (diagram)

*This flow matches the mod implementation: fleet scheduler and semaphores, cache-then-live pipeline, isolated and fallback price bands, MK3 faction filtering, per-trade validation (including Illegal Route Filter), in-flight route abort when that filter is on, fleet reservation, Idle Parking when search keeps failing, and vanilla trade orders.*

```mermaid
flowchart TD
ML[Main loop] --> P0[Autoscale may snap max buy and sell]
P0 --> MN[Maintenance and training]
MN --> RG{Ship registered in GT?}
RG -->|No| RGW[Wait briefly] --> RG
RG -->|Yes| CB{Cargo on board?}
CB -->|Yes| FS[Find_Sell clearance sell-only search]
CB -->|No| EG{Money above MinPlayerMoney plus buffer?}
EG -->|No| BACK[Cooldown insufficient funds]
EG -->|Yes| GX{Global money cap blocking fleet?}
GX -->|Yes| BACK
GX -->|No| PRW[Optional ms wait for pending TradeFound]
PRW --> SRQ[Search_Request to MD scheduler]
FS --> WAIT[Wait up to 60s interruptible]
SRQ --> WAIT
WAIT -->|Search_Go| PIPE[Search pipeline semaphore granted]
WAIT -->|Trade_Found| TFD[trade_found validation]
WAIT -->|No_Trade_Found| BL{Ship in blacklisted sector?}
BL -->|Yes| ESC[Escape toward home whitelist aware]
BL -->|No| BACK
WAIT -->|Search_InProgress| WAIT
WAIT -->|Search_Reset| ML
WAIT -->|Timeout no Search_Go| ABORT[Search_Abort drop slot] --> BACK
PIPE --> PH{Scheduler phase cache-only?}
PH -->|Yes| C1[Cache library lookup] --> SD0[Search_Done to MD] --> WAIT
PH -->|No| PV[Priority wares changed clear home cache]
PV --> CA{Shared cache hit for home sector?}
CA -->|Yes| FF0[MK3 faction blacklist filter]
CA -->|No| PF[Pathfinding blacklist-aware]
PF --> LS[Live offer scan reachable space]
LS --> BD[Price limits normal isolated fallback]
BD --> MOD{Sell-only clearance or buy-sell?}
MOD -->|Sell-only| SC[Score buyer offers for cargo]
MOD -->|Buy-sell| MT[Trade match then score]
SC --> HX{Any candidates?}
MT --> HX
HX -->|Yes| CW[Write shared cache on hits]
HX -->|No| FB{Fallback allowed not isolated?}
FB -->|Yes| FLB[Fallback search relaxed range]
FLB --> HY{Found?}
HY -->|Yes| FF0
HY -->|No| AB2[Search_Abort] --> BACK
FB -->|No| AB2
CW --> FF0
FF0 --> SD1[Search_Done with trade list] --> WAIT
TFD --> FM{Fast money check OK?}
FM -->|No| BACK
FM -->|Yes| LD[Load list from signal or buffer]
LD --> PR[Priority wares first]
PR --> VA[Per trade validate docking blacklist path profit illegal route reservation]
VA -->|All fail| BACK
VA -->|One OK| RV[Fleet reservation short TTL]
RV --> TR[Create vanilla trade orders]
TR --> RT{Illegal Route Filter sector crossing abort?}
RT -->|Yes| ML
RT -->|No| UR[Clear reservation native capacity]
UR --> AT[XP profit cache then search again immediately]
AT --> ML
BACK --> IP{Idle Parking on?}
IP -->|Yes| PARK[Park at home station or sector]
PARK --> ML
IP -->|No| ML
ESC --> ML
```

### MK3 Faction Filter

For **MK3 fleet commanders** (ships running Galaxy Trader MK3 with subordinates), a per-ship **Faction Blacklist** is available from the context menu. See [MK3 Faction Filter](../../features/mk3-faction-filter.md) for full documentation.

- **How to open:** Right-click the commander ship → Galaxy Trader → **MK3 Faction Blacklist**
- **What it does:** Lets you block trading with specific factions. The ship and its subordinates will not buy from or sell to stations owned by blocked factions. Useful when you want to avoid trading with certain NPCs (e.g. a faction you’re at war with, or one you prefer not to support).
- **Inheritance:** Subordinates inherit the commander’s faction blacklist. Changes apply to the whole fleet.
- **Ship naming:** Ships affected by a custom faction blacklist can show a prefix (e.g. "CB") in their name. Configure this in [Global Settings](../../management/global-settings.md) → Ship Naming → Custom Blacklist Tag.
