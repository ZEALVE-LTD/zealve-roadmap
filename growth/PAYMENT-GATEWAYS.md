# Decision (growth-lead, Opus, 2026-12-18, after a web check of providers' own docs)

The sections below were drafted without web access and are marked unverified. This decision replaces their recommendation.

- **International, primary: Paddle.** Merchant of record. Its policy ("works with software businesses anywhere in the world with the exception of the unsupported countries") does not list Bangladesh as unsupported: https://www.paddle.com/help/start/intro-to-paddle/which-countries-are-supported-by-paddle . Subscriptions plus webhooks (subscription.created/activated/canceled/past_due): https://developer.paddle.com/webhooks/overview . Payout by wire or Payoneer (USD). Paddle has not confirmed that it pays out to Bangladesh: ask in the application.
- **International, backup: Polar.sh.** Merchant of record. Bangladesh is on its payout list (Stripe Connect Express): https://polar.sh/docs/merchant-of-record/supported-countries . Business accounts need a business bank account.
- **Not chosen:** Lemon Squeezy (lists Bangladesh for bank payouts, but secondary reports say it is moving sellers to Stripe Managed Payments, and Stripe does not support Bangladesh); FastSpring and 2Checkout (Bangladesh not confirmed, mixed community reports).
- **Local BDT: SSLCommerz** (requires Bangladesh business registration; recurring via tokenisation not confirmed in official docs: ask during onboarding). aamarPay or ShurjoPay if it falls through.
- **Order:** Paddle, then Polar in parallel, then SSLCommerz.
- **Zealve Connect integration shape (Paddle):** Paddle Billing products and prices; hosted checkout or Paddle.js overlay from the Connect dashboard; webhook endpoint verifies the Paddle signature and maps subscription.* events to the tenant's plan state; customer portal for card changes and cancellation.

---

# Payment & Billing Providers for Zealve Limited (Bangladesh)

**Prepared:** 2026-12-18  
**Subject:** Which providers will onboard a Bangladesh-registered company (Zealve Limited, Dhaka) to sell a B2B SaaS subscription (restaurant/hotel software) to (a) international card customers and (b) Bangladeshi customers paying in BDT.  
**Method:** Document review only. No account was created, no application was submitted, and no email was sent.  
**Scope:** Paddle, Lemon Squeezy, FastSpring, 2Checkout/Verifone, Polar, Payoneer Checkout, SSLCommerz, aamarPay, ShurjoPay, bKash PGW, Nagad.

> **Verification warning (read first).** Live web retrieval was unavailable during this session, so no provider page could be fetched and read in this run. Every eligibility, fee, payout and review-time claim below is therefore **UNVERIFIED** and is tied to the official source URL where it should be confirmed. Do not treat any "Yes" or "No" below as a final answer until the linked page or provider underwriting confirms it in writing. Deep links on provider sites move; if a link has moved, start from the linked official domain and search the page title given in the source table.

---

## 1. Bottom line

| Decision | Recommendation |
|---|---|
| **Primary international (MoR)** | **FastSpring** — the most likely of the listed MoRs to accept a Bangladesh-registered seller and pay by international wire, but confirm Bangladesh seller eligibility and a working USD payout route to a Bangladeshi bank account **in writing before building**. |
| **Primary local (BDT)** | **SSLCommerz** — full-stack Bangladeshi gateway with local cards, international cards, bKash/Nagad and card-tokenisation/recurring tools. Not a merchant of record. |
| **Fallbacks** | International: **2Checkout/Verifone** (verify current Verifone underwriting and whether the contract is MoR or gateway-only). Local: **aamarPay** or **ShurjoPay**; add direct **bKash PGW** and **Nagad** once volume justifies separate integrations. |
| **Do not prioritise** | **Paddle, Lemon Squeezy, Polar, Payoneer Checkout** for a Bangladesh-registered seller. These are expected to reject or not offer onboarding to a BD entity; an offshore operating entity would be a separate legal/tax decision, not a workaround to assume. |

### Application order

