# vmrack legit? Which of the three route tiers actually carries CN2 GIA, what the 99% SLA excludes, and where a “3-day refund” really goes (full plan table)

VMRack is a real hosting operation. Its IPs sit in **AS46783 EASY LINK LLC**, the machines run AMD EPYC-Rome silicon in a Los Angeles facility the company says it owns and operates, and independent testing recorded Geekbench 5 single-core scores between **1011 and 1308**, with native US IPs unlocking Netflix, Disney+, TikTok and ChatGPT. The paperwork is where it gets cold: every payment is non-refundable in cash, disputing a charge closes your account and is billed back at **$40 per hour**, and the 99% SLA explicitly does not cover DDoS attacks or IPs blocked by a third party.

So “legit” splits into two questions. Is the product real? Yes, and there is third-party evidence behind the hardware, the route and the IPs. Is it a comfortable place to keep money? No. Whether that matters depends on which of its three bandwidth classes you pick, because only one of them is the product the marketing describes.

## The short version before you read 2,000 words

- **Buy the L3 / Premium class or buy nothing.** It is the only tier that carries CN2 GIA + AS9929 + CMIN2 together. The middle “Platinum” class tested as returning over Unicom 4837 no matter which carrier was probed, and L1 has no China optimisation at all.
- **The cheapest verified Premium entry is $9.99/month**: L3.VPS.DC2.2C2G.Base, Los Angeles, 2 vCPU / 2 GB RAM / 20 GB system disk / 1 TB monthly traffic at 500 Mbps.
- **Treat the money as spent.** Refunds come back as account credit, not cash, and “poor network quality” is a named exclusion.

