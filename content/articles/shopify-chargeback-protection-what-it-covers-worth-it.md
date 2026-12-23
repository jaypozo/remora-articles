---
title: "Shopify Chargeback Protection: What It Covers and When It Is Worth It"
description: "Shopify chargeback protection (Shopify Protect) is free but narrow. Learn what it covers, 5 key eligibility rules and what it misses"
slug: "shopify-chargeback-protection-what-it-covers-worth-it"
date: "2026-12-23T00:01:21.633Z"
tags: ["shopify protect", "chargebacks", "shopify payments", "shop pay", "fraud protection"]
categories: ["Chargebacks", "Shopify Store Operations"]
focusKeyword: "shopify chargeback protection"
image: "https://lunlcdqhmcbtguifetlg.supabase.co/storage/v1/object/public/product-images/db686dfb-e29c-4fed-b151-7e99f41792e9/generated/7fd348bffe058af105d29a7a.jpg"
faq:
  - q: "Does Shopify Protect cover 'item not received' chargebacks?"
    a: "No. Shopify Protect only covers fraud-based and 'unrecognized transaction' chargebacks. Item not received is a non-delivery dispute and is excluded, even if your tracking shows the package was delivered to the correct address."
  - q: "Is Shopify chargeback protection free?"
    a: "Yes. Shopify Protect is included at no extra cost for US-based merchants who use Shopify Payments and have Shop Pay activated. When a covered chargeback is filed, Shopify reimburses the order amount and the chargeback fee automatically."
  - q: "What happens to my chargeback rate if Shopify Protect covers the dispute?"
    a: "The reimbursed chargeback still counts against your store's chargeback-to-transaction ratio. Shopify tracks every dispute regardless of who covers the cost, so a high volume of fraud chargebacks can still put your Shopify Payments account at risk even when each one is financially reimbursed."
  - q: "What fulfillment deadline do I need to meet to keep Shopify Protect coverage?"
    a: "You must mark the order fulfilled with a valid tracking number from a supported carrier within 7 days of the order date. The carrier must record the package as in transit within 10 days. Missing either deadline removes protection for that order, even if every other eligibility condition is met."
  - q: "Does Shopify Protect work if most of my customers don't use Shop Pay?"
    a: "It only applies to orders placed via Shop Pay. If most of your customers check out through standard Shopify Payments, PayPal, or a third-party gateway, the majority of your orders have no Protect coverage at all, and you would need to respond to any chargebacks on those orders yourself."
comparison_table:
  - name: "Fraud / Unauthorized (Shop Pay, US store, fulfilled on time)"
    attributes:
      "shopify_protect_covers": "Yes, full order cost + $15 fee reimbursed"
      "merchant_action_required": "None; Shopify manages the dispute"
      "key_evidence_if_uncovered": "AVS/CVV results, IP match, order history"
      "counts_against_chargeback_rate": "Yes"
  - name: "Fraud / Unauthorized (non-Shop-Pay or outside US)"
    attributes:
      "shopify_protect_covers": "No, not eligible"
      "merchant_action_required": "Submit evidence within response window"
      "key_evidence_if_uncovered": "AVS/CVV results, IP match, delivery confirmation"
      "counts_against_chargeback_rate": "Yes"
  - name: "Item Not Received"
    attributes:
      "shopify_protect_covers": "No, excluded dispute type"
      "merchant_action_required": "Respond with tracking and carrier delivery scan"
      "key_evidence_if_uncovered": "Tracking number, carrier scan, customer communications"
      "counts_against_chargeback_rate": "Yes"
  - name: "Item Not as Described / Quality Complaint"
    attributes:
      "shopify_protect_covers": "No, excluded dispute type"
      "merchant_action_required": "Respond with product photos, published description, shipping photos"
      "key_evidence_if_uncovered": "Product listing, photos of item shipped, pre-sale messages"
      "counts_against_chargeback_rate": "Yes"
  - name: "Credit Not Processed (refund already issued)"
    attributes:
      "shopify_protect_covers": "No, excluded dispute type"
      "merchant_action_required": "Submit proof that refund was issued and posted"
      "key_evidence_if_uncovered": "Refund confirmation, bank posting date, customer email exchange"
      "counts_against_chargeback_rate": "Yes"