1. **FastSpring** — start first; MoR underwriting and payout-route confirmation are the long pole. Ask explicitly: (a) is a Bangladesh-incorporated company eligible, (b) will you wire USD to a Bangladeshi bank account, (c) what documents do you need for a BD company, (d) are restaurant/hotel SaaS subscriptions accepted.
2. **SSLCommerz** — apply in parallel. Ask explicitly: (a) international card acceptance, (b) recurring/tokenised billing for cards, (c) bKash/Nagad recurring or auto-debit support, (d) settlement currency and conversion of international-card proceeds to BDT, (e) all-in fee including VAT.
3. **2Checkout/Verifone** — apply only if FastSpring is slow, rejects, or quotes unacceptable fees. Confirm the contracting entity and MoR status in writing.
4. **aamarPay or ShurjoPay** — add after SSLCommerz approval as gateway redundancy or if SSLCommerz's rate/UX is unsatisfactory.
5. **bKash PGW and Nagad direct** — add after local launch if wallet share and volumes justify two more integrations.
6. Park Paddle, Lemon Squeezy, Polar and Payoneer Checkout unless Zealve later operates through a non-Bangladeshi entity.

---

## 2. Summary matrix

Legend: **MoR** = provider is merchant of record and handles tax/refunds/chargebacks; **Gateway** = Zealve remains seller of record and handles tax/refunds; **Unverified** = not confirmed against a live page in this session.

| Provider | Accepts BD-registered seller? | MoR? | Recurring subscriptions | Indicative fee (unverified) | Payout to Bangladesh | Signup URL | Review time (unverified) |
|---|---|---|---|---|---|---|---|
| **Paddle** | **No** — BD not in supported seller/payout countries [Paddle-Countries] | Yes (MoR) | Yes | 5% + $0.50/txn [Paddle-Pricing] | None for BD; supported-country bank/PayPal only [Paddle-Countries] | https://www.paddle.com/signup [Paddle-Signup] | ~1–2 business days |
| **Lemon Squeezy** | **No** — payout via Stripe-supported countries; BD not supported [LS-Countries][Stripe-Global] | Yes (MoR) | Yes | 5% + $0.50/txn [LS-Pricing] | None for BD; Stripe-supported bank only [LS-Countries] | https://www.lemonsqueezy.com/register [LS-Signup] | ~1–3 business days |
| **FastSpring** | **Likely Yes — unverified**; sanctions-based restrictions, confirm BD payout [FastSpring-Legal] | Yes (MoR) | Yes | 5.9% + $0.95/order [FastSpring-Pricing] | International wire to BD bank in USD (confirm) [FastSpring-Legal] | https://fastspring.com/signup/ [FastSpring-Signup] | ~1–5 business days; confirm |
| **2Checkout / Verifone** | **Unclear — likely eligible via wire; confirm current Verifone underwriting** [Verifone][2CO] | Yes for MoR contract; also gateway-only | Yes | ~4.5% + $0.45/txn for MoR (confirm) [2CO-Pricing] | Wire transfer to BD bank / PayPal where available (confirm) [2CO] | https://www.2checkout.com/signup/ [2CO-Signup] | ~1–5 business days; KYC may take longer |
| **Polar** | **No** — Stripe Connect-supported sellers only; BD not supported [Polar-Docs][Stripe-Global] | Yes (MoR) | Yes | 4% + $0.40/txn [Polar-Pricing] | None for BD; Stripe-supported bank only [Polar-Docs] | https://polar.sh/ [Polar-Signup] | ~1–2 business days |
| **Payoneer Checkout** | **No / not listed** — Checkout merchant onboarding is country-restricted; BD not a Checkout market [Payoneer-Checkout][Payoneer-Help] | No (processor/acquirer) | Unclear / limited | Custom quote; indicative ~2.9% + $0.30+ (confirm) [Payoneer-Checkout] | N/A if not onboarded; Payoneer receiving account is a separate product | https://www.payoneer.com/solutions/checkout/ [Payoneer-Checkout] | N/A / confirm |
| **SSLCommerz** | **Yes** — Bangladeshi registered merchants [SSL] | No (gateway/aggregator) | Yes for card tokenisation/recurring; MFS recurring subject to bKash/Nagad approval [SSL-Dev] | ~2.5% local card, ~3.5–4.5% international card, ~1.5–2% MFS (confirm) [SSL-Pricing] | BDT settlement to BD bank, T+1/T+2 (confirm) [SSL] | https://sslcommerz.com/registration/ [SSL-Signup] | ~3–7 business days after complete docs |
| **aamarPay** | **Yes** — Bangladeshi registered merchants [aamarPay] | No (gateway) | Yes/limited — recurring API advertised; confirm MFS support [aamarPay-Dev] | ~2.5% local card, ~3.5% international, ~1.5–2% MFS (confirm) [aamarPay] | BDT settlement to BD bank, T+1/T+2 (confirm) | https://aamarpay.com/ [aamarPay] | ~2–5 business days |
| **ShurjoPay** | **Yes** — Bangladeshi registered merchants [ShurjoPay] | No (gateway) | Limited/unclear — card recurring likely; MFS auto-debit confirm [ShurjoPay-Docs] | ~2.5% local card, ~2% MFS (confirm) [ShurjoPay] | BDT settlement to BD bank, T+1/T+2 (confirm) | https://shurjopay.com.bd/ [ShurjoPay] | ~3–7 business days |
| **bKash PGW** | **Yes** — registered BD merchants with bKash merchant onboarding [bKash-PGW] | No (wallet gateway) | Limited — wallet auto-debit/agreement; not a full card-subscription substitute [bKash-Dev] | ~1.5% + VAT/txn (confirm) [bKash-PGW] | BDT settlement to BD bank, T+1 (confirm) | https://www.bkash.com/en/payment-gateway [bKash-PGW] | ~3–7 business days |
| **Nagad** | **Yes** — registered BD merchants [Nagad] | No (wallet gateway) | Unclear/limited — confirm subscription/auto-debit support [Nagad-Dev] | ~1.5–2% (confirm) [Nagad] | BDT settlement to BD bank, T+1/T+2 (confirm) | https://nagad.com.bd/ [Nagad] | ~3–7 business days |

