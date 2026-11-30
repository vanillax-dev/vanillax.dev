---
title: "MK2 Distribution Trader"
lang: en
original_id: 61
translation_id: 62
original_url: "https://crapcode.dev/en/getting-started/ship-order-settings/mk2-distribution-trader.html"
exported: 2026-10-15
---

## Galaxy Trader MK2 — Distribution Trader

*Since **v0.15.14**: **auto-source** mode (destination-only, NPC market buy) and **Supplier Price Cap**.*

MK2 is for **your own station network**: it moves cargo to stations you list as **destinations**, using each station's storage level versus its target. It does **not** hunt the galaxy for NPC profit runs — use **Galaxy Trader MK3** (or MK4 Supply) for market-wide trading.

Two supply styles: **classic distribution** — fill both **Source List** and **Destination List** and MK2 pulls surplus from your sources; **auto-source** — leave **Source List** empty, set destinations only, and MK2 buys from NPC market sell offers within **Max Distance** (player-owned suppliers preferred first, then cheapest under **Supplier Price Cap**). A **threshold-based** distributor for classic mode: sources need enough surplus before they feed others; destinations get priority when they drop into the **Min** band. The script scores routes in both directions when **Bidirectional Mode** is on (not in auto-source), applies a **sticky lane** bias toward the last delivery station, and optional **Ignore Offer Settings** enables internal ware-exchange transfers between your stations.

![order mk2](../../../../assets/images/galaxy-trader/order-mk2.png)

