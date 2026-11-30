---
title: "Troubleshooting"
lang: en
original_id: 27
translation_id: 35
original_url: "https://crapcode.dev/en/help/troubleshooting.html"
exported: 2026-10-15
---

Common problems and solutions for Galaxy Trader MK3. If you're looking for quick Q&As, see the [FAQ](../faq.md).

## Ship Won't Trade

**Symptoms**: Ship is idle, not searching for trades.

**Steps**: 1. Run the [Diagnose Tool](../features/diagnose-tool.md) (right-click → GT Diagnose) 2. In [Global Settings](../management/global-settings.md), confirm **Fleet Coordination** is enabled (this is fleet-wide, not a visible option on the ship order) 3. Verify the Home Base is set to a reasonable location 4. Check if Min Player Money in Global Settings is higher than your current credits 5. Check if the ship's range (limited by pilot skill) reaches any stations 6. If searches find nothing, try relaxing **Trading Price Ranges** (raise Sell Offer Price Max, lower Buy Offer Price Min) — MK1 ships also have a **Buyer Price Range** slider on the order

## Ship Keeps Going to Training

**Symptoms**: Ship repeatedly flies to trading stations.

**Explanation**: The pilot reached a level that requires certification (3, 6, 9, or 12). Auto Training is enabled, so the ship automatically flies to the nearest trading station for the exam.

**Solution**: This is normal — let the pilot complete training. If you want to delay it, disable Auto Training in Global Settings and use "Send to Training" or manual docking when you're ready. See the [Training System](../features/training-system.md) for automatic vs manual training.

## All Ships Trading the Same Ware

**Symptoms**: Entire fleet trades one ware.

**Explanation**: The trade cache is sharing a very profitable route.

**Solution**: Spread ships across different [home sectors](../features/territory-management.md). The cache is per-home-sector, so different homes mean different caches. See [Fleet Coordination](../features/fleet-coordination.md) for more on how the cache works.

## Ship Says "Blacklisted Sector"

**Symptoms**: Ship avoids certain sectors.

**Explanation**: [Threat Intelligence](../features/threat-intelligence.md) has flagged those sectors as dangerous.

**Solution**: Check the sector whitelist on the ship order, or clear all blacklisted sectors from Global Settings.

## Ship Stuck on "Searching for Trades"

**Symptoms**: Ship appears permanently stuck in search mode.

**Solution**: 1. Check the search lock state via the [Diagnose Tool](../features/diagnose-tool.md) 2. Use "Release All Search Locks" in Global Settings 3. If persistent, check Performance settings — Search Lock TTL may be too high

See [Performance Tuning](performance-tuning.md) for more details.

## Ship Damaged But Not Repairing

**Symptoms**: Ship has low hull but doesn't go to repair.

**Possible causes**: - Pilot level below 12 (auto-repair requires Level 12+). See [XP Progression System](../features/xp-progression-system.md) - Auto-Repair disabled in [Global Settings](../management/global-settings.md) - Hull not below the repair threshold (default 95%) - No accessible repair station in range

**Solution**: Check [Auto Repair System](../features/auto-repair-system.md) settings and pilot level.

## Reservations Show 0 / Ships Competing for Same Trade

**Symptoms**: Multiple ships pick the same trade route.

**Solution**: 1. In [Global Settings](../management/global-settings.md), ensure [Fleet Coordination](../features/fleet-coordination.md) is enabled 2. Check that the reservation system initialized (use Diagnose Tool) 3. Clear fleet reservations from Global Settings and let the system rebuild

## No Notifications

**Symptoms**: No trade completion or status messages.

**Solution**: Check the Notification Level on each ship (0 = quiet) and the report frequencies in [Global Settings](../management/global-settings.md). See [Ship Order Settings](../getting-started/ship-order-settings/index.md) for per-ship notification options.

## Ship Name Not Updating

**Symptoms**: Ship name doesn't show rank, level, or XP.

**Solution**: Enable Ship Renaming in Global Settings → Ship Naming Configuration. It's off by default. See the [Ship Naming System](../features/ship-naming-system.md).

## Mod Not Loading

**Symptoms**: No Galaxy Trader order in the order menu.

**Solution**: 1. Verify the mod is in your extensions folder 2. Check that the mod is enabled in the Extensions menu 3. Restart the game after enabling

See [Installation](../getting-started/installation.md) for full setup.

## Performance Issues with Large Fleet

**Symptoms**: Game stutters, especially when ships are searching.

**Solution**: See [Performance Tuning](performance-tuning.md). Lower Max Concurrent Live Searches, and keep Fleet Coordination on so ships reuse cached trades.

## Ship Ignores My Ware Restrictions

**Symptoms**: Ship trades wares you didn't add to the Ware Basket.

**Explanation**: Auto Wares is still enabled, which overrides the Ware Basket.

**Solution**: Turn off Auto Wares in the ship order, then fill the Ware Basket with the wares you want. See [Ship Order Settings](../getting-started/ship-order-settings/index.md).

## Ship Stuck at a Station

**Symptoms**: Ship docks but never leaves, or takes a very long time to depart.

**Possible causes**: Waiting for cargo to fill, market data refresh, or a training exam. Check the ship's current order status and the [Diagnose Tool](../features/diagnose-tool.md) for details.

## Cache Seems Stale or Wrong

**Symptoms**: Ships keep targeting trades that are no longer available, or missing obvious opportunities.

**Solution**: The cache refreshes automatically. If something looks off, try moving the ship to a new home sector, or use Global Settings to clear cache-related data if available. See [How Trading Works](../getting-started/how-trading-works.md) for how the cache behaves.

## Training Taking Forever

**Symptoms**: Pilot has been at a training station for a long time.

**Explanation**: Training and certification take real in-game time. Higher levels take longer (base 10 min plus ~1 min per level).

**Solution**: Leave the ship to complete training. If you need it trading immediately, cancel the order or manually recall it — but the pilot will stay at the current level until training completes. You can disable Auto Training in Global Settings to prevent automatic training runs; use "Send to Training" or manual docking when you choose.

*For quick answers to common questions, see the [FAQ](../faq.md). For detailed settings, see [Complete Settings Reference](../complete-settings-reference.md). For bug reports and support, see [Support](../support.md).*