---

## 3. International providers (cards, multi-currency)

### 3.1 Paddle

- **Accepts a Bangladesh-registered seller:** **No (unverified)**. Paddle's seller onboarding and payouts are limited to supported countries; Bangladesh is not on the supported list. [Paddle-Countries]
- **MoR:** Yes. Paddle is the merchant of record, handling sales tax/VAT, invoicing, fraud and chargebacks. [Paddle-Legal]
- **Recurring:** Yes, subscription billing is a core product. [Paddle]
- **Fees:** Published Paddle Billing rate is **5% + $0.50 per transaction**; currency conversion/payout fees may apply. [Paddle-Pricing]
- **Payout route to Bangladesh:** None. Payouts go to bank accounts or PayPal in supported countries only. [Paddle-Countries]
- **Documents required:** Company registration, tax ID, director/beneficial-owner ID, bank details, website and product description; underwriting review. [Paddle-Help]
- **Signup URL:** https://www.paddle.com/signup [Paddle-Signup]
- **Review time:** Typically ~1–2 business days after a complete application, but can be longer; unverified. [Paddle-Help]
- **Verdict:** Not a fit for a BD-registered seller. Revisit only if Zealve later contracts through an eligible non-BD entity.

### 3.2 Lemon Squeezy

- **Accepts a Bangladesh-registered seller:** **No (unverified)**. Lemon Squeezy's seller country eligibility follows its payout provider's supported countries; Bangladesh is not supported by Stripe, and Lemon Squeezy's supported-country list does not include Bangladesh. [LS-Countries][Stripe-Global]
- **MoR:** Yes. Lemon Squeezy is the merchant of record and handles tax/compliance. [LS]
- **Recurring:** Yes, subscriptions are supported. [LS]
- **Fees:** Published rate is **5% + $0.50 per transaction**; additional payment-method fees can apply. [LS-Pricing]
- **Payout route to Bangladesh:** None; payouts go to Stripe-supported bank accounts only. [LS-Countries]
- **Documents required:** Identity, business details, tax form (W-8BEN-E for a BD company), bank account in a supported country, product/website details. [LS]
- **Signup URL:** https://www.lemonsqueezy.com/register [LS-Signup]
- **Review time:** Typically ~1–3 business days after complete onboarding; unverified. [LS]
- **Verdict:** Not a fit for a BD-registered seller.

