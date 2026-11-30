---
title: "Territory Management"
lang: en
original_id: 11
translation_id: 48
original_url: "https://crapcode.dev/en/features/territory-management.html"
exported: 2026-10-15
---

Home sectors and range control

## How It Works

Each Galaxy Trader ship operates from a home base — a sector or station you assign when configuring the order. This home base defines the ship's territory: the area it searches for trades. You set the home base in the ship's Galaxy Trader order configuration.

The trade cache is organized by home sector. Ships assigned to the same home sector share a cache, which means they collaborate naturally. One ship's discoveries become available to the others. Ships in different home sectors maintain separate caches and work independent markets. There is no global cache — every ship belongs to a home sector's cache or operates alone.

## Why Home Base Matters

The home base is the single most important setting for fleet organization. It determines:

- **Search range:** The ship looks for trades within its max buy and sell distance from the home base.
- **Cache sharing:** Ships with the same home sector share trade discoveries.
- **Market coverage:** Different home bases mean your fleet covers different parts of the galaxy.
- **Competition:** Ships with the same home base may compete for the same deals. This is mitigated by the reservation system.

## Strategies for Home Base Assignment

### Spreading Your Fleet

For best results, spread your ships across several home sectors rather than concentrating them in one area. This gives you:

- Better market coverage (more stations in range).
- More diverse trading opportunities.
- Less competition between your own ships.
- Separate caches that fill independently.

### Choosing Good Home Sectors

Look for sectors that are near many stations (more trade opportunities), at crossroads between regions (access to multiple markets), not in hostile territory (unless threat avoidance is active), and different from where your other ships are based. Sectors like Grand Exchange III, Eighteen Billion, or The Void often work well because they sit between multiple factions and have plenty of traffic.

### Station vs Sector

You can set the home base to either a sector or a specific station. Using a sector is more flexible — the ship searches the whole area. Using a station ties it more closely to that location, which is useful if you want a ship to prioritize trades near your own stations.

## Fleet Coordination and Territories

When Fleet Coordination is enabled, ships with the same home sector share profitable trade routes through the cache, respect each other's trade reservations, and naturally distribute across available opportunities.

Ships in different home sectors operate independently, which is usually what you want. It is how the fleet covers more ground.

## Conflict Prevention

When multiple ships share a home sector, the reservation system prevents two ships from taking the same deal. The first ship to claim a trade reserves it. Others automatically look for different opportunities. If you notice too much competition, consider moving some ships to a new home sector.

## Cache Behavior

The shared cache is one of the main benefits of territory management. When Ship A finds a profitable trade and executes it, that route and similar opportunities become known to Ship B and Ship C if they share the same home sector. Over time, the cache builds a map of buy and sell opportunities, so subsequent ships spend less time searching and more time trading.

Caches are per home sector. A ship in Grand Exchange III and a ship in Hatikvah's Choice I do not share discoveries. Each maintains its own picture of the market. That separation is useful when you want to cover distinct regions without overlap.

## Tips

Start with two or three home sectors spread across different regions. As your fleet grows, add more home sectors to maintain good coverage. If ships in the same home sector are frequently idle (no trades), try moving some to a new home sector. The Diagnose Tool shows which home sector a ship is assigned to and the state of that sector's cache.

When you first assign a ship to a new home sector, the cache for that sector may be empty. The first ship or two will need to discover trades and populate the cache. After that, any additional ships in the same home sector benefit from the shared knowledge. Patience pays off.

## Troubleshooting

**Ships idle despite good markets:** Check that the home base is set correctly. Verify the ship has enough range (management skill level) to reach profitable stations. Ensure the sector cache is being populated — sometimes a fresh sector needs a few trades before the cache fills.

**Too much overlap:** If ships constantly compete for the same deals, spread them across more home sectors. Reduce the number of ships per home sector.

**Poor coverage in a region:** Add a new ship with a home base in that region. Ensure the home sector has enough stations and trade opportunities to justify a dedicated trader.

**Home base and trading range:** A ship's maximum buy and sell distance grows with its management skill level. A low-level pilot has limited range from the home base. As they level up, they can reach farther — and at level 15 they get maximum range. If a ship seems to find few trades, check both the home base placement and the pilot's level.

**Changing home base:** You can change a ship's home base by editing its Galaxy Trader order. The ship will switch to the new sector's cache. Any cached data from the old home sector is left behind. The new cache starts fresh, though it will populate quickly as the ship finds trades.

## Related Documentation

Fleet Coordination, Ship Order Settings, How Trading Works
