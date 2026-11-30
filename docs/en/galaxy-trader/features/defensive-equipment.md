---
title: "Defensive Equipment"
lang: en
original_id: 15
translation_id: 52
original_url: "https://crapcode.dev/en/features/defensive-equipment.html"
exported: 2026-10-15
---

Countermeasure and drone restocking

## Overview

Master Traders at Level 15 can automatically restock defensive equipment — countermeasures, drones, and laser towers — when supplies run low. This keeps your ships prepared for hostile encounters without manual intervention.

The system checks equipment levels after each trade. If anything drops below the configured threshold, the ship visits a station to resupply.

## Equipment Types

| Equipment | Ship Sizes | Capacity Type | What It Does |
|---|---|---|---|
| Countermeasures | All (S/M/L/XL) | Separate | Missile defense |
| Defense Drones | L/XL only | Unified | Automated ship defense |
| Trade Drones | L/XL only | Unified | Trading assistance |
| Laser Towers | All sizes | Unified (L/XL) or Cargo (S/M) | Stationary defense |
| Repair Drones | L/XL only | Unified | Hull repair support |

**Separate capacity** means countermeasures have their own dedicated storage. **Unified capacity** means drones and towers share a storage pool on L and XL ships.

## Balance Profiles

For L and XL ships, the unified capacity is divided among equipment types according to a balance profile. Use the profile setting in Global Settings to cycle through options:

| Profile | Defense Drones | Trade Drones | Laser Towers | Repair Drones |
|---|---|---|---|---|
| Balanced | 35% | 35% | 20% | 10% |
| Defensive | 50% | 20% | 20% | 10% |
| Trading-Focused (default) | 20% | 50% | 20% | 10% |
| Heavy Defense | 40% | 30% | 20% | 10% |
| Tower Support | 30% | 30% | 30% | 10% |

## Settings

| Setting | Default | Range | What It Does |
|---|---|---|---|
| Enable Auto-Replenishment | On | On/Off | Master toggle |
| Restock Countermeasures | On | On/Off | Restock missile countermeasures |
| Restock Defense Drones | On | On/Off | Restock defense drones (L/XL) |
| Restock Trade Drones | On | On/Off | Restock trade drones (L/XL) |
| Restock Laser Towers | On | On/Off | Restock laser towers |
| Restock Repair Drones | On | On/Off | Restock repair drones (L/XL) |
| Countermeasure Threshold | 50% | 10–100% | Restock when below this level |
| Unified Capacity Threshold | 70% | 10–100% | Restock when total deployables drop below this |
| Equipment Balance Profile | Trading-Focused | 5 profiles | How unified capacity is distributed |

## How Restocking Works

1. The ship completes a trade
2. The system checks equipment levels against the thresholds
3. If anything is low, the ship finds a nearby equipment dock, wharf, or station. Player-owned stations are preferred when available.
4. Equipment is purchased (credits deducted from your account)
5. The ship resumes trading

## Troubleshooting

**Equipment not restocking:** Verify the pilot is Level 15. Check that auto-replenishment is enabled. Make sure you have enough credits.

**Wrong equipment balance:** Review the balance profile in Global Settings. Ensure the correct individual toggles are enabled for the equipment you want.