---

## What does Shopify chargeback protection actually cover?

Shopify chargeback protection refers to Shopify Protect, a free, built-in program for US-based merchants using Shopify Payments and Shop Pay. The catch: it only applies to a narrow slice of orders, and the most common chargeback reasons are excluded entirely.

## The 5 eligibility rules for Shopify chargeback protection

Every one of these conditions must be true at the same time. Miss any single one and the order shows "not protected" in your admin.

-   **US-based store only.** Shopify Protect is available to US merchants with a valid Shopify Payments account. Stores outside the US receive no coverage at all.
-   **Shop Pay checkout.** The order must be placed through Shop Pay, Shopify's accelerated checkout, including Shop Pay orders via Facebook, Instagram, or Google. Standard Shopify Payments checkout, PayPal, Stripe, or any third-party gateway is excluded.
-   **Physical goods only.** Digital products, services, and in-store pickup orders are not covered. Custom orders that take longer than 7 days to make and ship are also ineligible.
-   **Fulfilled within 7 days with an approved carrier.** You must mark the order fulfilled and add a valid tracking number from a supported carrier within 7 days of the order date. The carrier must record the package as in transit within 10 days. Supported carriers include USPS, UPS, FedEx, DHL Express, and Canada Post. If you use an unsupported carrier, even for a single line item, the entire order loses protection.
-   **Fraud or "unrecognized" dispute reason only.** Shopify Protect covers chargebacks where the cardholder claims the transaction was unauthorized or unrecognized. That is it.

If a fraud chargeback then arrives, Shopify covers the order cost and the chargeback fee and manages the dispute. You must still provide proof of delivery, other information, and authorizations if Shopify requests them.

## What Shopify chargeback protection does NOT cover

This is where most small stores hit a wall. The majority of real-world chargebacks fall outside what Shopify Protect pays out.

-   **Item not received (INR).** If a customer claims a package never arrived, that is a non-delivery dispute, not a fraud-based one. Shopify Protect does not cover it, even if your tracking shows a delivery scan.
-   **Item not as described.** Quality complaints, wrong-product claims, and "not what I ordered" disputes are excluded entirely.
-   **Subscription renewals.** Only the first order of a subscription qualifies. Recurring billing disputes are on you.
-   **Non-Shop-Pay orders.** Any order checked out without Shop Pay has zero Protect coverage, regardless of the dispute reason.
-   **Digital products and services.** No coverage, full stop.
-   **Late fulfillment.** Ship on day eight and protection disappears, even if every other requirement is met.

One analysis found that because Shop Pay represents roughly 30–40% of a typical store's checkout volume, and because fraud-based reason codes account for only about 30% of disputes, Shopify Protect may realistically cover only 15–25% of a store's total chargeback exposure. The remaining 75–85% requires the merchant to respond and fight independently.