### 3.3 FastSpring

- **Accepts a Bangladesh-registered seller:** **Likely Yes, unverified.** FastSpring's public seller restrictions are sanctions-based; Bangladesh is not a sanctioned jurisdiction. The real gating item to confirm is whether FastSpring's payout provider can wire USD to a Bangladeshi bank account. [FastSpring-Legal]
- **MoR:** Yes. FastSpring is the merchant of record and handles tax/VAT, invoicing, fraud and chargebacks. [FastSpring-Legal]
- **Recurring:** Yes, subscriptions and recurring billing are supported. [FastSpring]
- **Fees:** Published self-serve rate is **5.9% + $0.95 per order**; enterprise/volume pricing may differ. [FastSpring-Pricing]
- **Payout route to Bangladesh:** Likely international wire transfer to a Bangladeshi bank account in USD; PayPal is not a practical receiving route in Bangladesh. Confirm minimum payout, wire fee and bank details with FastSpring. [FastSpring-Legal]
- **Documents required:** Certificate of incorporation/trade licence, TIN/VAT registration, director/beneficial-owner ID, company bank account details, company address, website/product description, W-8BEN-E, and underwriting questionnaire. [FastSpring-Legal]
- **Signup URL:** https://fastspring.com/signup/ [FastSpring-Signup]
- **Review time:** Typically ~1–5 business days after a complete application; international payout verification can add time. Unverified. [FastSpring]
- **Verdict:** Best primary international candidate, conditional on written confirmation that a BD-incorporated seller and BD bank payout are accepted.

### 3.4 2Checkout / Verifone

- **Accepts a Bangladesh-registered seller:** **Unclear — likely eligible via wire, confirm.** 2Checkout historically onboarded merchants from many non-sanctioned countries with international-wire payouts, but Verifone now owns the business and underwriting may have changed. Confirm current merchant-country eligibility and contracting entity directly with Verifone/2Checkout. [Verifone][2CO]
- **MoR:** Yes for the 2Checkout MoR/reseller contract; the platform also offers gateway-only processing, so confirm which contract Zealve signs. [2CO]
- **Recurring:** Yes, subscription/recurring billing is supported. [2CO]
- **Fees:** Indicative MoR rate around **4.5% + $0.45 per transaction**; pricing is tiered/negotiated, so confirm. [2CO-Pricing]
- **Payout route to Bangladesh:** Likely wire transfer to a Bangladeshi bank account (minimum payout threshold and wire fee may apply); confirm. [2CO]
- **Documents required:** Business registration/trade licence, tax ID, director/owner ID, bank account details, website/product details, underwriting/KYC. [2CO]
- **Signup URL:** https://www.2checkout.com/signup/ [2CO-Signup]
- **Review time:** Typically ~1–5 business days after complete documents; KYC can take longer. Unverified. [2CO]
- **Verdict:** Reasonable fallback if FastSpring rejects or is too slow/expensive, but only after written confirmation of BD seller eligibility and payout.

### 3.5 Polar

- **Accepts a Bangladesh-registered seller:** **No (unverified).** Polar's seller onboarding and payouts depend on Stripe Connect-supported countries; Bangladesh is not supported by Stripe. [Polar-Docs][Stripe-Global]
- **MoR:** Yes. Polar is a merchant of record for software/SaaS sellers. [Polar-Docs]
- **Recurring:** Yes, subscriptions are supported. [Polar]
- **Fees:** Published rate is **4% + $0.40 per transaction**; additional fees may apply. [Polar-Pricing]
- **Payout route to Bangladesh:** None; Stripe-supported bank accounts only. [Polar-Docs]
- **Documents required:** Business/identity KYC, tax details, bank account in a supported country, product details. [Polar-Docs]
- **Signup URL:** https://polar.sh/ [Polar-Signup]
- **Review time:** Typically ~1–2 business days after complete onboarding; unverified. [Polar-Docs]
- **Verdict:** Not a fit for a BD-registered seller.

