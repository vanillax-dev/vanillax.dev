---
title: "Trading Academy"
lang: en
original_id: 81
translation_id: 82
original_url: "https://crapcode.dev/en/features/trading-academy.html"
exported: 2026-10-15
---

On-demand pilot promotion through paid academy courses — separate from automatic certification at levels 3, 6, 9, and 12.

## Overview

The **Trading Academy** lets you send a Galaxy Trader pilot to a trading station for a paid course that promotes them to a chosen rank without waiting for natural XP. It uses the same dock-and-train pipeline as normal certification, but you pick the target level yourself and pay a course fee based on how far the pilot still has to climb.

The academy is available only when **Use vanilla XP only** is **off** in [Global Settings](../management/global-settings.md). It does not replace the mandatory certification gates at levels 3, 6, 9, and 12 — see [Training System](training-system.md) for those.

## How to Open It

1. Right-click a player-owned ship that runs a Galaxy Trader order (MK1, MK2, MK3, MK4 Supply, or Galaxy Miner — direct order or valid subordinate).

2. Open the **Galaxy Trader** section in the context menu.

3. Select **Trading Academy**.

4. Choose a course from the submenu. Each button shows your pilot’s personalised **cost** and **duration**.

The menu entry is hidden when the pilot already meets or exceeds the highest academy course level (Master Trader, level 13).

Starting a course while another is already running stops the current course. The new course still charges its fee.

## Cancel Training

Right-click a player ship that has academy enrollment, a manual training queue, in-flight training, or an active DockAndTrain order → **Galaxy Trader** → **Cancel Training**. This permanently cancels the run: enrollment and queue markers clear, the XP block drops, DockAndTrain is cancelled, and any in-dock wait aborts so training cannot re-dispatch. Works for GT and non-GT ships. 0-XP pilots get their original name restored if an accidental training tag was applied; pilots with GT XP keep their tag.

## Courses

| Course | Target level | Listed price (level-1 pilot) | Listed duration (level-1 pilot) |
|---|---|---|---|
| Apprentice | 4 | 500,000 Cr | ~10 minutes |
| Trader | 7 | 1,500,000 Cr | ~20 minutes |
| Master Trader | 13 | 3,000,000 Cr | ~30 minutes |

The prices above are what a **level-1 pilot** pays. Pilots who are already partway up the ladder pay less: the fee scales with the level gap (minimum 5% of the listed price). Duration scales the same way (minimum about 5 minutes). The cost and time shown on the course button are what the ship actually pays and waits at the dock.

## What Happens When You Enroll

- The ship keeps its current Galaxy Trader order. The academy run is **queued** onto the order list — it does not interrupt an in-flight trade or mining leg immediately.
- Subordinates finish their current task first, then fly to the nearest trading station — same behaviour as direct-order ships.
- While the course runs, the pilot’s visible **level and rank stay at the pre-course XP level**. The new rank is applied when training completes on undock.
- The course fee is deducted when the ship **docks at the training station**, not when you click the course in the menu.
- On completion, XP is topped up to the new level threshold so the rank cannot roll back.

## If Something Goes Wrong

**Insufficient credits at dock:** If you spent the money between enrolling and arrival, the course is canceled. No fee is taken, academy markers are cleared, the ship undocks and resumes its previous work, and you get a notification.

**Course unavailable:** You cannot enroll in a course at or below the pilot’s current level.

**Funds when clicking the course:** If you cannot afford the shown price at menu click, enrollment is rejected immediately with a notification — the ship does not depart.

## Academy vs. Automatic Certification

|  | Trading Academy | Automatic / manual certification |
|---|---|---|
| When | Any time you choose (levels 4, 7, 13) | Required at levels 3, 6, 9, 12 before further XP |
| How to start | Context menu → Trading Academy | Automatic Training, Send to Training, or manual dock |
| Fee timing | On dock at training station | On dock at training station |
| Jump range | Completing a course counts like mandatory training for **Autoscale** on supported orders | Also triggers Autoscale snap when enabled |

## Tips

- Use the academy to skip the grind to level 4, 7, or 13 when you need jump range or rank gates sooner — not to bypass the level 3 / 6 / 9 / 12 certification exams.
- Budget for dock-time payment: keep enough credits available while the ship is en route.
- After academy completion, enable **Autoscale** on the ship’s order if you want jump-distance sliders to snap to the pilot’s new tier maximum automatically.