| Setting | Default | Range | Description |
|---|---|---|---|
| Home Station | None | Station | Anchor/context station for the distribution network. |
| Home Sector | None | Sector | Optional sector anchor for **Idle Parking** when no home station is set. |
| Destination List | Empty | Station list | Stations to deliver wares to (shortage). Required for auto-source when sources are empty. |
| Source List | Empty | Station list | Stations to pull wares from (surplus). Leave empty for auto-source (market buy). |
| Min Storage % | 20 | 0–98 | Receiver "needs help" zone — the station *receiving* cargo on a run gets priority when at or below this %. With Bidirectional off, that is Destination List only. See [Storage Thresholds](#storage-thresholds). |
| Static Storage % | 40 | 0–99 | Supplier gate — the station *giving* cargo must be above this % to supply at all. See [Storage Thresholds](#storage-thresholds). |
| Max Storage % | 70 | 0–100 | Supplier surplus — above this %, the giving station can supply even non-urgent receivers. See [Storage Thresholds](#storage-thresholds). |
| Bidirectional Mode | Off | On/Off | When on, MK2 scores **Source→Dest and Dest→Source** (no trades within the same list). Min/Static/Max still mean receiver urgency / supplier gate / supplier surplus — but a Source List station can be the receiver on a reverse run. Off = one-way Source→Dest only; the three thresholds stay independent (no forced Min < Static < Max ladder). |
| Ignore Offer Settings | Off | On/Off | Allows internal storage transfers via ware exchange (e.g. research buffer → trading station) without normal buy/sell offers on those stations. Independent from Ignore Trade Rules. |
| Auto Wares | On | On/Off | Auto-selects valid station wares. Recommended ON. |
| Ware Basket | Empty | Ware list | Manual ware control. Only used when Auto Wares is off. |
| Max Distance | Skill-based | 0–25 jumps | How far the ship travels. Limited by pilot management skill. In auto-source, caps how far MK2 searches for NPC sell offers. |
| Supplier Price Cap | 90 | 0–200 | Maximum relative price when buying from NPC suppliers (since v0.15.14). Applies in auto-source and when an NPC station is in Source List. 100 = galaxy average; 90 = up to 10% above average (default). Lower = more lenient (allows higher buy prices); higher = stricter. Player-owned suppliers are always preferred first (cap does not apply to them). |
| Allow Illegal Wares | Off | On/Off | Whether to trade contraband. |
| Illegal Route Filter | Off | On/Off | With Allow Illegal Wares on, legal route only; enforced in flight at sector crossings. |
| Logbook Entries | On | On/Off | Since v0.17.5. Writes MK2 supply lines to the logbook. Assist subordinates inherit it. |
| Idle Parking | Off | On/Off | After repeated failed searches with empty cargo, park at home station or home sector. |
| Autoscale | Off | On/Off | After training or [Trading Academy](../../features/trading-academy.md), snap Max Distance to pilot tier cap. |
| Ignore Trade Rules | Off | On/Off | Bypasses station trade restrictions. |
| Allow Low Volume | Off | On/Off | Accept low-quantity trades (pilot L6+ / critical destinations still gate when this mode may activate). |
| Low Volume Floor % | 10 | 1–50 | Minimum volume floor when Allow Low Volume is on. Uses this slider as-is (1–50); pilot level no longer raises the floor. |
| Fleet Coordination | On | On/Off | Reservation-sharing; reduces ship collision on same routes. |
| Notification Level | 1 | 0–2 | 0=Quiet, 1=Normal, 2=Verbose. |

**MK1 vs MK2 vs MK3:** MK1 is tied to **one** home station's sell list and optional supply. MK2 balances **many** destinations (from your stations or the NPC market) by ware. MK3 roams for profit on the open market.

### Auto-source mode (destination-only, since v0.15.14)

Leave **Source List** empty and fill **Destination List**. MK2 buys matching wares from NPC (and player) sell offers within **Max Distance**, then delivers to your destinations. **Bidirectional Mode** is forced off. Classic source storage gates (Static / Max surplus) do not apply — only destination urgency (Min) and the **Supplier Price Cap** shape which NPC offers are acceptable. Best when you want a lightweight "feed my factories" runner without maintaining a source list (similar spirit to MK4, but with fixed destination stations).

### One cycle in plain terms

- Reload order settings and cap **Max Distance** by pilot skill.
- Build valid destination list (and source list unless auto-source).
- Resolve which wares matter: **Auto Wares** matches source outputs to destination needs (classic), or destination needs only (auto-source), or use **Ware Basket** when Auto Wares is off.
- Score buy/sell pairs using storage thresholds, fairness, minimum amounts, sticky lane, and (classic + Bidirectional on) both Source→Dest and Dest→Source in the *same* search; pick the single best run.
- Fly that run, then wait with a short jitter before searching again.

### If nothing moves

- Every source is still below **Static Storage %** — nothing is allowed to supply yet (classic mode only).
- No NPC sell offer within **Max Distance** under **Supplier Price Cap** — lower the slider (more lenient) or increase distance (auto-source or NPC sources).
- No destination is urgent enough and no source is in the **overflow** band — thresholds may be too strict for your production rhythm.
- Lists empty, stations destroyed, or **Max Distance** too low for the chain you expect.
- Stray cargo on board. The ship unloads it at a listed station before the next distribution run. With **Ignore Offer Settings** on, your stations can take that cargo into free storage even without a buy offer.
- Turn on **Allow Low Volume** and set **Low Volume Floor %** if you want to accept small shuttle-sized loads on large holds.

### MK2 Quick Setup (60 seconds)

**Classic:** 1. Assign **Galaxy Trader MK2**. 2. Set **Home Station**. 3. Fill **Destination List**. 4. Fill **Source List**. 5. Keep defaults for **Min/Static/Max Storage**. 6. Enable **Bidirectional** only if you want Dest→Source balancing (leave off for strict one-way Source→Dest).

**Auto-source:** Steps 1–3 only — leave **Source List** empty. Tune **Supplier Price Cap** (default 90) if NPC buys are too expensive or too scarce.

**Best use cases:** Multi-station production chains; hub-and-spoke player logistics; stabilizing station storage levels without manual repeat orders.

### Example setups

Keep **Auto Wares** on unless you need a manual **Ware Basket**. Thresholds below use the defaults **20 / 40 / 70** unless noted.

#### 1. One-way product drain (Bidirectional off)

**Goal:** Empty a producer into one or more consumers. No reverse feeding.

- **Source List:** Food factory (BoFu, Medical Supplies)
- **Destination List:** Trading hub and/or other stations that buy those products
- **Bidirectional:** Off

MK2 only moves Source→Dest. Inputs for the food factory (water, energy) are *not* hauled by this order — use another MK2, MK4, or miners for that.

#### 2. Auto-source factory feed (no Source List)

**Goal:** Keep factories stocked without maintaining your own supplier list.

- **Source List:** Empty
- **Destination List:** Factories that need resources
- **Bidirectional:** Forced off
- **Supplier Price Cap:** 90 (lower if buys are too rare; raise if buys are too expensive)

MK2 buys matching NPC (and player) sell offers within **Max Distance** and delivers to the listed destinations.

#### 3. Two-station bidirectional balance

**Goal:** Two player stations that both produce and consume each other's wares.

- **Source List:** Station A
- **Destination List:** Station B
- **Bidirectional:** On

Same search scores A→B and B→A. Min applies to whoever is receiving on that run. Leave Bidirectional off if you only want A→B.

#### 4. Three stations, mixed wares (products out + inputs in)

**Goal:** One complex that both exports products and receives inputs from sibling stations — the usual "factory + suppliers + hub" triangle.

- **Station F — Food complex:** produces BoFu and Medical Supplies; needs Energy Cells and Water
- **Station W — Water plant:** produces Water (may need Energy Cells)
- **Station E — Energy plant:** produces Energy Cells
- **Station H — Trading hub** (optional but recommended): buys BoFu / Medical Supplies

**Lists:**

- **Source List:** Food complex (F)
- **Destination List:** Trading hub (H), Water plant (W), Energy plant (E)
- **Bidirectional:** On
- **Auto Wares:** On

**What MK2 does:**

- **Forward (F→Dest):** Hauls BoFu / Medicine from F to the hub when the hub is urgent (≤ Min) or when F is in overflow (> Max).
- **Reverse (Dest→F):** Hauls Water from W→F and Energy from E→F when F's inputs drop into the Min band — F is the *receiver*, so Min applies to F even though it sits on the Source List.
- Peer trades within the Destination List (e.g. E→W) are **not** done by this order. Put Energy on Source and Water on Dest (or a second MK2) if you need that leg.

```mermaid
flowchart LR
F[Food complex F
Source List
BoFu Med out
Energy Water in]
H[Trading hub H
Dest List]
W[Water plant W
Dest List]
E[Energy plant E
Dest List]
F -->|Forward products| H
W -->|Reverse water when F urgent| F
E -->|Reverse energy when F urgent| F
```

**Tuning tip:** If raising Min makes the fleet suddenly prefer feeding F instead of exporting products, that is expected with Bidirectional on — Min is receiver urgency. For export-only behavior, turn Bidirectional off and feed F with a second order (auto-source MK2 or MK4).

#### 5. Hub-and-spoke with several sources

**Goal:** Several producers feed one hub.

- **Source List:** Multiple factories / refineries
- **Destination List:** One trading hub (or a few)
- **Bidirectional:** Off (unless the hub should also push surplus back to factories)

Fairness / sticky-lane scoring spreads work across sources so one factory is not drained exclusively.

### Storage Thresholds

These three percentages define how MK2 decides *when* to move wares. Storage is measured as **current amount ÷ target amount × 100** for each ware at each station.

**Important:** Min / Static / Max apply to the **role on that run** (who receives vs who supplies), not permanently to "Destination List" vs "Source List". With Bidirectional off, roles match your lists (Source supplies, Destination receives). With Bidirectional on, Dest→Source reverse runs swap those roles for scoring.

| Threshold | Role | What it controls |
|---|---|---|
| **Min Storage %** | Receiver urgency | The station *receiving* cargo with storage **≤ Min** is in the "needs help" zone and gets **priority**. When the supplier has only moderate surplus (between Static and Max), it will *only* supply receivers below Min. |
| **Static Storage %** | Supplier gate | The station *giving* cargo with storage **≤ Static** is **never used** as a supplier. It must have *more* than this % to give. Static is also the scoring baseline: the higher above Static, the more attractive the supplier. |
| **Max Storage %** | Supplier surplus | When the giving station has storage **> Max** *and* is at least 10% above the receiver, it can supply **even non-urgent** receivers (those above Min). This is "overflow" distribution. |

**How they work together:**

- With Bidirectional **on**, the mod enforces **Min < Static < Max** (raising Min can bump Static/Max up automatically).
- With Bidirectional **off**, the three values stay independent (e.g. high Min with low Static is allowed for one-way fill/drain).
- Supplier below Static → never gives.
- Supplier between Static and Max → supplies only receivers below Min (urgent).
- Supplier above Max → can supply any receiver (with a 10% gap to avoid ping-pong).

**Example (defaults 20 / 40 / 70, one-way):** Supplier at 50% and receiver at 25%: supplier above Static (40) and receiver above Min (20) → no trade — receiver is "okay." Supplier at 80% and receiver at 30%: supplier above Max (70), and 80 > 30+10 → trade allowed (overflow).

**Bidirectional example:** Factory on Source List at 80% water; water producer on Destination List; Bidirectional on. With Min at 20, the factory is not urgent as a receiver (80% > 20), so product exports Source→Dest usually win. Raise Min to 90 and the factory's water (80% ≤ 90) becomes urgent — MK2 prioritizes Dest→Source water to the factory. That is Min working on the *receiver*, not Min being "reversed" onto the Source List.

**Tip:** Want only Source→Dest (export products, no reverse feed)? Leave **Bidirectional** off. Want stations to balance both ways? Turn it on and tune Min as "how empty a receiving station must be before it gets priority" — including Source List stations when they receive.

**Practical starter values:** Conservative: 20 / 40 / 70. More aggressive balancing: 25 / 45 / 75.

#### Bidirectional scoring (roles)

With Bidirectional on, every Source–Destination pair is scored both ways. Min / Static / Max follow the *role on that run*, not the list name.

```mermaid
flowchart TD
START[Bidirectional on] --> PAIR[Score each Source-Dest pair both ways]
PAIR --> FWD[Forward Source to Dest]
PAIR --> REV[Reverse Dest to Source]
FWD --> FSUP[Source List is supplier
Static and Max apply]
FWD --> FREC[Dest List is receiver
Min applies]
REV --> RSUP[Dest List is supplier
Static and Max apply]
REV --> RREC[Source List is receiver
Min applies]
FSUP --> SCORE[Apply thresholds score and pick best run]
FREC --> SCORE
RSUP --> SCORE
RREC --> SCORE
SCORE --> BEST{Best candidate?}
BEST -->|Forward wins| DOF[Buy at Source deliver to Dest]
BEST -->|Reverse wins| DOR[Buy at Dest deliver to Source]
BEST -->|None| WAIT[Stand by]
EX[Example Min 90 Source at 80 percent water] --> RREC
```

#### Main loop

```mermaid
flowchart TD
A[Main loop] --> B[Reload params Autoscale caps distance]
B --> C[Build source and destination lists]
C --> D{Destinations valid?}
D -->|No| E[Stand by escalating no_trade_retry]
E --> IP{Idle Parking on?}
IP -->|Yes| PARK[Park at home]
PARK --> A
IP -->|No| A
D -->|Yes| MODE{Source List empty?}
MODE -->|Yes auto-source| AS[Bidirectional forced off
NPC market buy under Supplier Price Cap]
MODE -->|No classic| CL[Classic sources plus destinations
Bidirectional optional both ways same search]
AS --> F[Maintenance then yield]
CL --> F
F --> G{Stray cargo on board?}
G -->|Yes| H[Unload at a listed station. Ignore Offer Settings can use free player storage]
H --> HE{Hold empty?}
HE -->|No| E
HE -->|Yes| I[Resolve wares auto or basket]
G -->|No| I
I --> L[Score runs Min Static Max sticky lane]
L --> V[Pick best single run]
V --> W{Best candidate?}
W -->|No| E
W -->|Yes| X{Blacklist or illegal route blocks?}
X -->|Yes| E
X -->|No| Y[Queue buy then sell]
Y --> Z[XP sticky lane reset backoff]
Z --> AD[Jittered search cadence]
AD --> A
```