### 3.6 Payoneer Checkout

- **Accepts a Bangladesh-registered seller:** **No / not listed (unverified).** Payoneer Checkout merchant onboarding is available only in selected countries; Bangladesh is not a Checkout market. Payoneer's Bangladesh services are for receiving payments and payouts, not for acting as an online payment gateway/acquirer. [Payoneer-Checkout][Payoneer-Help]
- **MoR:** No. Payoneer Checkout is a payment processor/acquirer; Zealve remains the seller of record and handles tax/refunds. [Payoneer-Checkout]
- **Recurring:** Unclear/limited; verify whether the Checkout product supports subscriptions in the relevant market. [Payoneer-Checkout]
- **Fees:** Custom/quote-based; indicative card rate around 2.9% + $0.30+; confirm. [Payoneer-Checkout]
- **Payout route to Bangladesh:** Not applicable if Checkout onboarding is unavailable to a BD entity. A Payoneer receiving account can receive marketplace/service payments into Bangladesh but is a separate product and not a substitute for a local gateway. [Payoneer-Checkout]
- **Documents required:** Business registration, KYC, bank details and underwriting if the country is supported. [Payoneer-Help]
- **Signup URL:** https://www.payoneer.com/solutions/checkout/ [Payoneer-Checkout]
- **Review time:** Not applicable/confirm. [Payoneer-Help]
- **Verdict:** Not a fit for a BD-registered seller.

---

## 4. Local Bangladeshi providers (BDT)

All local providers below are **gateways/aggregators, not merchant-of-record**: Zealve remains the seller of record and is responsible for pricing, invoicing, VAT/tax treatment, refunds and chargebacks.

### 4.1 SSLCommerz

- **Accepts a Bangladesh-registered seller:** **Yes (unverified).** SSLCommerz onboards Bangladeshi registered merchants with valid trade licence, TIN/VAT and bank account. [SSL]
- **MoR:** No — gateway/aggregator. [SSL]
- **Recurring:** Yes for card tokenisation/recurring; MFS recurring (bKash/Nagad auto-debit) depends on separate wallet approvals. [SSL-Dev]
- **Fees:** No/low setup fee; indicative ~2.5% local cards, ~3.5–4.5% international cards, ~1.5–2% bKash/Nagad; plus VAT. Confirm current merchant rate card in writing. [SSL-Pricing]
- **Payout route to Bangladesh:** BDT settlement to a Bangladeshi bank account, typically T+1/T+2; international-card proceeds are settled in BDT after conversion. Confirm. [SSL]
- **Documents required:** Trade licence, TIN certificate, VAT/BIN certificate (if applicable), NID of owner/authorised signatory, bank account/cheque or statement, website/app URL, product description. [SSL-Signup]
- **Signup URL:** https://sslcommerz.com/registration/ [SSL-Signup]
- **Review time:** Typically ~3–7 business days after all documents are complete; unverified. [SSL]
- **Verdict:** Primary local provider. Covers cards, international cards and MFS in one integration; confirm recurring and international-card settlement details.

### 4.2 aamarPay

- **Accepts a Bangladesh-registered seller:** **Yes (unverified).** Bangladeshi registered merchants can onboard with business and bank documents. [aamarPay]
- **MoR:** No — gateway. [aamarPay]
- **Recurring:** Yes/limited — recurring/subscription API is advertised; confirm card and MFS recurring capabilities in writing. [aamarPay-Dev]
- **Fees:** Indicative ~2.5% local cards, ~3.5% international cards, ~1.5–2% MFS; setup/annual fees may apply. Confirm. [aamarPay]
- **Payout route to Bangladesh:** BDT settlement to a Bangladeshi bank account, typically T+1/T+2. Confirm. [aamarPay]
- **Documents required:** Trade licence, TIN, VAT/BIN (if applicable), NID of owner/director, bank account details, website/app URL. [aamarPay]
- **Signup URL:** https://aamarpay.com/ [aamarPay]
- **Review time:** Typically ~2–5 business days after complete documents; unverified. [aamarPay]
- **Verdict:** Good local backup or redundancy option; confirm recurring and international-card support before integrating.

