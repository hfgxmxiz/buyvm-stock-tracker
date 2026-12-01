# BuyVM Stock Checker: What's in Stock Right Now, Which Tracker to Trust, and the pid Links That Skip the Search

BuyVM's Ryzen KVM slices are out of stock in all four locations the public trackers cover, and that has been the normal state for long enough that "check back later" isn't advice. The only inventory two independent trackers agree on is Las Vegas block storage, which is not a server and cannot be used without one.

So this is a setup guide rather than a waiting game: the five checkers compared on what they cover and how fresh their data is, the product IDs that let you order the second an alert fires, the full plan and price list, and the tier that's actually worth waiting for.

> **The short version.** Wait for a Las Vegas slice. The 2GB at $7.00/mo and the 4GB at $15.00/mo are the tiers that carry restock volume, and Las Vegas prices below Switzerland for identical RAM. Set two alerts, keep the product link ready, and expect to complete checkout in minutes. Block storage in Las Vegas is the only thing in stock, and it needs an existing KVM slice in the same city to attach to.
>
> 👉 [Open the Las Vegas RYZEN KVM 2GB cart](https://my.frantech.ca/aff.php?aff=7343&pid=1402)

## Every BuyVM Ryzen KVM plan, with order links for all four locations

All eleven tiers share the same baseline: 1 IPv4 plus a /48 IPv6, 1000Mbit unmetered bandwidth, and NVMe storage. CPU cores scale with RAM, which matters more than most buyers expect. Anything from 512MB to 4GB gets a single core. If your workload needs two or more, the 8GB tier is the entry point, and that changes the budget conversation entirely.

Prices are the "starting from" monthly rates printed in the FranTech cart. Las Vegas and Switzerland are the two locations where those published rates were confirmed in this pass; the New York and Miami carts load their own pricing when you open them.

| Plan | RAM · CPU | NVMe | Price from (LV / CH) | Order |
| --- | --- | --- | --- | --- |
| RYZEN KVM 512MB | 512MB · 1 core | 10GB | $2.00 / $3.00 | [LV 512MB](https://my.frantech.ca/aff.php?aff=7343&pid=1439) ·  [NY 512MB](https://my.frantech.ca/aff.php?aff=7343&pid=1440) ·  [CH 512MB](https://my.frantech.ca/aff.php?aff=7343&pid=1441) ·  [MIA 512MB](https://my.frantech.ca/aff.php?aff=7343&pid=1500) |
| RYZEN KVM 1GB | 1GB · 1 core | 20GB | $3.50 / $5.00 | [LV 1GB](https://my.frantech.ca/aff.php?aff=7343&pid=1411) ·  [NY 1GB](https://my.frantech.ca/aff.php?aff=7343&pid=1413) ·  [CH 1GB](https://my.frantech.ca/aff.php?aff=7343&pid=1423) ·  [MIA 1GB](https://my.frantech.ca/aff.php?aff=7343&pid=1501) |
| RYZEN KVM 2GB | 2GB · 1 core | 40GB | $7.00 / $10.00 | [LV 2GB](https://my.frantech.ca/aff.php?aff=7343&pid=1402) ·  [NY 2GB](https://my.frantech.ca/aff.php?aff=7343&pid=1414) ·  [CH 2GB](https://my.frantech.ca/aff.php?aff=7343&pid=1424) ·  [MIA 2GB](https://my.frantech.ca/aff.php?aff=7343&pid=1502) |
| RYZEN KVM 4GB | 4GB · 1 core | 80GB | $15.00 / $20.00 | [LV 4GB](https://my.frantech.ca/aff.php?aff=7343&pid=1403) ·  [NY 4GB](https://my.frantech.ca/aff.php?aff=7343&pid=1415) ·  [CH 4GB](https://my.frantech.ca/aff.php?aff=7343&pid=1425) ·  [MIA 4GB](https://my.frantech.ca/aff.php?aff=7343&pid=1503) |
| RYZEN KVM 8GB | 8GB · 2 cores | 160GB | $30.00 / $38.00 | [LV 8GB](https://my.frantech.ca/aff.php?aff=7343&pid=1404) ·  [NY 8GB](https://my.frantech.ca/aff.php?aff=7343&pid=1416) ·  [CH 8GB](https://my.frantech.ca/aff.php?aff=7343&pid=1426) ·  [MIA 8GB](https://my.frantech.ca/aff.php?aff=7343&pid=1504) |
| RYZEN KVM 12GB | 12GB · 3 cores | 240GB | $45.00 / $56.00 | [LV 12GB](https://my.frantech.ca/aff.php?aff=7343&pid=1405) ·  [NY 12GB](https://my.frantech.ca/aff.php?aff=7343&pid=1417) ·  [CH 12GB](https://my.frantech.ca/aff.php?aff=7343&pid=1427) ·  [MIA 12GB](https://my.frantech.ca/aff.php?aff=7343&pid=1505) |
| RYZEN KVM 16GB | 16GB · 4 cores | 320GB | $60.00 / $75.00 | [LV 16GB](https://my.frantech.ca/aff.php?aff=7343&pid=1406) ·  [NY 16GB](https://my.frantech.ca/aff.php?aff=7343&pid=1418) ·  [CH 16GB](https://my.frantech.ca/aff.php?aff=7343&pid=1428) ·  [MIA 16GB](https://my.frantech.ca/aff.php?aff=7343&pid=1506) |
| RYZEN KVM 20GB | 20GB · 5 cores | 400GB | $75.00 / $95.00 | [LV 20GB](https://my.frantech.ca/aff.php?aff=7343&pid=1407) ·  [NY 20GB](https://my.frantech.ca/aff.php?aff=7343&pid=1419) ·  [CH 20GB](https://my.frantech.ca/aff.php?aff=7343&pid=1429) ·  [MIA 20GB](https://my.frantech.ca/aff.php?aff=7343&pid=1507) |
| RYZEN KVM 24GB | 24GB · 6 cores | 480GB | $90.00 / $115.00 | [LV 24GB](https://my.frantech.ca/aff.php?aff=7343&pid=1408) ·  [NY 24GB](https://my.frantech.ca/aff.php?aff=7343&pid=1420) ·  [CH 24GB](https://my.frantech.ca/aff.php?aff=7343&pid=1430) ·  [MIA 24GB](https://my.frantech.ca/aff.php?aff=7343&pid=1508) |
| RYZEN KVM 28GB | 28GB · 7 cores | 560GB | $105.00 / $130.00 | [LV 28GB](https://my.frantech.ca/aff.php?aff=7343&pid=1409) ·  [NY 28GB](https://my.frantech.ca/aff.php?aff=7343&pid=1421) ·  [CH 28GB](https://my.frantech.ca/aff.php?aff=7343&pid=1431) ·  [MIA 28GB](https://my.frantech.ca/aff.php?aff=7343&pid=1509) |
| RYZEN KVM 32GB | 32GB · 8 cores | 640GB | $120.00 / $145.00 | [LV 32GB](https://my.frantech.ca/aff.php?aff=7343&pid=1410) ·  [NY 32GB](https://my.frantech.ca/aff.php?aff=7343&pid=1422) ·  [CH 32GB](https://my.frantech.ca/aff.php?aff=7343&pid=1432) ·  [MIA 32GB](https://my.frantech.ca/aff.php?aff=7343&pid=1510) |

One detail from the cart that doesn't show up in the plan names: DDoS protection is listed from the 1GB tier upward. The 512MB entry lists BGP sessions available but no DDoS line. If filtered IPs are part of why you want BuyVM, the 1GB is the smallest tier that advertises the feature.

## Block Storage Slabs, and why the only in-stock item isn't a shortcut

BuyVM prices slabs at $5.00 per TB per month, sold in 256GB chunks at $1.25 each. The figures below apply that published rate to each size; the cart shows the final number.

| Slab | Monthly at $5/TB | Last shown in Las Vegas | Order |
| --- | --- | --- | --- |
| 256GB | $1.25 | Notify only | [LV 256GB](https://my.frantech.ca/aff.php?aff=7343&pid=1461) ·  [NY](https://my.frantech.ca/aff.php?aff=7343&pid=1473) ·  [CH](https://my.frantech.ca/aff.php?aff=7343&pid=1486) ·  [MIA](https://my.frantech.ca/aff.php?aff=7343&pid=1511) |
| 512GB | $2.50 | Notify only | [LV 512GB](https://my.frantech.ca/aff.php?aff=7343&pid=1462) ·  [NY](https://my.frantech.ca/aff.php?aff=7343&pid=1474) ·  [CH](https://my.frantech.ca/aff.php?aff=7343&pid=1487) ·  [MIA](https://my.frantech.ca/aff.php?aff=7343&pid=1512) |
| 1TB | $5.00 | 5 available | [LV 1TB](https://my.frantech.ca/aff.php?aff=7343&pid=1463) ·  [NY](https://my.frantech.ca/aff.php?aff=7343&pid=1475) ·  [CH](https://my.frantech.ca/aff.php?aff=7343&pid=1488) ·  [MIA](https://my.frantech.ca/aff.php?aff=7343&pid=1513) |
| 2TB | $10.00 | Notify only | [LV 2TB](https://my.frantech.ca/aff.php?aff=7343&pid=1464) ·  [NY](https://my.frantech.ca/aff.php?aff=7343&pid=1476) ·  [CH](https://my.frantech.ca/aff.php?aff=7343&pid=1489) ·  [MIA](https://my.frantech.ca/aff.php?aff=7343&pid=1514) |
| 3TB | $15.00 | 1 available | [LV 3TB](https://my.frantech.ca/aff.php?aff=7343&pid=1465) ·  [NY](https://my.frantech.ca/aff.php?aff=7343&pid=1477) ·  [CH](https://my.frantech.ca/aff.php?aff=7343&pid=1490) ·  [MIA](https://my.frantech.ca/aff.php?aff=7343&pid=1515) |
| 4TB | $20.00 | 2 available | [LV 4TB](https://my.frantech.ca/aff.php?aff=7343&pid=1466) ·  [NY](https://my.frantech.ca/aff.php?aff=7343&pid=1478) ·  [CH](https://my.frantech.ca/aff.php?aff=7343&pid=1491) ·  [MIA](https://my.frantech.ca/aff.php?aff=7343&pid=1516) |
| 5TB | $25.00 | 1 available | [LV 5TB](https://my.frantech.ca/aff.php?aff=7343&pid=1467) ·  [NY](https://my.frantech.ca/aff.php?aff=7343&pid=1479) ·  [CH](https://my.frantech.ca/aff.php?aff=7343&pid=1492) ·  [MIA](https://my.frantech.ca/aff.php?aff=7343&pid=1517) |
| 6TB | $30.00 | 2 available | [LV 6TB](https://my.frantech.ca/aff.php?aff=7343&pid=1468) ·  [NY](https://my.frantech.ca/aff.php?aff=7343&pid=1480) ·  [CH](https://my.frantech.ca/aff.php?aff=7343&pid=1493) ·  [MIA](https://my.frantech.ca/aff.php?aff=7343&pid=1518) |
| 7TB | $35.00 | 1 available | [LV 7TB](https://my.frantech.ca/aff.php?aff=7343&pid=1469) ·  [NY](https://my.frantech.ca/aff.php?aff=7343&pid=1481) ·  [CH](https://my.frantech.ca/aff.php?aff=7343&pid=1494) ·  [MIA](https://my.frantech.ca/aff.php?aff=7343&pid=1519) |
| 8TB | $40.00 | 2 available | [LV 8TB](https://my.frantech.ca/aff.php?aff=7343&pid=1470) ·  [NY](https://my.frantech.ca/aff.php?aff=7343&pid=1482) ·  [CH](https://my.frantech.ca/aff.php?aff=7343&pid=1495) ·  [MIA](https://my.frantech.ca/aff.php?aff=7343&pid=1520) |
| 9TB | $45.00 | 1 available | [LV 9TB](https://my.frantech.ca/aff.php?aff=7343&pid=1471) ·  [NY](https://my.frantech.ca/aff.php?aff=7343&pid=1483) ·  [CH](https://my.frantech.ca/aff.php?aff=7343&pid=1496) ·  [MIA](https://my.frantech.ca/aff.php?aff=7343&pid=1521) |
| 10TB | $50.00 | 1 available | [LV 10TB](https://my.frantech.ca/aff.php?aff=7343&pid=1472) ·  [NY](https://my.frantech.ca/aff.php?aff=7343&pid=1484) ·  [CH](https://my.frantech.ca/aff.php?aff=7343&pid=1497) ·  [MIA](https://my.frantech.ca/aff.php?aff=7343&pid=1522) |

Here's what the trackers don't say, and BuyVM's own slab documentation does: a Block Storage Slab requires an accompanying KVM slice in the same facility. You cannot buy a 1TB slab today, park it, and attach it when a Las Vegas KVM finally appears. Without a matching slice it's storage you can't mount, billed monthly. The slabs are also one-way in size: they upgrade to a 10TB maximum, and downgrading isn't supported at all, so a smaller slab means ordering a new one and moving the data yourself. Detaching and reattaching to a different slice in the same facility is hot, with no reboot required, which is the genuinely nice part.

So the Las Vegas slab stock is useful to people who already run a Las Vegas KVM, not to anyone hoping to reserve capacity. If that's you:

👉 [Check the Las Vegas 1TB slab, the size with the most units left](https://my.frantech.ca/aff.php?aff=7343&pid=1463)

## The rest of the catalogue: licenses, IPs, BGP and SQL

BuyVM sells more than servers, and the second tracker lists all of it. Every entry below was showing out of stock alongside the KVM drought. No product IDs for these appear in the tracker tables, so the availability page is the place to check.

| Product | Last reported status |
| --- | --- |
| Blesta License | Out of stock |
| CloudLinux License | Out of stock |
| DirectAdmin License | Out of stock |
| Softaculous License | Out of stock |
| /24 IPv4 IP Address Lease | Out of stock |
| DDOS Protected BGP Session | Out of stock |
| Las Vegas Offloaded SQL | Out of stock |
| New York Offloaded SQL | Out of stock |

## What the stock actually looks like today

Two of the five trackers cover the same 92 entries (44 Ryzen KVM configurations plus 48 slab sizes) and, at the time of writing, report the same thing.

| Location | Ryzen KVM (last shown) | Block Storage Slab (last shown) |
| --- | --- | --- |
| Switzerland (CH) | All tiers out of stock | All sizes out of stock |
| Las Vegas (LV) | All tiers out of stock | 1TB (5), 3TB (1), 4TB (2), 5TB (1), 6TB (2), 7TB (1), 8TB (2), 9TB (1), 10TB (1) |
| Miami (MIA) | All tiers out of stock | All sizes out of stock |
| New York (NY) | All tiers out of stock | All sizes out of stock |

The 2TB slab is the odd one out: every size above it shows units available while 2TB, 512GB and 256GB show nothing. Two independent tools agreeing on that exact set, down to the same in-stock and out-of-stock split, is the strongest evidence available here. It is still evidence from pages with no "last checked" clock on them. Refresh the cart before you plan your afternoon around either number.

## The one tracker that dates its data, and why it's a trap

A third site, buyvm.vmstock.top, is the only one of the group that publishes timestamps: "Last Checked: 17 Jan 2026 – 04:28 UTC, Last Restocked: 16 Jan 2026 – 19:20 UTC." That check is roughly ten months old as of this writing, and it only covers New York Ryzen KVM.

Its value is as a pattern, not as a live price. On that snapshot, 2GB showed 20 units, 4GB six, 8GB five, 16GB four, 12GB two, and 20GB and 24GB one each. The 512MB, 1GB, 28GB and 32GB tiers all sat at zero. So restocks land in the middle of the range and carry real volume there, while both ends of the ladder stay empty. If you've spent a week watching and only ever seen a 2GB flash by, that's the shape of the supply, not bad luck.

It also tells you the drought isn't uniform. A restock event can put twenty slices of one tier on the shelf, which is why notifications beat refreshing: the window is short but the quantity isn't always one.

## The five checkers compared

| Tool | Coverage | Freshness signal | Alerts | What it's good for |
| --- | --- | --- | --- | --- |
| buyvmstock.xyz | 92 entries: 11 KVM tiers and 12 slab sizes across CH, LV, NY, MIA | None shown | Discord | Widest coverage; the table doubles as a product-ID directory |
| buyvmstock.com | Same products plus licenses, /24 IPv4, BGP, Offloaded SQL | None shown | Email, as originally built | Running since 2018; its slab list matches the .xyz exactly |
| buyvm.vmstock.top | New York Ryzen KVM only | Last Checked / Last Restocked | None visible | Pattern research; the only dated snapshot |
| buyvm.hasstock.net | Not verified here | Not verified | Discord plus JSON endpoints, including a per-package URL | Worth knowing if you want machine-readable stock data |
| Hiradpi/francheck | Any product, by ID | Whatever interval you configure | Discord webhook | Self-hosted script, not a service: 5 stars, 0 releases, 2 files |

A note on how these sites stay online: the product links inside the two buyvmstock sites carry their own referral parameters, which is how the people running them cover hosting. That doesn't change their inventory data, since both ultimately read the same cart.

The self-hosted option deserves detail, because it's the only one you control. Francheck is a single Python file that polls BuyVM's API and posts to a Discord webhook. Install with `pip install requests argparse`, then run it with three flags:

- `--code` takes the product ID from a BuyVM link, and the README's own example is `1411` from `https://my.frantech.ca/cart.php?a=add&pid=1411`.
- `--delay` is the polling interval in seconds. The default is 3. The author recommends setting something like 300 instead, to avoid hammering the API.
- `--mode` controls when it speaks: mode 0 only sends when a product is available, mode 1 sends every check, mode 2 only when it's unavailable.

The example command in the repo is `python main.py --code 1411 --delay 300 --mode 0`, and each notification includes the product name, ID, quantity, availability and a direct link. With five stars and no releases it is not a polished project, and the README says as much: provided as-is, use it responsibly, at your own risk. As a personal pager for one product ID, that's enough.

## The product ID is the only stable thing in this market

Every BuyVM product carries a numeric ID that works identically in the cart, in third-party tracker tables and in a polling script. `1411` is the Las Vegas 1GB Ryzen KVM, and it appears in both Francheck's README and the .xyz table's link for that exact plan. That consistency is what makes a self-hosted watcher practical: you grab the ID once and it stays valid.

Don't try to derive an ID from a pattern. Switzerland's 1GB is 1423 while New York's 1GB is 1413, and Miami's numbering starts at 1500. The IDs in the tables above are the ones published by the trackers, cross-checked against the ones in the in-stock slab links.

👉 [Open the Las Vegas 1GB cart and watch the URL for pid 1411](https://my.frantech.ca/aff.php?aff=7343&pid=1411)

## How to catch a restock without refreshing all day

1. Pick your exact product IDs, ideally two tiers in the same city (2GB and 4GB in Las Vegas, for example).
2. Subscribe twice: the Discord alerts from buyvmstock.xyz, plus either the older email notifier at buyvmstock.com or your own Francheck webhook. One service going quiet shouldn't cost you a restock.
3. If you self-host, set `--delay 300` and `--mode 0`. Three-second polling gets you rate-limited or ignored, and a channel that pings on every empty check gets muted within a day.
4. Order through the product-ID link rather than the storefront. It drops you into the cart for that exact configuration, which removes the step where people pick the wrong city under pressure.
5. When your tier is dry but an adjacent one isn't, take the adjacent one. The January snapshot is clear that 2GB and 4GB move in the same waves, and a 4GB you can use today beats a 2GB you wait three weeks for.
6. Log in and have your payment method saved before the alert fires. Checkout speed is the entire game.

## Which tier to actually wait for

**A proxy node or a single small site:** 512MB or 1GB. Be aware these are the two tiers that showed zero while 2GB had twenty units, so they're the hardest to catch, not the easiest. The 512MB also ships with 10GB of NVMe, which is tight for anything beyond a proxy or a static page.

**A normal website, a small app, a game server for a few people:** 2GB at $7.00 in Las Vegas or the 4GB at $15.00. This is where restock volume concentrates, and it's the range where the unmetered 1000Mbit port does the most work for the money.

**Multiple services that each want memory, or anything compiling:** 8GB and up, because that's where the second CPU core appears. Paying $30 for 8GB and two cores is a different proposition from paying $15 for 4GB and one core.

**20GB through 32GB:** treat these as opportunistic. One unit each on the last dated snapshot, and nothing since. Don't build a migration plan around them.

## Two things to confirm before you pay

Check the location in the cart matches the city you were watching. The product ID encodes it, so a link copied from the wrong row quietly puts you in Miami. Then check the monthly rate against the "starting from" figure you expected, since that's the phrase BuyVM uses on its own order pages and the cart is the only place that shows the number for your configuration and billing cycle.

If a slice you want is showing available right now, take it before you finish reading this. If it isn't, set the alerts, keep the ID list open, and go do something else until your phone buzzes.

👉 [See every Ryzen KVM size and the current cart price for each location](https://my.frantech.ca/aff.php?aff=7343)
