# OKX Options Fees Explained: What Do You Actually Pay Per Trade — Maker vs. Taker, Exercise Costs, Liquidation Charges, VIP Tier Discounts, and How to Cut Every Fee by 20% (With Full OKX vs. Deribit Comparison)

If you've ever looked at a crypto options trade and thought, "wait, how much did I just pay in fees?"— you're not alone. OKX options fees aren't complicated, but they're layered enough that most traders who don't read the fine print end up leaving money on the table. There's the trading fee itself, the exercise fee at expiry, the liquidation clearance fee if things go sideways, and the combo discount that most people completely miss. Once you actually understand each piece, OKX starts looking pretty cost-efficient — especially compared to Deribit, which is the other platform that serious options traders usually benchmark against.

This article walks through every cost layer on OKX options, shows you the full VIP tier breakdown, compares OKX against Deribit head-to-head on fees, and explains how registering with the invitation code **CASH20** gives you a permanent 20% fee rebate stacked on top of all of this.

---

## **What Makes OKX Options Fees Different From Spot and Futures**

Most traders who come from a spot or perps background expect options fees to work the same way — flat percentage on notional, done. OKX options have a few extra layers worth understanding.

On **spot trading**, the fee is simple: a percentage of what you receive when the order fills. Regular users pay 0.08% maker and 0.10% taker.

On **futures and perpetuals**, the same maker/taker model applies but at lower base rates: 0.02% maker and 0.05% taker for regular users — which is already competitive globally.

**Options are different** for two reasons: first, there's a **fee cap at 7% of the option premium** for each trade. This cap protects buyers of deeply out-of-the-money options from paying fees that dwarf the option's actual value. Second, there are **additional fee types** that don't exist in spot or futures: the exercise fee and the liquidation clearance fee.

---

## **OKX Options Fee Structure: All the Layers**

### Trading Fee (The Main One)

This applies every time you open or close an options position. OKX uses the same maker/taker model here.

For regular users:

- **Maker fee**: 0.02%
- **Taker fee**: 0.03%

The formula depends on whether you're trading **coin-margined** (e.g., settled in BTC) or **USD-margined** options:

- **Coin-margined**: $$\text{Fee} = \min(\text{fee rate} \times \text{multiplier} \times \text{contract size} \times \text{contracts}, \ 7\% \times \text{fill price} \times \text{multiplier} \times \text{contract size} \times \text{contracts})$$

- **USD-margined**: $$\text{Fee} = \min(\text{fee rate} \times \text{multiplier} \times \text{contract size} \times \text{contracts} \times \text{index price}, \ 7\% \times \text{fill price} \times \text{multiplier} \times \text{contract size} \times \text{contracts})$$

That 7% cap is the key detail. When an option is cheap (like a far OTM call trading at 0.0005 BTC), the percentage fee would still be bounded so it doesn't exceed 7% of what that option is actually worth. This makes OKX far more buyer-friendly on low-premium options than exchanges without a cap.

**Practical example**: BTC options have a multiplier of 0.01 and a contract size of 1 BTC. Say you buy 100 call option contracts as a taker (maker fee 0.02%, taker fee 0.03%), and the fill price is 0.05 BTC.

- Standard fee: $$0.03\% \times 0.01 \times 1 \times 100 = 0.0003 \text{ BTC}$$
- Cap check: $$7\% \times 0.05 \times 0.01 \times 1 \times 100 = 0.0035 \text{ BTC}$$
- You pay the minimum: **0.0003 BTC**

### Exercise Fee

This only applies when your option is exercised at expiry — not if it expires worthless. The formula is:

$$\text{Exercise fee} = \min(0.02\% \times \text{multiplier} \times \text{contract size} \times \text{contracts}, \ \text{taker fee tier} \times \text{multiplier} \times \text{contract size} \times \text{contracts}, \ 7\% \times \text{settlement value})$$

Two important exceptions:

