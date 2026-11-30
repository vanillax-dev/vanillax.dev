---
title: "Ship Naming System"
lang: en
original_id: 16
translation_id: 53
original_url: "https://crapcode.dev/en/features/ship-naming-system.html"
exported: 2026-10-15
---

Customizing ship name display

## Overview

Galaxy Trader can automatically rename your ships to display useful information at a glance — pilot rank, level, XP, and current activity. Instead of a generic ship name, you see exactly what each pilot is doing and how experienced they are.

This feature is off by default. Enable it in Global Settings under Ship Naming Configuration.

![fleet renaming](../../../assets/images/galaxy-trader/fleet-renaming.png)

## Legacy mode

The classic layout: turn individual name parts on or off and place each as a **prefix** or **suffix**. This is the default when ship renaming is enabled.

| Element | Example | Default position |
|---|---|---|
| Status | TD (Trading) | Prefix |
| Rank | Merchant | Suffix |
| Level | Lv12 | Suffix |
| XP | 3850 XP | Suffix |
| Ship class | M | Suffix |

Click a toggle to enable or disable an element; right-click to switch between prefix and suffix. With all elements in default positions you might see: *TD Mercury Hauler Merchant Lv12 3850 XP*.

**Display Home Sector** (separate toggle) adds the GT order home sector as another prefix or suffix — independent of Pattern mode tokens below.

## Pattern mode

Pattern mode replaces the Legacy toggles with one **Name Pattern** string built from `{TOKEN}` placeholders. Configure it in [Global Settings](../management/global-settings.md) → Ship Naming.

- **GT XP only** — Pattern mode requires Galaxy Trader XP (**Use Vanilla XP Only** must be off). If you turn vanilla XP on, saves that used Pattern revert to Legacy.
- **Default pattern** — `{OPSTATE} {STATUS} {MODEL} ({RANK} {LVL_LABEL} XP:{XP})`
- **Uppercase tokens** — Use exact spellings like `{MODEL}`; lowercase variants are not supported.
- **Empty tokens are skipped** — If a value is missing, that placeholder produces nothing (no extra spaces left behind).
- **128 character limit** — Names longer than 128 characters are truncated.
- **In-game legend** — The Global Settings menu lists the same placeholder groups while Pattern mode is active.

### Ship placeholders

| Token | What it shows |
|---|---|
| `{MODEL}` | Ship model name (`{MACRO}` — same value) |
| `{MODELBASE}` | Shortened model base name |
| `{TYPENAME}` | Ship type name (`{TYPE}` — same value) |
| `{BASE}` | Custom/original name from Fleet rename or registry (`{CUSTOM}`, `{BASENAME}` — same value) |
| `{ID}` | Ship ID code (`{IDCODE}` — same value) |
| `{CLASS}` | Size letter S / M / L / XL (`{SIZE}` — same value) |
| `{CLASSNAME}` | Size word, e.g. small / medium / large (`{SIZENAME}` — same value) |

### Galaxy Trader XP placeholders

| Token | What it shows |
|---|---|
| `{XP}` | Current GT pilot XP |
| `{LVL}` | Pilot level number (`{LEVEL}` — same value) |
| `{LVL_LABEL}` | Level with label, e.g. *Lv.12* |
| `{RANK}` | GT rank title, e.g. Merchant (`{TITLE}` — same value) |
| `{RANKNUM}` | Rank index 1–6 (from level) |
| `{STARS}` | Star count 1–5 derived from level |

### Vanilla pilot skills

| Token | What it shows |
|---|---|
| `{MGMT}` | Vanilla management skill |
| `{PILOTSKILL}` | Vanilla piloting skill |

### Home placeholders

| Token | What it shows |
|---|---|
| `{HOME}` | GT order home sector name (`{HOMESECTOR}` — same value) |
| `{HOMESTATION}` | Home station name (when home is a station) |
| `{HOMESTATIONID}` | Home station ID code |

### Crew and order

| Token | What it shows |
|---|---|
| `{PILOT}` | Pilot name |
| `{PILOTID}` | Pilot ID code |
| `{FLEET}` | Fleet name, or *-* if none |
| `{COMMANDER}` | Commander ship name (subordinates only) |
| `{COMMANDERID}` | Commander ID code |
| `{ORDER}` | Current default order ID (e.g. GalaxyTraderMK3) |
| `{DORDER}` | Short order name: MK1, MK2, MK3, MK4, MINER, or EXPLORER. Subordinates use the commander's order. Empty when the ship has no Galaxy Trader order. |

### Sector and statistics

| Token | What it shows |
|---|---|
| `{SECTOR}` | Sector the ship is in right now |
| `{PROFIT}` | Pilot lifetime profit (Credits, from GT registry) |
| `{TRADES}` | Pilot lifetime trade count |
| `{SHIPPROFIT}` | This hull's lifetime profit (GT ship registry) |
| `{SHIPTRADES}` | This hull's lifetime trade count |

### Status placeholders

Status abbreviations use the defaults in the table below (customizable under Global Settings → Ship State Naming). Several ships can show **multiple** flags at once — e.g. rerouting while clearing cargo shows *RR CL*.