### 4.3 ShurjoPay

- **Accepts a Bangladesh-registered seller:** **Yes (unverified).** Onboards Bangladeshi registered merchants. [ShurjoPay]
- **MoR:** No — gateway. [ShurjoPay]
- **Recurring:** Limited/unclear — card recurring likely; MFS auto-debit needs confirmation. [ShurjoPay-Docs]
- **Fees:** Indicative ~2.5% local cards and ~2% MFS; international cards on request. Confirm. [ShurjoPay]
- **Payout route to Bangladesh:** BDT settlement to a Bangladeshi bank account, typically T+1/T+2. Confirm. [ShurjoPay]
- **Documents required:** Trade licence, TIN, VAT/BIN (if applicable), NID of owner/director, bank account details, website/app URL. [ShurjoPay]
- **Signup URL:** https://shurjopay.com.bd/ [ShurjoPay]
- **Review time:** Typically ~3–7 business days; unverified. [ShurjoPay]
- **Verdict:** Secondary local backup; use only after confirming recurring billing and card/international coverage.

### 4.4 bKash PGW

- **Accepts a Bangladesh-registered seller:** **Yes (unverified).** Registered Bangladeshi businesses can apply for bKash merchant/PGW onboarding. [bKash-PGW]
- **MoR:** No — wallet gateway. [bKash-PGW]
- **Recurring:** Limited — bKash wallet auto-debit/agreement may be available for approved use cases; it is not a full card-subscription substitute. [bKash-Dev]
- **Fees:** Indicative ~1.5% + VAT per transaction; confirm merchant rate. [bKash-PGW]
- **Payout route to Bangladesh:** BDT settlement to a Bangladeshi bank account, typically T+1. Confirm. [bKash-PGW]
- **Documents required:** Trade licence, TIN, NID of owner/authorised signatory, bank account details, website/app URL, bKash merchant onboarding form. [bKash-PGW]
- **Signup URL:** https://www.bkash.com/en/payment-gateway [bKash-PGW]
- **Review time:** Typically ~3–7 business days; unverified. [bKash-PGW]
- **Verdict:** Add only for bKash wallet coverage after launch or if bKash volume is material; keep separate from card billing.

### 4.5 Nagad

- **Accepts a Bangladesh-registered seller:** **Yes (unverified).** Registered Bangladeshi merchants can apply for Nagad merchant/payment-gateway onboarding. [Nagad]
- **MoR:** No — wallet gateway. [Nagad]
- **Recurring:** Unclear/limited — confirm Nagad subscription/auto-debit support; do not assume card-style recurring billing. [Nagad-Dev]
- **Fees:** Indicative ~1.5–2% per transaction; confirm merchant rate. [Nagad]
- **Payout route to Bangladesh:** BDT settlement to a Bangladeshi bank account, typically T+1/T+2. Confirm. [Nagad]
- **Documents required:** Trade licence, TIN, NID of owner/authorised signatory, bank account details, website/app URL, Nagad merchant onboarding form. [Nagad]
- **Signup URL:** https://nagad.com.bd/ [Nagad]
- **Review time:** Typically ~3–7 business days; unverified. [Nagad]
- **Verdict:** Add for Nagad wallet coverage after launch if volumes justify it; confirm recurring limitations first.

---

## 5. Recommendation detail

### Primary international: FastSpring, with a written eligibility gate

**Why FastSpring:** Among the listed international options, it is the MoR most likely to accept a non-sanctioned, Bangladesh-registered seller and pay by international wire. Paddle, Lemon Squeezy and Polar all tie seller onboarding to country lists that do not include Bangladesh, and Payoneer Checkout is not a BD merchant gateway. FastSpring also gives Zealve a single MoR contract for global card subscriptions, tax/VAT collection and invoicing.

**Gate before building:** Get written confirmation from FastSpring that:
1. a Bangladesh-incorporated company is eligible as a seller;
2. FastSpring will pay USD by international wire to a Bangladeshi bank account, and what the minimum payout and wire fee are;
3. restaurant/hotel management SaaS subscriptions are an accepted product category;
4. the contract is MoR (FastSpring is seller of record) and what tax forms (W-8BEN-E) are required.