- **Day options (options that don't expire on Fridays) have no exercise fee.** This makes them cheaper than weekly or monthly options for buyers who plan to hold to expiry.
- The exercise fee only applies to exercised options — not to positions that expire out of the money.

### Liquidation Clearance Fee

This is the one that can really sting if you don't know it exists. If your short option position gets liquidated, OKX charges a clearance fee on top of normal taker fees:

| Position Type | Asset | Clearance Fee |
|---|---|---|
| Sell options (short) | BTC | 2.5% |
| Sell options (short) | ETH | 4.0% |
| Buy options (portfolio margin) | BTC | 0.1% |
| Buy options (portfolio margin) | ETH | 0.15% |

The 4% for short ETH options is significant. If you're writing puts or calls and running lean on margin, getting liquidated isn't just a loss on the position — that clearance fee adds real damage on top. This is why experienced options sellers on OKX obsess over their margin buffer.

### Options Combo Discount

This is where OKX gets genuinely clever on fee design. When you trade multi-leg strategies via OKX's RFQ (Request for Quote) system, **you get up to a 50% fee discount** on the overall combo.

The rule: for each underlying asset, fees are only charged on the side (buy or sell) with the higher notional. The lower-notional side goes free.

| Combo Structure | Fee Treatment |
|---|---|
| Buy 1 BTC call + Buy 1 BTC put | Both legs charged (same direction) |
| Buy 3 BTC call + Sell 2 BTC put | Only the buy (3 calls) leg is charged |
| Buy 3 BTC call + Sell 2 ETH put | Both legs charged (different underlyings) |
| Buy 3 BTC call + Sell 2 BTC put + Sell 2 ETH put + Buy 2 ETH call | BTC structure and ETH structure calculated separately |

If you're running straddles, strangles, spreads, or any other multi-leg structure, doing them through RFQ instead of legging in manually can cut your fee bill nearly in half. That's not a marketing line — it's just how the math works out.

---

## **OKX Options VIP Fee Tier Breakdown**

OKX recalculates your fee tier daily based on your 30-day trading volume or total assets held — whichever qualifies you for the higher tier. If you have sub-accounts, all their volumes combine for your tier calculation.

| Tier | Assets (USD) or 30-Day Volume (USD) | Maker Fee | Taker Fee |
|---|---|---|---|
| Regular | < $100K assets / < $1M volume | 0.0200% | 0.0300% |
| VIP 1 | ≥ $100K / ≥ $1M | Lower | Lower |
| VIP 2 | ≥ $200K / ≥ $5M | Lower | Lower |
| VIP 3 | ≥ $2M / ≥ $10M | Lower | Lower |
| VIP 4 | ≥ $5M / ≥ $20M | Lower | Lower |
| VIP 5 | ≥ $20M / ≥ $100M | Lower | Lower |
| VIP 6 | ≥ $50M / ≥ $200M | Lower | Lower |
| VIP 7 | ≥ $100M / ≥ $500M | Maker rebate | Lower |
| VIP 8 | ≥ $250M / ≥ $1B | Higher rebate | Lower |
| VIP 9 | ≥ $500M / ≥ $5B | Highest rebate | Lowest |

> Note: Specific VIP options rates (VIP 1–9) aren't published on the open fee page — they scale progressively downward from the regular 0.02%/0.03% base. VIP 7–9 users receive negative maker fees (rebates) meaning OKX pays you to make markets.

The key insight for most active traders: you don't need to hit VIP 3+ for options to become meaningfully cheaper. Even VIP 1 drops your spot and futures costs noticeably, and because tier is shared across all instruments, heavy spot traders automatically get options fee benefits without doing any extra work.

---

## **OKX vs. Deribit: Options Fee Comparison**

Deribit is the other name that comes up any time serious crypto options traders are compared. It's been the dominant BTC and ETH options venue by open interest for years. So how do the fees actually compare?

| Fee Type | OKX (Regular) | Deribit (Standard) |
|---|---|---|
| Options Maker | 0.02% | 0.03% |
| Options Taker | 0.03% | 0.03% |
| Fee Cap | 7% of premium | 12.5% of premium |
| Exercise/Settlement | ~0.02% (capped) | 0.015% (capped at 12.5%) |
| Combo Discount | Up to 50% via RFQ | Yes — min of buy/sell legs zeroed |
| Day Options Exercise | **No exercise fee** | Weekly futures exempt, but standard options not |
| Liquidation | Taker fee rate + clearance fee | Total fee capped at 25% of option value |
| Maker Rebate at Top Tier | Yes (VIP 7–9) | Yes (from VIP 1 for futures, not options) |

The big practical difference: OKX's 7% premium cap is tighter than Deribit's 12.5% cap, which means OKX buyers of cheap options pay proportionally less in fee edge cases. On straight trading fees for at-the-money options, they're nearly identical at the base tier. Deribit's advantage historically has been deeper options liquidity and a more specialized options market maker community. OKX's advantage is the broader ecosystem — you can hedge with perps, spot, and options all in one place and use portfolio margin mode to offset margin requirements across instruments.

For a retail options trader running directional strategies, OKX options fees are competitive with Deribit and better in some edge cases (the 7% cap, no exercise fee on day options). For institutional market makers who need maximum spread liquidity, Deribit's deeper book still has an edge, though OKX's RFQ system closes that gap for block trades.

---

## **Three OKX Options Products Worth Knowing**

OKX offers three ways to access options, each designed for a different type of trader:

**Simple Options** — Designed for beginners. You can only buy options (no selling/writing), there's no minimum capital requirement, and the interface is stripped down to the essentials: pick a direction, pick an expiry, pick a strike, click buy. Perfect if you want to run a defined-risk directional trade without touching a full options chain.

**Options Chain** — The professional interface. Shows all available strikes and expiries for an underlying in the standard grid format. Full buy and sell capability, all Greeks visible, and access to the full OKX order book. This is where you leg into spreads, straddles, or anything more complex.

**RFQ / Liquid Marketplace** — Block trading and multi-leg strategies. Minimum size of $10,000 USD. This is where the combo discount matters most — run a condor, calendar spread, or any multi-leg structure here and you'll pay fees on only the higher-notional side. Institutional traders and sophisticated retail users doing size should absolutely be using this channel.

| Product | Who It's For | Min Capital | Can Sell Options? | Combo Discount |
|---|---|---|---|---|
|  [Simple Options](https://okx.com/join/CASH20) | Beginners | None | No | N/A |
|  [Options Chain](https://okx.com/join/CASH20) | Experienced traders | None (overseas KYC) | Yes | On RFQ legs |
|  [RFQ/Liquid Marketplace](https://okx.com/join/CASH20) | Block/institutional | $10,000 min per RFQ | Yes | Up to 50% |

---

## **How to Cut OKX Options Fees by 20% Immediately**

There's one thing you can do before your first trade that permanently reduces every fee you pay: sign up using the invitation code **CASH20**.

The referral code gives you a **20% commission rebate** on trading fees — not a one-time promotion, but an ongoing rebate that applies to every trade going forward. On a platform where active options traders might run $50,000–$500,000 in monthly notional volume, the math adds up faster than it looks.

Quick example: Regular user taker fee is 0.03% on options. On $100,000 in options notional, that's $30 in fees. With a 20% rebate, you get $6 back — automatically. Every month. Without doing anything differently.

Beyond the fee rebate, new users who sign up through the referral link unlock OKX's welcome reward track, which advertises up to $10,000 USDT in trading bonuses. The realistic outcome depends on how much you deposit and trade in the first 14 days — casual users capture lower tiers, active traders can unlock significantly more. The 14-day clock starts from registration, so it's worth knowing the tasks in advance: complete advanced KYC, make a qualifying deposit (on-chain or bank transfer, not P2P or internal), and hit trading volume milestones.

The code must be entered **during registration** — there's no retroactive application. If you register without it, those bonuses are gone permanently.

> **How to use it**: Click 👉 [Join OKX with code CASH20](https://okx.com/join/CASH20). The referral field auto-fills. Confirm CASH20 appears, complete KYC, deposit, start trading. That's the entire process.

---

## **Practical Tips for Minimizing OKX Options Fees**

Understanding the fee structure is step one. Actually minimizing what you pay takes a bit more intentionality:

**Use limit orders as maker orders where possible.** The spread between maker (0.02%) and taker (0.03%) is only 1 basis point, but it's 33% cheaper to be a maker. For options, makers are traders who post bids/offers into the book and wait for them to fill. If your strategy allows patience, limit orders that rest in the book qualify for the lower rate.

**Use RFQ for multi-leg strategies.** If you're trading any structure with at least one buy leg and one sell leg on the same underlying, the combo discount can eliminate roughly half your fee load. Don't leg into spreads manually — do them via the Liquid Marketplace RFQ instead.

**Use day options when you don't want to hold to expiry.** The no-exercise-fee rule on day options (non-Friday expiries) is specifically valuable for buyers who plan to hold to settlement. It's a real cost advantage over weekly and monthly options for that use case.

**Avoid getting short options liquidated.** The clearance fee on short option liquidations — 2.5% for BTC shorts, 4% for ETH shorts — is punishing. If you're writing options, maintain a healthy margin buffer. The marginal cost of holding more margin is almost always lower than the cost of a forced clearance.

**Stack volume across sub-accounts.** If you run multiple sub-accounts on OKX, their 30-day volumes combine for your fee tier calculation. Traders who split capital across accounts still benefit from a unified tier, which can push you into a lower fee bracket without any single account needing the full volume threshold.

---

## **Who Should Be Trading Options on OKX**

OKX options work well across a fairly wide range of traders, but they're particularly suited to a few profiles:

If you already trade spot or futures on OKX, adding options to your toolkit makes a lot of sense here specifically because of portfolio margin mode. You can hedge a BTC spot position with a put option, and the margin system offsets the requirements across both positions — something you can't do if your options are on Deribit and your spot is somewhere else.

If you're a retail trader who wants limited-risk directional exposure without futures leverage, Simple Options is legitimately the most friction-free way to buy a call or put in crypto. No selling, no margin complexity, no minimum capital. Just pick your view and size.

If you're running more advanced strategies — calendar spreads, iron condors, delta-neutral hedging — the RFQ system and the combo discount make OKX meaningfully cheaper than legging into positions one trade at a time. The fee savings from the combo discount alone can justify the operational shift to using RFQ for structured trades.

---

## **Final Numbers: OKX Options Fee Summary**

| Fee Type | Amount | Notes |
|---|---|---|
|  [Trading Fee — Maker](https://okx.com/join/CASH20) | 0.02% | Scales down with VIP tier |
|  [Trading Fee — Taker](https://okx.com/join/CASH20) | 0.03% | Capped at 7% of premium |
| Exercise Fee | ~0.02% | Min of 0.02%, taker tier, 7% settlement value |
| Day Options Exercise | **0%** | No exercise fee on non-Friday expiries |
| Liquidation Clearance (short BTC) | 2.5% | On forced liquidation only |
| Liquidation Clearance (short ETH) | 4.0% | On forced liquidation only |
| Buy Options Clearance (PM mode, BTC) | 0.1% | Portfolio margin long positions |
| Buy Options Clearance (PM mode, ETH) | 0.15% | Portfolio margin long positions |
| Combo Discount | Up to 50% | Via RFQ/Liquid Marketplace |
| CASH20 Rebate | 20% back | Applied on all trading fees |

The 20% rebate via CASH20 applies to trading fees — so on a regular-tier taker trade, you effectively pay 0.024% instead of 0.03%. Small number, big difference over time.

👉 [Sign up on OKX with code CASH20 and start trading options here](https://okx.com/join/CASH20)

---

*Crypto options trading involves substantial risk. Fee structures and promotional offers are subject to OKX's current terms and may be updated. Always verify the latest fee rates directly on the OKX platform before trading.*
