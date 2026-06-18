---
okf_version: "0.1"
type: Guide
title: How payment works on FixTheMusic
description: Overview of the FixTheMusic payment flow — deposit to confirm the booking, then balance due 45 days before the event, all via Stripe.
resource: https://www.fixthemusic.com/okf/
tags: [fixthemusic, payments, stripe]
timestamp: 2026-06-18T00:00:00Z
---

# How payment works on FixTheMusic

FixTheMusic uses a two-stage payment model: a **deposit** to confirm the booking, followed by a **balance** due before the event. All payments are processed securely through **Stripe**, and funds are held by the platform until after the event.

## The payment flow

1. **Accept a quote** — once you've [compared quotes](/quotes/comparing-quotes.md) and chosen an act, accept their quote
2. **Receive deposit invoice** — a deposit invoice is emailed to you with a secure Stripe payment link
3. **Pay the deposit** — paying the deposit confirms the booking and secures the act for your date
4. **Receive balance invoice** — closer to the event, a balance invoice is emailed with another Stripe link
5. **Pay the balance** — the balance is due **no later than 45 days before the event**
6. **Event takes place** — the act performs at your event
7. **Act is paid** — funds are released to the act **one working day after** the event
8. **Leave a review** — after the event, you can leave a [verified review](/reviews/verified-reviews.md)

## Two-stage model

| Stage | When | What it does |
|---|---|---|
| Deposit | On accepting the quote | Confirms the booking and holds the date |
| Balance | No later than 45 days before the event | Completes payment before the performance |

## If your event is less than 45 days away

If you book an act when your event is **less than 45 days away**, the two-stage model doesn't apply — the **full amount** is payable upfront in a single payment. See [deposits](/payments/deposits.md) for detail.

## Why funds are held until after the event

Holding funds securely until after the event protects both sides:

- **You** are protected because the act hasn't been paid yet — there's a strong incentive for them to perform
- **The act** is protected because the money is already held by the platform and can't be reversed by you on the day
- See [payment security](/payments/payment-security.md) for the full picture

## What you'll never be asked to do

- Pay the **deposit** directly to the act by bank transfer, cash, or cheque — the deposit must always be paid via the Stripe payment link from FixTheMusic
- Pay outside the Stripe payment link sent from FixTheMusic for the deposit

## Cash settlement for the balance

While the standard process is to pay the balance via Stripe before the event, **cash settlement on the night is permitted** for the remaining balance. If you and the act agree to this arrangement, the deposit must still have been paid through the platform via Stripe.

If an act asks you to pay the deposit directly, contact FixTheMusic — the deposit must go through the platform to keep your money protected.

## Related

- [Deposits](/payments/deposits.md)
- [Balance](/payments/balance.md)
- [Payment security](/payments/payment-security.md)
- [Invoices](/payments/invoices.md)