👉 [Check the current L3 Premium configuration and price](https://www.vmrack.net?ref_code=5whBVvrNuhh)

## Full plan table (verified reference snapshot, not a static price list)

VMRack prices through a configurator that re-quotes as you change CPU, RAM, disk, traffic and IPs, so there is no frozen price list to copy. The rows below are configurations whose prices were captured from VMRack’s own offer data by third-party trackers between 24 November and 6 December 2026. Confirm the number on the checkout page before paying.

| Plan | Route / DC | vCPU / RAM / Disk | Price (monthly) | Order |
| --- | --- | --- | --- | --- |
| L1.VPS.2C4G.Base | Global BGP, LAX-DC1 | 2C / 4 GB / 60 GB NVMe | $5.66 | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L1.VPS.DC2.2C2G.Base | Global BGP, LAX-DC2 | 2C / 2 GB / 20 GB NVMe | $6.66 | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L2.VPS.DC2.2C2G.Base | Platinum, LAX-DC2 | 2C / 2 GB / 30 GB NVMe | $7.88 | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L2.VPS.2C4G.Base | Platinum, LAX-DC1 | 2C / 4 GB / 60 GB NVMe | $8.88 | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L1.VPS.4C4G.Plus | Global BGP, LAX-DC1 | 4C / 4 GB / 80 GB NVMe | $9.66 | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| **L3.VPS.DC2.2C2G.Base** | **Premium, LAX-DC2** | 2C / 2 GB / 20 GB NVMe / 1 TB | **$9.99** | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L1.VPS.DC2.2C2G.Plus | Global BGP, LAX-DC2 | 2C / 2 GB / 30 GB NVMe | $12.66 | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L2.VPS.4C4G.Plus | Platinum, LAX-DC1 | 4C / 4 GB / 80 GB NVMe | $12.88 | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L2.VPS.DC2.2C2G.Plus | Platinum, LAX-DC2 | 2C / 2 GB / 30 GB NVMe | $12.88 | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L3.VPS.2C2G.Base | Premium, LAX-DC1 | 2C / 2 GB / 40 GB NVMe | $13.99 | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L1.VPS.4C8G.Plus | Global BGP, LAX-DC1 | 4C / 8 GB / 100 GB NVMe / 16 TB at 5 Gbps | $16.66 | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L3.VPS.2C4G.Base | Premium, LAX-DC1 | 2C / 4 GB / 60 GB NVMe | $19.99 | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L2.VPS.4C8G.Plus | Platinum, LAX-DC1 | 4C / 8 GB / 100 GB NVMe | $20.88 | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L3.VPS.DC2.2C2G.Plus | Premium, LAX-DC2 | 2C / 2 GB / 30 GB NVMe | $23.99 | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L1.VPS.DC2.2C4G.Pro | Global BGP, LAX-DC2 | 2C / 4 GB / 40 GB NVMe | $25.66 | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L3.VPS.DC2.2C4G.Pro | Premium, LAX-DC2 | 2C / 4 GB / 40 GB NVMe / 3 TB | $36.99 | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L3.VPS.4C4G.Plus | Premium | 4C / 4 GB | $49.99 | [View plan](https://www.vmrack.net?ref_code=5whBVvrNuhh) |

Above the VPS ladder there is bare metal: `bms.s1g.xlarge` starts at **$860/month** with a Xeon Gold 6140, 64 GB DDR4, 1.6 TB NVMe and 100 Mbps to 1 Gbps, and it shares the same three bandwidth classes as the VPS configurator. The media side is usage-billed: CDN gives 30 GB free monthly then $0.005/GB, object storage starts at $0.0004/GB/day, and cloud transcoding bills by output minute and screenshots. CDN, storage and transcoding pages carry beta labels, so treat SLA and quota as something to confirm rather than assume.

Availability moves. Aggregator snapshots in early December 2026 showed several L1 and L2 configurations sold out, which is a dated observation, not a promise about today.

## What is actually verifiable, and what is just the vendor talking

**Company and network.** The IP space resolves to AS46783 EASY LINK LLC, the site footer names EASY LINK, LLC, and the terms identify EASY LINK, LLC as the contracting provider. An ASN registration is a checkable artefact, not a marketing line.

**Facility.** Compute runs in Los Angeles, in what is described as a self-built facility at Equinix LA4. Two independent write-ups accept the self-built characterisation and call it heavy-asset for a provider of this size. The specifics (2N UPS, precision cooling, VESDA smoke detection, gas suppression, 7×24 access control with CCTV and on-site engineers) come from VMRack’s own published description, so read them as vendor specification.

**Hardware.** AMD EPYC-Rome, confirmed by an independent review. Geekbench 5 single-core landed at **1245 on the Premium class**, with 1011 to 1308 across two separate runs. Disk throughput sat around **500 MB/s**, and a full LNMP 2.0 stack installed in 12 minutes.

**IPs and streaming.** Native US addresses on Cogent/Arelion, reported by IP tools as residential-grade. A first-hand test found Netflix, Disney+, YouTube, TikTok, Spotify and ChatGPT all unlocking natively. VMRack’s own blog claims the same plus Amazon Prime Video and the Texas/Los Angeles Netflix libraries, and its own Scamalytics check claims an unusually low fraud score. The unlock result has independent backing; the fraud score does not.

**DDoS.** VMRack states that all network VPS get 200 Gbps+ of mitigation by default with no ticket required. Keep that sentence away from the SLA section below, because they answer different questions.

**Third-party scores.** A September 2026 review scored it **3.8 overall with 4.5 for features**, noting the 4.5 applies to the top class. A directory site verified in November 2026 gives **4.4/5**. Different sites, different scales, no averaging.

## Why it reads as “not legit” even though the product exists

**The 2014 problem.** The brand says it was founded in Los Angeles in 2014. The domain `vmrack.net` was registered on **30 June 2025**. Both facts can be true: an operator can run for a decade under another name and launch a new consumer brand in 2025. What damages trust is that the official site never explains the gap. A buyer comparing dates sees a nine-year history claim sitting on a one-year-old domain and has to guess.

**The customer numbers.** “30,000+ customers” and “150,000+ active servers” appear on the site with no independent corroboration anywhere. They may be accurate at the Easy Link group level. They are unverifiable as stated, so treat them as marketing.

**The naming.** Three bandwidth classes share one pricing page under names that read as near-equivalents. “Platinum” outranks “Premium” in most buyers’ heads, and here Platinum is the cheaper route on mainstream carriers. “Global BGP” sounds like the widest network and is the one with no China optimisation whatsoever. The Chinese configurator is blunter, labelling them 三网精品, 三网优化 and 美国原生, but the English page does not. The carrier list is the only reliable guide: **CN2 GIA + AS9929 + CMIN2 means L3 Premium**, 163 + 10099 + CMI means L2, and L1 is plain international transit.

**The route test.** A reviewer ran traceroutes on the L2 / Platinum class across carriers and got the same answer every time: return traffic resolving over **Unicom 4837**. The same review’s conclusion was that only L3 is worth buying, with L1 and L2 making sense as landing nodes. As the review put it, the marketing leads with CN2 GIA, CUII and CMIN2 because that description is true of one class out of three. The other two are not fake products. They are simply not the product being advertised above them.

## The price you see is not a price list

There is no stable published price table. An independent review read the configurator twice within minutes and watched the entry selection move from **$11.50 to $6.50**. Options reprice as you toggle them, which is good if you want to strip CPU or disk you do not need, and bad if you want to compare against a competitor’s fixed plan.

Two billing models coexist: a monthly traffic package, or fixed bandwidth. Traffic-package plans do not bill overage, they throttle public bandwidth until the 30-day cycle resets, and an “Add Data” top-up restores full speed. The smallest starter package ships with 1 TB of traffic by default.

The two configurations most people end up comparing:

|  | L3.VPS.DC2.2C2G.Base | L3.VPS.DC2.2C4G.Pro |
| --- | --- | --- |
| Price | $9.99/mo | $36.99/mo |
| vCPU | 2 | 2 |
| RAM | 2 GB | 4 GB |
| System disk | 20 GB | 40 GB |
| Traffic | 1 TB | 3 TB |
| Port | 500 Mbps | 500 Mbps |

You pay **3.7×** for double the RAM, double the disk and triple the traffic on the same core count and the same port speed. For a blog, a landing page, a single storefront or a proxy node, the $9.99 entry does the job and the extra $27 buys headroom you will not use. Move to the $36.99 tier when you are running several sites on one box, a database that wants RAM, or sustained concurrency that 2 GB cannot hold.

One more line item worth knowing: renewal prices can change with at least 30 days’ notice, applied from the next renewal. Trackers currently show renewals at the same rate as the initial term, but that is a term in the contract, not a guarantee.

👉 [Start from the $9.99 Premium plan and build up from there](https://www.vmrack.net?ref_code=5whBVvrNuhh)

## The terms, in the order they will bite you

**No cash refunds.** The terms state that all payments received are non-refundable, and remedies are issued as account credit you cannot withdraw. “Poor network quality” and “suffering a DDoS attack” are named exclusions.

**The 3-day refund you read about is credit.** Posts circulating in Chinese review channels mention a 3-day full refund and a 7-day partial refund. Those numbers come from a real policy, but the payout is account credit, not money back to your card. As updated in June 2026: a new order within 3 days using no more than 10 GB of VPS transfer can qualify for full credit after payment-gateway fees are deducted; a partial-credit rule applies up to day 7 based on remaining time or remaining transfer, whichever is lower; renewals, network quality complaints and IP-geolocation complaints are excluded; and there is a cap of three refunds per product series. Anyone who tells you VMRack has a clean 3-day money-back guarantee has skipped the payout method.

**Disputing a charge is expensive.** Terms clause 7: opening a payment dispute closes the account, and VMRack can bill the handling time at **$40 per hour in 15-minute increments**, with services kept offline until that invoice is settled. If something goes wrong, a support ticket is the cheap route and a chargeback is the expensive one.

**The 99% SLA has six doors out.** Excluded from the uptime commitment: scheduled and emergency maintenance; your own software, configuration or data; resource-limit enforcement and fair use; security incidents, including DDoS attacks against your own VPS and VMRack’s own mitigation responses such as traffic scrubbing, rate limiting, null-routing or blackholing (the clause says plainly that DDoS filtering is not offered as part of an SLA plan); network and third-party failures, including any IP blacklisted, blocked or filtered by a government, regulator or other third party; and non-payment or compliance issues.

**You have three days to claim.** Service credits must be filed within **3 days** with logs or monitoring evidence, otherwise the right to a credit is waived. The credit table itself is concrete: below 99% availability gets half a month, below 95% gets a full month, below 90% gets two months.

**It has already shipped a billing bug.** On 1 December 2025, VMRack publicly apologised in a community forum for pushing bidirectional billing to production without adequate testing, which halved the metered traffic on existing plans mid-contract. Affected users were compensated according to the review that covered it. The episode is a fair proxy for how the company operates: the mistake was real, the acknowledgement was public and under its own name, and the fix was credit-shaped like everything else here.

**Support is a form.** Marketing copy mentions phone, email and chat, but the site publishes no phone number, no support email and no chat widget; the contact page is a sales form. If you need a human on the phone at 2 a.m., this is not the provider.

## How it compares, in plain numbers

The following figures were recorded in a single review dated 27 September 2026 and have not been independently re-checked here. Use them as a rough frame, not as live quotes.

| Provider | What you get | Recorded price | Policy note |
| --- | --- | --- | --- |
| DMIT | CN2 GIA entry | $10.90/mo | Published 99% SLA with credit table, 3-day full and 30-day partial refunds, written IP-replacement policy |
| VMISS | CN2 GIA + AS9929 + CMIN2 on one box | from CAD $5.00/mo | Lower monthly commitment for the same route category |
| LightLayer | Global class, 100–200 Mbps unmetered | $24.99/year | Bandwidth-per-dollar play |
| RackNerd | Entry annual VPS | $21.99/year | Cheapest-outlay comparison |
| HostDare | Promo annual VPS | $19.49/year | Cheapest-outlay comparison |

The honest read: if an enforceable refund and a written IP-replacement policy matter more to you than saving a few dollars, DMIT is the safer structure at a comparable entry price. If you want the same three-carrier combination for less per month, VMISS undercuts it. VMRack’s case rests on the Los Angeles facility, the native IP pool and the fact that its Premium tier is genuinely triple-carrier rather than single-carrier with a premium label.

## Who should buy, and who should walk

**Buy if** you need a US native IP with a China-optimised return path, you are paying monthly rather than annually so your exposure stays small, you can run your own traceroutes in the first 72 hours, and you are comfortable treating the payment as spent. The $9.99 Premium entry is the rational starting point; upgrade only when RAM or traffic actually runs out.

**Walk if** you need a refund you can spend, you need DDoS covered inside an SLA, you need nodes outside Los Angeles, you want the cheapest annual box on the market, or you want a support channel with a phone number. None of those are unreasonable requirements. They are just not what this provider sells.

## Four checks before you pay

1. **Confirm the class, not the name.** At checkout, look for CN2 GIA + AS9929 + CMIN2 in the carrier list. If you see 163 + 10099 + CMI, you are on L2 and you are not buying the route the ads describe.
2. **Test the return path in the first three days** and save the traceroute output. The SLA claim window is 3 days, and the credit-only refund window runs on the same clock.
3. **Watch the traffic meter through the first billing cycle.** The December 2025 metering incident halved allowances on existing plans, and the only way to catch a repeat early is to compare the console against your own accounting.
4. **Match the configurator total against the checkout total.** Prices re-quote as options change, and the last screen is the only one that counts. Payment methods on record: Alipay, PayPal, Stripe and credit cards, with USDT mentioned in VMRack’s own blog.

## FAQ

**Is VMRack a scam?** There is no evidence of that. A registered ASN under EASY LINK LLC, EPYC hardware confirmed by independent benchmarks, native IPs that unlock major streaming services, and a vendor that posts under its own name and compensated users after a public billing failure all point to a real, operating business. The risk here is commercial, not fraudulent: you are buying from a young brand with non-refundable terms.

**What is the difference between L1, L2 and L3?** L3 Premium is CN2 GIA + AS9929 + CMIN2, the only true three-carrier China-optimised tier. L2 Platinum is 163 + 10099 + CMI on paper, and tested as returning over Unicom 4837 regardless of the carrier probed. L1 Global BGP has no China optimisation at all and is priced for international traffic.

**Can I get my money back?** Not in cash. Cancellations are settled as non-withdrawable account credit, with a 3-day full-credit window capped at 10 GB of transfer, a partial-credit rule up to day 7, gateway fees deducted and a limit of three per product series.

**Does the SLA cover DDoS?** No. The clause states that DDoS filtering is not part of an SLA plan, and mitigation responses such as null-routing are listed as exclusions. The 200 Gbps+ of default mitigation is a separate operational feature, not a contractual uptime guarantee.

**Why was the domain registered in 2025 if the brand started in 2014?** A new consumer domain for an older operator is a normal pattern, and a 2025 registration does not contradict a 2014 founding. The problem is that VMRack never explains the gap on its own site, so you are left to take the claim on trust.

**Does it unlock Netflix and ChatGPT?** An independent first-hand test found Netflix, Disney+, YouTube, TikTok, Spotify and ChatGPT unlocking natively. The terms do not guarantee streaming access and exclude IP replacement or credit requests made solely on that basis, so treat unlocking as a strong current observation rather than a contractual feature.

If you have read this far and the terms still work for you, the sensible move is the smallest Premium configuration, tested hard in the first three days, upgraded only when the meter says so.

👉 [Order the L3 Premium plan at $9.99/month](https://www.vmrack.net?ref_code=5whBVvrNuhh)