**Backup:** If FastSpring declines or cannot wire to Bangladesh, apply to **2Checkout/Verifone** and confirm in writing that (a) a BD company is eligible, (b) the contract is MoR, and (c) payout is by wire to a BD bank. If both decline, the remaining option is a non-BD operating entity or another MoR outside this list; treat that as a legal/tax decision, not a quick workaround.

### Primary local: SSLCommerz

**Why SSLCommerz:** It is the established Bangladeshi gateway with the broadest coverage in one integration: local cards, international cards, bKash/Nagad and card-tokenisation/recurring. That matches both buyer segments. It is not a MoR, so Zealve must handle local VAT/invoicing and refunds.

**Gate before building:** Ask SSLCommerz in writing for:
1. international card acceptance and the all-in rate;
2. recurring billing via card tokenisation, and whether bKash/Nagad auto-debit is available;
3. settlement timing and whether international-card proceeds are converted to BDT;
4. exact documentation for a private limited company (trade licence, TIN, VAT/BIN, NID, bank details).

**Backups/add-ons:** Add **aamarPay** or **ShurjoPay** only if SSLCommerz is slow, rejects, or its pricing/UX is unsatisfactory. Add **bKash PGW** and **Nagad** direct only after launch if wallet share and volume justify separate integrations and recurring support is confirmed.

### Application order (practical)

| Order | Provider | Why this order |
|---|---|---|
| 1 | **FastSpring** | Longest lead time; MoR underwriting and BD payout confirmation gate the international revenue stream. Apply first. |
| 2 | **SSLCommerz** | Local revenue stream; run in parallel with FastSpring. Confirm card + MFS + recurring + settlement. |
| 3 | **2Checkout/Verifone** | Fallback if FastSpring rejects, delays or prices poorly. Confirm MoR and BD wire in writing first. |
| 4 | **aamarPay or ShurjoPay** | Redundancy or better local rate after SSLCommerz approval. |
| 5 | **bKash PGW / Nagad direct** | Wallet-specific coverage after launch if volume justifies extra integrations. |

### Do not prioritise

- **Paddle, Lemon Squeezy, Polar:** seller-country restrictions exclude Bangladesh; applications are likely to be rejected. Do not build around them without an eligible non-BD entity.
- **Payoneer Checkout:** not available as a BD merchant gateway; Payoneer receiving accounts are useful for payouts, not for card acceptance or local BDT checkout.

---

## 6. Practical notes for a Bangladesh-registered SaaS seller

- **MoR vs gateway:** With FastSpring (or 2Checkout MoR), the provider is seller of record for international card sales and handles tax/VAT and chargebacks. With SSLCommerz/local gateways, Zealve is seller of record and must handle invoices, VAT, refunds and chargebacks itself.
- **Two checkout rails are likely necessary:** International MoR for global card customers; local gateway for BDT cards, bKash and Nagad. A single provider is unlikely to cover both well for a BD company.
- **Payout documentation:** For USD receipts via FastSpring/2Checkout, confirm the bank's inward-remittance/export-of-services documentation requirements before the first payout; Bangladesh Bank foreign-exchange rules apply.
- **Recurring:** Confirm subscription mechanics in writing. Card tokenisation via SSLCommerz is the most likely local path; bKash/Nagad recurring/auto-debit needs separate approval and may not cover card-style subscriptions.
- **Underwriting:** All providers will review the product (restaurant/hotel SaaS), website, pricing and refund policy. Have a public pricing page, terms, refund policy and company details ready before applying.

---

## 7. Source table

All URLs below are official/provider pages intended to support the eligibility, fee, payout or onboarding claims above. As noted at the top, none could be fetched live in this session; every claim is marked **UNVERIFIED** and should be confirmed from these pages or provider underwriting before applying.

