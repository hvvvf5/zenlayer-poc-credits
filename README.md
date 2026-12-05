# Zenlayer POC credits: how the 30-day cap works, how the 7-day ZGA trial differs, and how to redeem a voucher code (with the bill math)

Zenlayer POC trial credits are voucher-based: they only pay for the products named on the voucher, and the official billing documentation caps them at **30 days per resource**. From day 31 onward on that same resource, the charges come out of your real account balance.

Two other numbers get mixed into that one, so it's worth separating them up front. A free ZGA proof of concept runs **7 days** at **10 Mbps** on **one accelerator**, and a voucher's 30 days is a billing ceiling, not a free month of anything. Below: what a voucher is and isn't, the redemption flow with its two error messages, where the deduction shows up on your bill, and the cases where POC credit stops being enough.

> **Quick orientation**
> - Testing global acceleration? The ZGA free POC is 1 accelerator, 10 Mbps, 7 days, started through AWS Marketplace.
> - Testing a single API across AI models? AI Gateway offers a 7-day trial or POC to qualified new customers, arranged by email.
> - Already holding a code? Redeem it under **Billing Center > Overview**. Codes are case-insensitive and single-use.
> - 👉 [Open the Zenlayer console to check your vouchers and start an order](https://console.zenlayer.com/referral?referralCode=yCQu4S3U)

## What Zenlayer publishes with a starting price today

Zenlayer does not publish one combined price list for every product line. The figures below are the ones that appear on official pages, with the page date noted where it matters.

| Product line | Starting price | Billing cycle | Trial / POC route | Entry |
| --- | --- | --- | --- | --- |
| Bare Metal S-Series | from $0.587/hr; limited-time from $77/mo in select locations | Hourly, or monthly+ subscription for a discount | No published POC terms for this tier | [Check S-Series availability](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |
| Bare Metal M-Series | from $1.803/hr; limited-time from $519/mo | Hourly, or monthly+ subscription | No published POC terms for this tier | [Check M-Series availability](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |
| Bare Metal L-Series | from $2.289/hr; limited-time from $659/mo | Hourly, or monthly+ subscription | No published POC terms for this tier | [Check L-Series availability](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |
| ZGA (Global Accelerator) | Contract or metering package, quoted through AWS Marketplace; no list price in the POC guide | Bandwidth contract, or prepaid traffic package | Free POC: 1 accelerator, 10 Mbps cap, 7 days | [Start from the console](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |
| AI Gateway | $500.00 credit unit, per month, under contract | Prepaid credit drawn down by usage | 7-day free trial or POC for qualified new customers, by email request | [Open an AI Gateway order](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |
| Elastic Compute (VMs) | Billed per second; rate shown in the console | Pay-as-you-go, delete to stop billing | Not documented as a POC product | [Open the console](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |

The Bare Metal prices come from a Zenlayer page dated **2023-11-25**, labelled "starting from" and varying by location, so treat them as list reference rather than a live quote for December 2026. Each server includes one free public IPv4 and one free public IPv6; extra IPs are purchased separately. Monthly or longer subscriptions bundle some bandwidth, between 10 and 50 Mbps flat rate or 1.5 to 7.5 TB of transfer depending on the site.

## What does "30 days per resource" actually mean?

The billing docs state it in one sentence: *"POC trial credits can be applied to each resource for up to 30 days. Any charges incurred beyond 30 days must be paid with your real account balance."*

Three things follow from that wording.

The clock runs **per resource**, not per account. A server you launch in week one and a second one you launch in week three each carry their own 30-day window, so a staggered test doesn't burn one shared allowance.

Day 31 is a hard edge for that resource. Nothing in the docs describes a partial extension or a prorated taper; the voucher simply stops matching that resource and the normal rate applies to your balance.

**30 days is a ceiling, not a promise.** The same page adds that "additional terms and conditions may apply to individual voucher campaigns." A campaign can be narrower than 30 days. The number on your own voucher's valid-time field is the one that governs, which is why the console puts a countdown under it.

## Why the 7-day ZGA POC is not a 30-day free trial

Zenlayer ZGA supports a free POC with three fixed limits: **one accelerator, a 10 Mbps bandwidth cap, and 7 days of validity.** That is a product-level trial period. The 30 days is a billing-level cap on how long a credit can offset a resource. Both are true at once, and neither extends the other.

The setup path runs through AWS Marketplace rather than a self-serve console button:

1. Open the ZGA traffic billing page in AWS Marketplace, choose **Try for free**, then **Subscribe** to the FreeTrial Offer.
2. After subscribing you're redirected through **Set up your account** to register a zenConsole account with an email address and password.
3. Log in and create an accelerator; the 7-day POC type is available directly.
4. Before the POC expires, decide whether to continue: switch the subscription to the public offer (metering package) or buy bandwidth on AWS Marketplace (contract).

Step 4 is where trials get lost. If you don't formally purchase ZGA service, **the POC accelerator is suspended and its resources are retained for only one day.** Not a week, not a month. If the test was going well and you simply forgot to convert, you have 24 hours of retained configuration to work with.

Two more mechanics worth knowing before you buy:

- After purchasing, you must **change the accelerator type in the console** (for example from POC to Contract when you've bought bandwidth). The billing type and the resource type need to match.
- **Ten acceleration lines are created by default**, whether you bought a bandwidth contract or a traffic metering package. More than ten requires purchasing Zenlayer IP separately on AWS Marketplace, and those purchased lines work across all acceleration regions, not only CN2 for mainland China.

Contract bandwidth does not auto-renew. There is **one day** after expiry to renew; after the grace period the service stops and configuration data is kept for **7 days** before it's destroyed. Cancelling auto-renew on a metering package follows the same pattern.

## Redeeming a voucher code, and the two messages you might see

Voucher codes are redeemed either from the **Vouchers** page or from the redeem box on the **Vouchers** card in **Billing Center > Overview**. Codes are **not case-sensitive**, and **each code can be redeemed only once**.

The two error messages tell you different things, which matters when a code fails:

- **Voucher is already redeemed** means the code is real but has been used, possibly by a colleague on the same account.
- **Invalid voucher** means the code doesn't exist or is no longer valid.

A successful redemption puts the voucher on the **Available** tab immediately. From there, each voucher shows its name, the number of applicable products (hover for the full list, with links to order pages where you have permission), an available amount displayed as `available / total` in USD, and the valid-time range with a countdown that turns **orange at 7 days or less** and **red at 1 day or less**. You can search by name, sort by amount or valid time, and filter with **Show vouchers expiring within 7 days**.

What the voucher is not: money you paid in. It sits separately from your account balance, cannot be withdrawn, and cannot be spent outside the products and scenarios it was issued for. One voucher can be spread across several bills or orders until the available amount reaches zero.

Application is automatic. When a bill settles or an order is paid, any matching voucher is deducted first and only the remainder comes from your balance. On the order payment page you can see which vouchers apply, along with each name and code, and you can **choose not to use vouchers for that payment** if you'd rather preserve them.

## Where the deduction shows up on your bill

**Bills > Overview** reduces a month to three numbers: **Net Spend**, **Vouchers**, and **Refund**. The relationship is fixed: `Net Spend = Total Spend − Applied voucher amount`, and Net Spend is never negative.

**Bills > Bills Detail** carries the same **Applied voucher** column at billing-item level, so you can see which resource absorbed the deduction. The column is included in exports and can be toggled in column settings, which is the fastest way to confirm a POC resource actually stopped drawing credit on day 31.

For prepaid orders, the payment panel lists the voucher amount available for that order; hovering shows each voucher's name, code, and contribution. If the vouchers don't cover the order, the rest comes from your balance, and you only top up the amount still missing.

## When POC credit runs out, or isn't the right tool

POC credit is a testing allowance, and four situations push past it:

**A resource that needs to live past 30 days.** Migrations, load tests, and staging environments usually run longer than a month. Budget cash for day 31 rather than assuming the credit covers the whole exercise.

**Bandwidth above 10 Mbps on ZGA.** The free POC is capped at 10 Mbps, so it will not tell you how the network behaves under production traffic. That requires converting to a bandwidth contract or a metering package and running the real test there.

**More than ten acceleration lines.** The default ceiling applies to every ZGA customer regardless of billing mode.

**Anything that must stay up around the clock.** An unconverted POC accelerator is suspended at expiry with one day of retained resources, which is not a production posture.

AI Gateway has its own constraints. The listing sells a **$500 credit unit at $500.00 per month** under a contract model, drawn down by usage, with a single pricing dimension rather than tiers or instance sizes. The 7-day trial or POC is available to qualified new customers but must be scheduled by email, and cancellations are allowed at any time **without a refund**, with service running to the end of the current billing cycle.

## FAQ

**Can I withdraw POC credits or convert them to cash?**
No. Vouchers are held separately from your account balance, are not money you paid in, and cannot be withdrawn.

**Can more than one voucher apply to the same order?**
The payment panel lists each applicable voucher with its name, code, and the amount it contributes, so multiple vouchers can be in play. All of them still have to match the order's product and scenario.

**What happens to the unused part when a voucher expires?**
It moves to the **Expired** tab, described as vouchers that reached their end time before being fully used. The docs describe no conversion of the remainder into account balance or another voucher.

**My code returns "Invalid voucher." What now?**
The code either doesn't exist or is past its validity. Case isn't the issue, since redemption ignores case. If a colleague already used it, you'd see "Voucher is already redeemed" instead.

**How long is my data kept if a trial ends?**
For an unconverted ZGA POC, the accelerator is suspended and resources are retained for one day. For an expired bandwidth contract, configuration data is retained for 7 days after service stops.

**I've seen a $200 free credit mentioned for Zenlayer. Is that current?**
A Zenlayer Bare Metal page dated 2023-11-25 still carries the line "Try for free with a $200 credit." The current billing documentation, last updated 2026-09-15, describes vouchers and the 30-day POC rule but says nothing about a $200 signup credit. Treat that figure as an old page rather than a live offer, and check what your own voucher actually says.

## Picking the right entry point

Match the test to the product, not to the biggest number you've seen quoted:

- **Global acceleration, small-scale validation** → ZGA free POC, 1 accelerator, 10 Mbps, 7 days. Convert before it expires or lose the configuration after one day.
- **Acceleration under real traffic** → skip the POC ceiling and go straight to a bandwidth contract or metering package, then change the accelerator type in the console.
- **Multi-model AI access** → AI Gateway's $500 credit unit, with the trial arranged by email first.
- **Dedicated hardware in a specific city** → Bare Metal, hourly for a short evaluation, monthly if it's staying.

Two checks before you place the order. Open the voucher's **Applicable products** list and confirm the exact resource you're buying is on it, because the scope is fixed and a mismatch means the voucher simply won't apply. Then look at the countdown: if it's already **orange**, you have seven days or less, and it's worth deciding now whether to spend it this week or plan to pay cash from the start.

👉 [Open the Zenlayer console to review your vouchers and place the order](https://console.zenlayer.com/referral?referralCode=yCQu4S3U)