| Token | What it shows |
|---|---|
| `{OPSTATE}` | **All active operational flags**, space-separated (e.g. *RR CL*, *PE*, *CB RR*). Preferred for busy ships. |
| `{STATUS}` | **Single legacy-style status** only when the ship is blocked, in training, on fallback search, or isolated — otherwise empty. Overlaps with atomic tokens; usually use `{OPSTATE}` instead. |
| `{RS}` | Resupply only (not combined with repair) |
| `{RP}` | Repair only (not combined with resupply) |
| `{MT}` | Maintenance (repair **and** resupply together) |
| `{TR}` | Training |
| `{ES}` | Escape / fleeing |
| `{RR}` | Reroute |
| `{CL}` | Clearance (selling stranded cargo) |
| `{UR}` | Unreachable (blacklist/path blocks all profitable routes) |
| `{PE}` | [Pilot Exchange](pilot-exchange.md) in progress |
| `{BL}` | Blocked route |
| `{FB}` | Fallback search |
| `{IS}` | Isolated (trapped in one sector) |
| `{CB}` | MK3 custom faction blacklist active — **already included in `{OPSTATE}`**; do not combine `{CB}` with `{OPSTATE}` |

`{TD}` and `{IDLE}` exist for compatibility but are **always empty in Pattern mode**. Use Legacy mode for the classic Trading / Idle prefix, or build activity from `{OPSTATE}` / atomic tokens.

### Wrapped `{OPSTATE}`

Put characters **immediately inside** the braces around the word `OPSTATE` to repeat that wrapper around **each** active flag:

- `{[OPSTATE]}` → *[RR][CL]* when busy; nothing when idle
- `{-OPSTATE-}` → *-RR--CL-* when busy; nothing when idle
- Plain `{OPSTATE}` → *RR CL* (space-separated, no wrappers)

Leading and trailing spaces around substituted text are trimmed after all tokens resolve.

### Pattern examples

- Default — `{OPSTATE} {STATUS} {MODEL} ({RANK} {LVL_LABEL} XP:{XP})`
- Compact flags — `{[OPSTATE]} {MODELBASE} {LVL}/{STARS}`
- Fleet overview — `{SECTOR} | {PILOT} | {ORDER} | {HOMESTATION}`
- Stats focus — `{MODEL} {SHIPPROFIT}Cr / {SHIPTRADES}t ({PROFIT}Cr pilot)`

## Example names (Legacy)

With all elements enabled in their default positions, you might see something like: *TD Mercury Hauler Merchant Lv12 3850 XP*

For a minimalist look with status only: *TD Mercury Hauler*

With custom positions for all elements: *TD Merchant Lv12 Mercury Hauler 3850 XP M*

## Ship Name Source

By default, the base name comes from the ship's model name. You can change this in Global Settings:

- **Model Name** (default) — The ship's full model name
- **Type Name** — The ship type name
- **Model Base** — A shortened model name
- **Custom Name** — A name you set through the Fleet Management UI's rename tab

## State abbreviations

Used by Legacy status prefixes and by Pattern tokens (`{OPSTATE}`, `{STATUS}`, and atomic status tokens). Customize each abbreviation in Global Settings → **Ship State Naming**:

| State | Default Abbreviation | Meaning |
|---|---|---|
| Trading | TD | Actively trading |
| Training | TR | At a training station |
| Repair | RP | Being repaired |
| Resupply | RS | Restocking equipment |
| Maintenance | MT | General maintenance |
| Escape | ES | Fleeing hostile territory |
| Reroute | RR | Finding alternative route |
| Clearance | CL | Clearing cargo |
| Blocked | BL | Route blocked |
| Unreachable | UR | All profitable routes blocked by blacklist or path restrictions |
| Fallback | FB | Using fallback search |
| Isolated | IS | Stuck in single sector |
| Idle | ID | Waiting for work |
| Pilot Exchange | PE | Docking or swapping pilots during [Pilot Exchange](pilot-exchange.md) |
| Custom Blacklist | CB | MK3 ship affected by faction blacklist (blocked factions) |

## Pilot list display (T:[Level])

In crew assignment dialogs and pilot lists, Galaxy Trader pilots may show a prefix **T:[Level]** (e.g. *T:12*) before their name. This makes it easy to spot their Galaxy Trader level when assigning crew to a ship. Higher-level pilots are preferred for larger vessels.

## Global Settings toggles

In [Global Settings](../management/global-settings.md) → Ship Naming:

| Setting | Default | What it does |
|---|---|---|
| Enable Ship Renaming | Off | Master toggle for automatic ship names. Turning it off restores each Galaxy Trader ship's stored original name. |
| Naming mode | Legacy | **Legacy** — prefix/suffix toggles below. **Pattern** — custom Name Pattern string (GT XP only). |
| Name Pattern | See Pattern mode | Active in Pattern mode only. Cleared box restores the default pattern. |
| Default Name Source | Model Name | Legacy base name: Model Name → Type Name → Model Base → Custom Name |
| Display XP / Rank / Level / Ship Class / Status | Varies | Legacy mode only — each can be prefix or suffix |
| Display Home Sector | Off | Adds GT order home sector (prefix or suffix); works with either naming mode |

## Tips

- Ship names update in real time as the pilot's state changes.
- The naming system is the easiest way to monitor your fleet at a glance in the map view.
- If your fleet is large, status prefixes help you quickly spot ships that need attention (repair, training, idle).
- Custom names set through the Fleet Management UI persist across the naming system.