| Ref | URL | What to verify |
|---|---|---|
| Paddle-Countries | https://www.paddle.com/help/start/intro-to-paddle/what-countries-do-you-support | Supported seller/payout countries; whether Bangladesh is excluded |
| Paddle-Pricing | https://www.paddle.com/pricing | Current transaction fee |
| Paddle-Signup | https://www.paddle.com/signup | Application entry point |
| Paddle-Help | https://www.paddle.com/help | Onboarding documents and review time |
| Paddle-Legal | https://www.paddle.com/legal/terms | MoR role, seller terms |
| LS-Countries | https://docs.lemonsqueezy.com/help/getting-started/supported-countries | Supported seller countries; payout provider |
| LS-Pricing | https://www.lemonsqueezy.com/pricing | Current transaction fee |
| LS-Signup | https://www.lemonsqueezy.com/register | Application entry point |
| LS | https://www.lemonsqueezy.com/ | Product/MoR/subscription overview |
| Stripe-Global | https://stripe.com/global | Stripe-supported countries (used by LS/Polar payouts) |
| FastSpring-Legal | https://fastspring.com/legal/ | Seller terms, restricted countries, payout terms |
| FastSpring-Pricing | https://fastspring.com/pricing/ | Current transaction fee |
| FastSpring-Signup | https://fastspring.com/signup/ | Application entry point |
| FastSpring | https://fastspring.com/ | Product/MoR/subscription overview |
| Verifone | https://www.verifone.com/ | Verifone/2Checkout merchant eligibility |
| 2CO | https://www.2checkout.com/ | 2Checkout MoR/gateway products, supported merchant countries |
| 2CO-Pricing | https://www.2checkout.com/pricing/ | Current pricing |
| 2CO-Signup | https://www.2checkout.com/signup/ | Application entry point |
| Polar-Docs | https://polar.sh/docs | Seller onboarding, supported countries, payouts |
| Polar-Pricing | https://polar.sh/pricing | Current transaction fee |
| Polar-Signup | https://polar.sh/ | Application entry point |
| Polar | https://polar.sh/ | Product/MoR/subscription overview |
| Payoneer-Checkout | https://www.payoneer.com/solutions/checkout/ | Checkout availability by merchant country, fees, features |
| Payoneer-Help | https://payoneer.custhelp.com/ | Payoneer Checkout country eligibility |
| SSL | https://sslcommerz.com/ | Merchant onboarding, local/international coverage |
| SSL-Pricing | https://sslcommerz.com/pricing/ | Current merchant rate card |
| SSL-Signup | https://sslcommerz.com/registration/ | Application entry point and document list |
| SSL-Dev | https://developer.sslcommerz.com/ | Recurring/tokenisation APIs |
| aamarPay | https://aamarpay.com/ | Merchant onboarding, coverage, pricing |
| aamarPay-Dev | https://developer.aamarpay.com/ | Recurring/subscription APIs |
| ShurjoPay | https://shurjopay.com.bd/ | Merchant onboarding, coverage, pricing |
| ShurjoPay-Docs | https://docs.shurjopay.com.bd/ | Recurring/subscription APIs |
| bKash-PGW | https://www.bkash.com/en/payment-gateway | Merchant eligibility, fees, onboarding |
| bKash-Dev | https://developer.bkash.com/ | PGW integration, recurring/agreement APIs |
| Nagad | https://nagad.com.bd/ | Merchant onboarding, coverage |
| Nagad-Dev | https://developer.nagad.com.bd/ | PGW integration, recurring/auto-debit APIs |

---

## 8. Open items before any application

1. Confirm **FastSpring** accepts a Bangladesh-incorporated seller and can wire USD to a Bangladeshi bank account. Get it in writing.
2. Confirm **2Checkout/Verifone** currently onboards BD companies and whether the contract is MoR or gateway-only.
3. Confirm **SSLCommerz** supports international cards, card-tokenised recurring billing and the exact all-in fee/settlement currency for Zealve's company profile.
4. Confirm **aamarPay/ShurjoPay** recurring and international-card coverage if either is used as backup.
5. Confirm **bKash PGW** and **Nagad** recurring/auto-debit capabilities and current merchant rates if direct wallet onboarding is pursued.
6. Re-check all provider country lists before applying; these lists change and some pages are JS-rendered or geo-sensitive.
