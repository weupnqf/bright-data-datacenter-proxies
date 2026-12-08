# Best datacenter proxies: what $1.40 an IP buys, when per-GB billing is cheaper, and which sites will block you anyway (Bright Data plans, prices and limits)

Bright Data's datacenter proxies start at **$1.40 per shared IP per month** on a 10-IP order, **$2.20** for a dedicated address, or **$0.60 per GB** if you would rather pay for traffic than rent addresses. Each IP carries a 100 GB monthly fair-use allowance, and the allowance pools across your order, so 10 IPs give you 1 TB to split between them however you like.

Those numbers settle most of the buying decision. They also tell you who should not buy: datacenter IPs are server addresses on commercial hosting ASNs, which makes them the fastest and cheapest proxy class and the easiest for a target to identify. They fit APIs, open data, staging environments, ad verification and price checks on sites that don't inspect ASN class.

A ten-request test tells you more than any review. Send ten requests at the exact URL you plan to scrape. A 403 or a challenge page means more datacenter IPs will not help, and the budget belongs to ISP or residential proxies instead.

> **Quick pick:** for steady scraping and monitoring, Bright Data's shared IP tier is the one to start on: 10 IPs at $1.40/IP is $14 a month for a pooled 1 TB allowance across 98 countries. Below roughly 2–3 GB of traffic a month, the $0.60/GB pool is cheaper. Take dedicated IPs at $2.20 only when a login or a partner whitelist needs an address nobody else holds.
> 👉 [Check Bright Data's current per-IP and per-GB datacenter rates](https://get.brightdata.com/1i6720kvc3fm)

## Bright Data datacenter plans and prices

Bright Data doesn't sell named tiers like Starter or Pro. You configure an order: shared or dedicated addresses, a country or city, an IP count, or a per-GB pool. The published IP ladder runs from 10 to 1,000 addresses, and anything past 1,000 goes through sales.

| Option | What you get | Price | Billing | Start here |
| --- | --- | --- | --- | --- |
| Shared datacenter IPs | 10 IP minimum, 98 countries, country/state/city targeting, 100 GB per IP fair use pooled across the order, Proxy Manager included | **$1.40/IP** at 10 IPs, down to **$0.90/IP** at 1,000 | Monthly | [Open the shared IP pricing](https://get.brightdata.com/1i6720kvc3fm) |
| Dedicated datacenter IPs | One customer per address, same 100 GB per IP allowance | From **$2.20/IP**; the pricing page lists 1,000 IPs at **$1.30/IP** ($1,300/month) | Monthly | [See dedicated IP rates](https://get.brightdata.com/1i6720kvc3fm) |
| Pay-as-you-go bandwidth | Shared per-GB pool, no IP rental, no country minimum | **$0.60/GB**, lower at terabyte volume | Usage-based | [View the per-GB pool](https://get.brightdata.com/1i6720kvc3fm) |
| 1,000+ IPs or custom contract | Custom per-IP or per-GB terms, premium SLA, 99.99% uptime target | Quote | Contract | [Request volume pricing](https://get.brightdata.com/1i6720kvc3fm) |

Two things about that table need a note.

The shared ladder ending at $0.90/IP comes from published 2026 price comparisons rather than the page itself, which prints the $1,300 monthly total for a 1,000-IP order without labeling which configuration it belongs to. Confirm which line the discount applies to at checkout, because the difference between $0.90 and $1.30 on 1,000 addresses is $400 a month.

Pool size is also worth treating loosely. Bright Data's product page gives 770K+ shared and dedicated IPs while other pages under the same brand say 1.3M+. Neither figure changes what you can buy, and the country list (98) is the number that decides whether your targets are reachable.

## The 10-IP minimum isn't the waste it looks like

Ten IPs at $1.40 is a $14 monthly floor, and $14 sounds like money spent on addresses you don't need if your job only pulls a few thousand pages. Look at the allowance instead. The official fair-use policy gives each IP 100 GB a month and explicitly pools it: ten IPs become 1 TB, split between them however your scraper distributes the work.

At $0.60/GB, a terabyte on the bandwidth plan costs $600. Through ten shared IPs it costs $14, which works out to about **$0.014/GB** if you actually use the allowance. The catch is the word "actually". Moving 1 TB through ten addresses means about 3.3 GB per IP per day, sustained, and an address pushing that hard at speed on a protected target will get itself blocked long before the cap matters. The allowance is a ceiling, not a target.

Overage is the other thing to pin down. Bright Data's FAQ says additional charges may apply past the 100 GB per IP allowance, without publishing the rate. If your job is bandwidth-heavy, ask sales for that number in writing before you build a pipeline around it.

## Per IP or per GB? Run your own number

At Bright Data's own prices, one $1.40 shared IP pays for itself against $0.60/GB billing at about **2.3 GB of traffic a month**. Everything above that is cheaper on the per-IP plan, as long as the target tolerates the address.

That is far more aggressive than the industry rule of thumb, which puts the crossover nearer 30 GB per IP per month. The gap exists because most providers sell per-IP plans with unlimited-but-throttled bandwidth and mediocre address quality, so the comparison isn't purely arithmetic. Bright Data's per-GB pool and its per-IP plans also draw on different address pools, so a gigabyte through the shared rotating pool isn't identical to a gigabyte through a rented IP.

Use the arithmetic as a floor and the 30 GB figure as a sanity check. Under 2 GB a month, buy per GB and stop thinking about it. Between 2 and 30 GB, per-IP is cheaper on paper, so test whether the target accepts the addresses before committing. Above 30 GB per IP, per-IP billing is the only sensible option, and a dedicated IP at $2.20 covering its full 100 GB allowance works out to a ceiling of about $0.022/GB.

👉 [Compare the per-IP ladder against the per-GB rate before choosing a billing model](https://get.brightdata.com/1i6720kvc3fm)

## Why a three-cent IP is shared by twenty customers

IPv4 addresses cost real money to lease. The IPv4Center H1 2026 market report puts the average lease at **$0.5859 per IP per month**, which sets a hard floor under every shared proxy product. Bright Data's $1.40 shared IP is roughly 2.4 times the lease cost, so a small number of customers can cover it. Webshare's $0.0299 IP needs about twenty paying customers per address to break even, and Decodo's $0.10 shared IPs sit in the same territory.

None of that is fraud. It is what the price implies, and it matters for one specific job: keeping an identity. Sessions that must stay logged in, ad accounts, marketplaces that ban on shared-IP overlap, or a partner that whitelists your address all break when the address underneath is rented to nineteen other people. Buy dedicated at $2.20 for those, and use the $1.40 shared tier for anonymous reads where the address is disposable.

## Where datacenter IPs fail, and what to buy instead

Known hard failures for this proxy class: Amazon, LinkedIn, Instagram, Google SERP without CAPTCHA handling, and most Cloudflare-fronted sites. Expect a challenge page rather than a slow response.

The volume behind those filters explains it. Bots made up more than 53% of web traffic in 2025 and 40% of all traffic was classified as malicious, according to the Thales 2026 Bad Bot Report, and datacenter ranges carry a large share of that automation. Sites that check hosting ASNs are not being paranoid, they are being cheap.

When you hit the wall, switch proxy type rather than buying more datacenter IPs. ISP proxies keep a hosting-speed address registered to a consumer brand, residential routes through real user connections at $8/GB list on Bright Data's residential side, and mobile is for the last few percent of targets that reject everything else. The ten-request test from the top of this page is the trigger for that switch.

IPv6 is a partial exception worth knowing about. Native IPv6 access to Google passed 50% for the first time on 28 March 2026, at 50.10%, per Internet Society Pulse, and IPv6 addresses sell for cents (Proxy-Seller lists them at $0.02). A site without an AAAA record cannot be reached over IPv6 at all, so treat IPv6 as a targeted supplement for known IPv6-native targets, not a default replacement for your IPv4 list.

👉 [Check Bright Data's datacenter country coverage against the markets you actually scrape](https://get.brightdata.com/1i6720kvc3fm)

## How Bright Data compares with the other names on the list

Bright Data is not the cheap option in this market, and the table below shows by how much. All figures are published list prices, not quotes.

| Provider | Billing model | Published entry price | What changes the bill |
| --- | --- | --- | --- |
| Oxylabs | Per GB and per IP | $0.60/GB shared, dedicated from $2.00/IP | 188 countries, dedicated rate falls to $1.20/IP at volume, ~1.9M dedicated IPs |
| Rayobyte | Rotating per GB, static and semi-dedicated per IP | $0.30/GB rotating, $2.50/IP US dedicated (5–99) | 29 static countries, 5-IP minimum, $1/IP semi-dedicated capped at 3 users, 15–25% off from 100 IPs |
| Proxy-Seller | Per IP | $0.49/IP IPv4, $0.02/IP IPv6 | Unlimited traffic, 800+ subnets, replacement or refund within 24 hours |
| IPRoyal | Per IP by term | $1.57/IP for 30 days, $1.39 for 90 days | Unlimited bandwidth with a 100 GB/month per IP fair use, 50+ countries, refund within 24 hours under 500 MB used |
| DataImpulse | Per GB | $0.50/GB, $0.45 at 1 TB | 195+ locations, purchased traffic never expires |
| Evomi | Per GB | $0.45/GB pay-as-you-go, $0.30/GB at 1 TB | 181 countries, 512-byte minimum billed per request |
| Decodo | Per GB and per IP | $0.60/GB, shared IPs from $0.10 | Shared IPs in 18 locations, dedicated only US, UK, Germany and Japan, dedicated from $2.50/IP |

Three conclusions follow from that spread.

On price per address, Proxy-Seller at $0.49 undercuts Bright Data by nearly two-thirds. On price per gigabyte, Evomi at $0.30/GB at the 1 TB tier beats Bright Data's $0.60. Bright Data's case rests on the 98-country list, which is wider than Decodo's 18 shared locations or Rayobyte's 29 static countries, plus the pooled 1 TB allowance, the free Proxy Manager and enterprise paperwork in place.

Vendor stability is worth checking too. NetNut was seized by the FBI in July 2026 and its parent suspended service, which is the reason it doesn't appear above. Before committing a production pipeline to any provider, confirm the company is still operating and still billing.

## Trial, refund, and what to confirm with sales

Bright Data does not publish a general money-back window for datacenter plans on the pricing page. The trial on the proxy side is a **one-time $2 credit valid for 7 days**, according to 2026 pricing breakdowns, and at least one of those breakdowns reports subscription fees as non-cancelable and non-refundable. Older roundups describe a free trial, which is where the conflicting advice online comes from.

Plan accordingly. Treat the first order as the test, keep it at the 10-IP shared tier, and run your ten-request test plus a few hundred requests per IP inside the first days. Get the refund terms, the overage rate above 100 GB per IP, and the price that applies at 1,000 IPs confirmed in writing before any annual commitment.

👉 [Start on the 10-IP tier and confirm the terms before scaling up](https://get.brightdata.com/1i6720kvc3fm)

## Which one to buy

Match the job, not the brand:

- **Under 2 GB a month, tolerant targets:** the per-GB pool at $0.60. No IP rental to waste.
- **Steady scraping across several countries:** shared IPs, 10 at $1.40 ($14/month) for the pooled 1 TB, and buy more only when the allowance runs out.
- **Logged-in sessions, ad accounts, whitelisted partners:** dedicated at $2.20. A shared address rented to other customers will eventually collide with someone else's bans.
- **Cloudflare, Amazon, LinkedIn or Instagram in the target list:** none of the above. Move to ISP or residential and keep the datacenter budget for the endpoints that accept it.
- **More than 1,000 IPs:** sales, because the public ladder stops there.

Before you pay, confirm four items: the overage rate above 100 GB per IP, whether the $0.90/IP rate applies to shared or dedicated at 1,000 IPs, the refund terms in writing, and that every country on your list is actually in stock for the plan you chose.

👉 [Open Bright Data's datacenter pricing and build the 10-IP order](https://get.brightdata.com/1i6720kvc3fm)