If you want to understand the broader strategic difference between letting customers dispute versus offering a refund yourself, the article on [chargeback vs refund for Shopify stores](https://app.remora.cx/articles/chargeback-vs-refund-shopify-store) walks through that trade-off in detail.

## The one thing Shopify Protect does NOT stop: the chargeback rate

Even when Shopify Protect fully reimburses you, the dispute still counts on your store's chargeback record. Shopify counts every chargeback toward your monthly chargeback-to-transaction ratio, regardless of who covers the cost. Unofficial guidance suggests stores should stay below a 1% ratio to remain in good standing with Shopify Payments. If the rate climbs too high, Shopify can freeze payouts or disable Shopify Payments altogether, reimbursement or not.

This matters a lot for small stores. A handful of disputes in a slow month can push the ratio above 1% even if each one is fully covered financially. Financial reimbursement and account safety are two separate things.

## When does Shopify chargeback protection actually cover you?

Shopify Protect is genuinely useful, and it is free, so there is no reason to turn it off. But it is a backstop for one specific type of problem, not a chargeback strategy.

It is most valuable when:

-   A large share of your orders come through Shop Pay
-   You sell physical goods with reliable, fast fulfillment (under 7 days)
-   You ship with USPS, UPS, FedEx, DHL Express, or Canada Post
-   Your chargeback exposure is mostly card-fraud based, not service complaints

It offers less value when:

-   Most customers check out via PayPal, a third-party gateway, or standard Shopify Payments (non-Shop-Pay)
-   You sell digital goods, made-to-order products with long lead times, or services
-   Your chargebacks tend to be "item not received" or quality complaints
-   You are outside the United States

For the gaps Shopify Protect does not reach, your best tool is a fast, well-documented response. The article on [how to prevent chargebacks in your Shopify store](https://app.remora.cx/articles/how-to-prevent-chargebacks-shopify-store) covers the upstream steps, clear policies, shipment communication, and accurate billing descriptors, that reduce disputes before they become formal chargebacks.

## What to do when a chargeback is NOT covered by Shopify Protect

When a chargeback falls outside Shopify Protect, you need to respond with evidence directly to the card network, through Shopify's admin, within the response window (often as short as 7–10 days depending on the card network).

The evidence that matters most by dispute type:

-   **Item not received:** Tracking with carrier scan, delivery confirmation, any communication with the customer about the shipment
-   **Not as described:** Product photos, your published description, any pre-sale messages from the customer, photos of the item you shipped
-   **Unauthorized transaction:** IP address match, billing/shipping address match, CVV and AVS results, prior purchase history with the same card
-   **Credit not processed:** Proof that a refund was already issued and the amount posted to the card

For a full walkthrough on building your response package, the guide on [how to win a chargeback on Shopify](https://app.remora.cx/articles/how-to-win-a-chargeback-shopify-response-guide) covers each step in order.

## A real example: Linen & Loom gets a chargeback email

Say you run Linen & Loom, a small home-goods store. A customer emails saying their bank reversed the charge and they want to know what happens next. Meanwhile, the dispute has already landed in your Shopify admin.

The email they sent might read like this:

> *"Hi, I disputed a charge with my bank because I never got my order. The bank reversed it. I still want the items though. What do I do?"*

Here is how Linen & Loom could reply:

> **Subject: Re: Your Linen & Loom order #4821**
> 
> Hi Sarah,
> 
> Thank you for reaching out. I can see your order #4821 for the linen duvet set, placed on December 3.
> 
> Shopify Protect does not cover non-delivery disputes, so we will respond to the dispute through Shopify with the shipment records.
> 
> I do want to make sure you get what you ordered. Our tracking shows the package was handed to USPS on December 5 (tracking: 9400111899223397846000). If it has not arrived, please let me know and I will open a trace with the carrier right away.
> 
> Warm regards,  
> The Linen & Loom Team

Notice what the reply does: it confirms the specific order, cites the tracking number, and gives the customer a clear next step, without making promises about the dispute outcome or refunding twice.

## How Remora handles chargeback emails for small stores

When you run a small store and answer email yourself, a chargeback notification is the worst thing to find in your inbox on a busy morning. It is urgent, the response window is short, and getting the reply wrong costs money.

[Remora](https://apps.shopify.com/remora) treats chargeback emails and legal threats as urgent by default. They go to the top of the queue with a 1-hour clock and trigger an alert email to the owner, so nothing slips through. Remora never sends an urgent reply automatically; it always waits for your review.

When the email arrives, Remora drafts a reply checked against the actual Shopify order: the order date, fulfillment status, tracking number, and your store policies. For the Linen & Loom example above, that means the draft already has the order number, the carrier, and the tracking number pulled in. The owner reads one card, edits if needed, and taps send. If the situation calls for a refund or cancellation, those actions run from the same card, with an Undo step and owner confirmation required before any money moves.

When no policy in the store covers the edge case, Remora asks the owner first and saves that answer for next time. That is useful for chargeback situations that do not fit a tidy script.

Remora is available on the Shopify App Store with a free plan (50 AI draft replies per month, as of December 2026).
