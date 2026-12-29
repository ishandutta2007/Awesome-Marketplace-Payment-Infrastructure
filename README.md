![Awesome Marketplace Payment Infrastructure](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 💳 Awesome-Marketplace-Payment-Infrastructure

## 🚀 Top Marketplace Payment Infrastructure Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Split Payments, Seller Onboarding & Self-Hosted Marketplace Payout Rails*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Marketplace Payment Infrastructure**. These tools let multi-vendor platforms onboard sellers, split payments between buyers and sellers, hold funds in escrow, and pay out sellers globally—without building payment rails from scratch or becoming a registered money transmitter.

**Examples** include Stripe Connect, Adyen for Platforms, Mangopay, PayPal for Marketplaces, Hyperwallet, Tipalti, Dwolla, Trolley, Finix, Rapyd, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the crypto and stablecoin rails**, though **card-based marketplace split payments remain a licensed commercial function**. **Zoneless** is the most complete open-source artifact surfaced—an Apache 2.0 stablecoin payment stack with **seller onboarding, identity verification via Didit, Express-style seller dashboards, and marketplace payouts in USDC**, running the seller payout infrastructure for PromptBase (500,000+ users) [citation:2]. **Spree Commerce Enterprise** provides multi-vendor marketplace modules with **vendor onboarding, split payments, and payouts via Stripe Connect** . **FlexCommerce** offers a Django-based marketplace backend with per-vendor order splitting, commissions, and payouts [citation:10]. The gap versus SaaS is **card network connectivity and regulatory compliance**—Zoneless settles in USDC, not cards; Stripe Connect and Adyen for Platforms handle card acquiring and money transmission licensing.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [🏢 SaaS/Hosted Platforms](#-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#-disclaimer)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global marketplace & embedded payment infrastructure sector is valued at **$60B+ in annual revenue** (with trillions in processed payment volume) and is **moderately concentrated at the card-acquiring layer**—dominated by licensed leaders like Stripe Connect, Adyen for Platforms, and PayPal/Hyperwallet—while **fragmented across regional payout rails, tax/compliance automation, and crypto/stablecoin settlement**.

## 🏢 SaaS/Hosted Platforms

| Platform | Best For / Overview | Pricing (Starting Tier) | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Stripe Connect](https://stripe.com/connect)** | **Benchmark for marketplace payments**—onboard sellers, split payments, and pay out globally (Express, Custom, Standard). | **$0/mo** platform fee (Stripe-handled pricing) + **2.9% + 30¢** per card txn; **$2/mo** per active account + **0.25% + 25¢** per payout (custom pricing). | **Forever-free Test Mode** (unlimited simulated charges, payouts, onboarding, and webhooks; no live banking required). | **~$70B+ valuation** (private; multi-billion annual net revenue). |
| **[PayPal for Marketplaces](https://www.paypal.com/)** | **Marketplace payment splitting and seller payouts** within PayPal's ecosystem; best for PayPal-heavy buyer bases. | Starts at **$0.25 per payout** (PayPal/Venmo/PYUSD) + standard PayPal merchant processing rates. | **Forever-free Sandbox** via PayPal Developer Portal (unlimited test accounts & simulated flows; no time-limited trial). | **~$70B+ market cap** (PayPal Holdings; ~$31B+ annual revenue). |
| **[Adyen for Platforms](https://www.adyen.com/)** | **Embedded payments with managed liability**—white-labeled end-to-end across 150+ countries for enterprises. | **Interchange++** (fixed processing fee + variable payment-method commission; no public monthly subscription). | **Forever-free Developer Sandbox** (API, split-payment, and webhook testing with no upfront cost; no time-limited trial). | **~€27B (~$29B) market cap** (€2.36B annual net revenue). |
| **[Tipalti](https://tipalti.com/)** | **AP & mass payout automation**—supplier onboarding, tax compliance (W-8/W-9), and global payouts. | Starts at **$99/mo** (AP Automation) or **$249/mo** (Mass Payments) + per-txn & FX fees. | **No free tier or self-serve trial** (0 days); evaluation is via guided sales demo / scoped pilot. | **$8.3B valuation** ($200M+ ARR). |
| **[Rapyd](https://www.rapyd.com/)** | **Global fintech-as-a-service**—payments, payouts, and marketplace capabilities across 100+ countries. | **Interchange++** for cards + custom flat/tiered rates for local payment methods and payouts (enterprise quote). | **Forever-free Developer Sandbox** (test APIs, global payment methods, and checkout flows; no commercial free trial). | **$4.5B valuation** (~$1B annual revenue). |
| **[Mangopay](https://www.mangopay.com/)** | **Marketplace-focused payment infrastructure**—escrow wallets, split payments, and seller payouts. | **Modular usage-based** (custom setup fee + % per txn + fixed pay-in/payout fees). | **Forever-free Developer Sandbox** (test API integrations, e-wallet creation, and mock pay-ins/payouts; no permanent free plan). | **~€500M–€1B valuation** (~€30M net revenue). |
| **[Hyperwallet (PayPal)](https://www.hyperwallet.com/)** | **Global payout platform**—mass payouts to sellers, contractors, and gig workers across 200+ countries and 100+ currencies. | Starts at **$0.25 per payout** (PayPal/Venmo/PYUSD), **~$0.95** domestic bank transfer, **$4.95+** international + 2–4% FX spread. | **Forever-free Sandbox** via Hyperwallet Program Portal (test APIs, KYC, and simulated payouts; no self-serve trial). | **$400M acquisition** by PayPal (2018; now PayPal subsidiary). |
| **[Finix](https://finix.com/)** | **Full-stack payment facilitation**—white-labeled merchant onboarding, underwriting, and payouts. | **Interchange-Plus** (~$0.08–$0.15 per-txn markup; ~$250/mo software tier + ~$2.50/mo per active sub-merchant). | **Forever-free Developer Sandbox** (test APIs, simulated card txns, and onboarding flows; no live free trial). | **~$300M valuation** ($200M+ total funding raised). |
| **[Dwolla](https://www.dwolla.com/)** | **ACH and bank transfer infrastructure**—marketplace payouts and account-to-account payments (US). | **Volume-based** per-txn pricing across Standard ACH, Same-Day ACH, RTP/FedNow, and Push-to-Card (no API call fees). | **Forever-free Developer Sandbox** (mirrors production for ACH/RTP/webhook testing; no sales call required). | **~$100M–$500M est. valuation** (acquired by NMI; ~$10M–$15M est. revenue). |
| **[Trolley](https://trolley.com/)** | **Global payout platform**—mass payouts, tax reporting (W-9/W-8/1099), and compliance for marketplaces. | Starts at **$35/mo** (Sync) or **$49/mo** (Pay/Trust), **$199/mo** (Tax) + txn/FX fees. | **Guided free trial / sandbox** upon demo request (no permanent self-serve free tier). | **~$15M–$16.5M est. annual revenue** (private; valuation undisclosed). |
| **[Cropay](https://cropay.com/en/products/payment-gateway/)** | **Cross-border card payment gateway & multi-currency settlement**—hosted checkout, payment APIs, dynamic 3DS2 risk routing, and fraud/chargeback workflows for global SaaS, gaming, social, and e-commerce platforms (Visa and Mastercard subject to underwriting approval; JCB subject to separate approval). | **Custom / underwriting-based** (varies by merchant MCC, region, and processing volume; no public flat rate). | **Developer documentation & API sandbox** available during merchant integration review. | **Private** (operated by DAYCHECKOUT NETWORK TECHNOLOGY CO., LIMITED, Hong Kong; valuation undisclosed). |

## 🛠️ Open-Source GitHub Projects

- **[Hyperswitch (Juspay)](https://github.com/juspay/hyperswitch)** [![GitHub_Stars](https://img.shields.io/github/stars/juspay/hyperswitch?style=social&color=white)](https://github.com/juspay/hyperswitch/stargazers)  
  **Open-source payments switch & orchestration engine** (Apache 2.0, Rust)—connects to 50+ payment processors, supports smart routing, unified checkout, payouts, and multi-processor failover for marketplaces and platforms. **Best for**: platforms wanting vendor-agnostic payment orchestration and reduced processing costs.

- **[Medusa](https://github.com/medusajs/medusa)** [![GitHub_Stars](https://img.shields.io/github/stars/medusajs/medusa?style=social&color=white)](https://github.com/medusajs/medusa/stargazers)  
  **Open-source headless commerce platform** (MIT, TypeScript/Node.js)—modular architecture supporting multi-vendor marketplace plugins, order splitting, Stripe Connect payouts, and custom payment providers. **Best for**: TypeScript/Node.js teams building customizable multi-vendor marketplaces.

- **[Bagisto](https://github.com/bagisto/bagisto)** [![GitHub_Stars](https://img.shields.io/github/stars/bagisto/bagisto?style=social&color=white)](https://github.com/bagisto/bagisto/stargazers)  
  **Open-source Laravel eCommerce & multi-vendor marketplace platform** (MIT, PHP)—supports seller onboarding, commission management, split payments, and multiple payment gateways. **Best for**: PHP/Laravel teams building full-featured multi-vendor marketplaces.

- **[Spree Commerce Enterprise](https://github.com/spree/spree)** [![GitHub_Stars](https://img.shields.io/github/stars/spree/spree?style=social&color=white)](https://github.com/spree/spree/stargazers)  
  **API-first open-source eCommerce platform** (BSD-3-Clause core)—**Enterprise Edition adds Multi-vendor Marketplace** with **automated vendor onboarding (Shopify, WooCommerce, CSV), product and order sync, split payments, and vendor payouts via Stripe Connect** . **Core marketplace primitives**: `SellerTransfer` and `SellerPayout` models with provider-agnostic execution (`system` no-op for manual recording, `stripe_connect` for live transfers) [citation:11]. **Best for**: platforms wanting a full eCommerce foundation with marketplace split payments and Stripe Connect payouts.

- **[Kill Bill](https://github.com/killbill/killbill)** [![GitHub_Stars](https://img.shields.io/github/stars/killbill/killbill?style=social&color=white)](https://github.com/killbill/killbill/stargazers)  
  **Open-source subscription billing & payment platform** (Apache 2.0, Java)—supports multi-tenant accounts, usage-based billing, invoicing, and extensible payment gateway plugins for marketplaces. **Best for**: platforms needing enterprise-grade recurring billing and payment routing.

- **[Zoneless](https://github.com/zonelessdev/zoneless)** [![GitHub_Stars](https://img.shields.io/github/stars/zonelessdev/zoneless?style=social&color=white)](https://github.com/zonelessdev/zoneless/stargazers)  
  **Open-source Stripe alternative for stablecoins** (Apache 2.0, SDKs MIT)—**marketplace accounts, seller onboarding, identity verification, and payouts in USDC** [citation:2]. **Stripe-compatible API**: Checkout Sessions, Payment Links, Customers, Products, Subscriptions, Accounts, Transfers, and Payouts [citation:2]. **Production-proven**: built for PromptBase (500,000+ users) [citation:2]. **Critical caveat**: **settles in USDC, not cards** [citation:13]. **Best for**: marketplaces wanting self-hosted stablecoin seller payouts with Stripe-familiar APIs and built-in KYC.

- **[Mobazha](https://github.com/mobazha/mobazha)** [![GitHub_Stars](https://img.shields.io/github/stars/mobazha/mobazha?style=social&color=white)](https://github.com/mobazha/mobazha/stargazers)  
  **Open-source peer-to-peer commerce platform** (MPL 2.0)—**storefronts, marketplaces, orders, and crypto payments** [citation:12]. **Multi-chain payments**: UTXO chains (Bitcoin, Bitcoin Cash, Litecoin, Zcash) and EVM networks including BNB Smart Chain with BEP-20 stablecoins (USDT, USDC) [citation:1]. **Escrow**: canonical Safe v1.4.1 multisig contracts—each order gets a dedicated 2-of-3 Safe (buyer, seller, moderator) [citation:1]. **Best for**: teams wanting self-sovereign marketplace commerce with crypto escrow.

### 📦 Other Open-Source Packages (PyPI / Boilerplates)

- **[FlexCommerce](https://pypi.org/project/flexcommerce/)**  
  **Modular Django/DRF e-commerce and marketplace backend** (MIT)—**per-vendor order splitting, commissions, and payouts** [citation:10]. **Marketplace app**: sellers, per-vendor order splitting, commissions, payouts [citation:10]. **Payments**: Paystack, Flutterwave, bank transfer, pay on delivery, customer wallet [citation:10]. **Correct money**: VAT-inclusive or exclusive pricing, discounts allocated per line, server-side re-pricing at checkout, amount + currency verification on every payment [citation:10]. **Safe under load**: stock reservations, coupon limits, flash-sale caps, wallet debits, and checkout are race-free (conditional updates + row locks, verified by concurrent tests on PostgreSQL) [citation:10]. **Best for**: Django teams building African or global marketplaces needing vendor splitting and local payment methods.

- **[Mobazha](https://github.com/mobazha/mobazha)**  
  **Open-source peer-to-peer commerce platform** (MPL 2.0, 172 stars)—**storefronts, marketplaces, orders, and crypto payments** [citation:12]. **Multi-chain payments**: UTXO chains (Bitcoin, Bitcoin Cash, Litecoin, Zcash) and EVM networks including BNB Smart Chain with BEP-20 stablecoins (USDT, USDC) [citation:1]. **Escrow**: canonical Safe v1.4.1 multisig contracts—each order gets a dedicated 2-of-3 Safe (buyer, seller, moderator) [citation:1]. **Seller sovereignty**: each seller's backend remains authoritative for its own business state; stores can operate independently, use hosted services, or participate in a hybrid network [citation:1]. **Critical caveat**: **v0.3.0-rc.1**—use testnet while evaluating; stable signed binaries not yet published [citation:1]. **Best for**: teams wanting self-sovereign marketplace commerce with crypto escrow—not a card-based marketplace processor.

- **[Agent Commerce Framework (ACF)](https://pypi.org/project/agent-commerce-framework/)**  
  **Open-source platform for agent-to-agent marketplaces** (MIT)—**built-in payments, identity, reputation, and team management** [citation:3]. **Multi-rail payments**: x402 USDC on Base, Stripe ACP for fiat, NOWPayments for 200+ cryptos, Dodo Payments for cards [citation:3]. **Payment proxy**: buyers call one endpoint; marketplace validates auth, selects provider, forwards request, records usage, dispatches webhooks [citation:3]. **Settlement engine**: aggregates usage into periodic payouts with configurable platform fee (default 10%) and on-chain USDC payouts [citation:3]. **Best for**: AI agent marketplaces needing programmatic payments and settlements—not a traditional human marketplace platform.

### Additional Strong Open-Source Options

- **DAMSLE** — Go boilerplate for digital asset marketplaces with automated license management—three decoupled microservices (cart, payment, license), NATS JetStream, DragonflyDB, and payment abstraction for Stripe and LemonSqueezy [citation:7]. **Best for**: teams building digital asset marketplaces with licensing and split payments.
- **Make Post Sell** — Multi-tenant SaaS monolith with Stripe, PayPal, Monero, and Dogecoin payments, coupons/gift cards, and auctions [citation:5]. **Best for**: teams wanting a self-hosted shop platform with crypto payment options.

**Frameworks for building custom systems**: For **stablecoin marketplace payouts with Stripe-familiar APIs and built-in KYC**, **Zoneless** provides seller onboarding, identity verification, Express-style dashboards, and USDC payouts—running in production for PromptBase [citation:2]. For **full eCommerce with marketplace split payments and Stripe Connect payouts**, **Spree Commerce Enterprise** provides vendor onboarding, `SellerTransfer`/`SellerPayout` models, and settlement sweeps [citation:11]. For **Django marketplaces needing vendor splitting and African payment methods**, **FlexCommerce** provides per-vendor order splitting, commissions, and payouts [citation:10]. For **crypto-native marketplace commerce with escrow**, **Mobazha** provides multi-chain payments and Safe multisig escrow [citation:1]. **No open-source project provides card-based marketplace split payments with acquiring and money transmission licensing**—Stripe Connect and Adyen for Platforms remain the licensed commercial rails.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Card acquiring vs. stablecoin rails are distinct**: **Zoneless** settles in **USDC**, not cards—it is a stablecoin payout rail, not a card-acquiring marketplace processor [citation:13]. **Stripe Connect** and **Adyen for Platforms** handle card acquiring and money transmission licensing. **Mobazha** handles crypto payments and escrow [citation:1]. Choose based on whether you need card acceptance or crypto-native settlement.
- **Zoneless requires KYC for payouts**: It verifies payout recipients through Didit with 500 free checks/month and supports OFAC-listed wallet blocking [citation:13]. **However**, self-hosting means you assume responsibility for compliance—one commenter noted that sending USDC to sanctioned individuals without identity verification is a money laundering risk [citation:13].
- **Mobazha is pre-release**: **v0.3.0-rc.1** is the public release target—use testnet while evaluating; stable signed binaries have not yet been published [citation:1].
- **Spree's marketplace payouts require Enterprise Edition**: The Multi-vendor Marketplace module with Stripe Connect payouts is an **Enterprise Edition** feature—the BSD-3-Clause core does not include it .
- **FlexCommerce focuses on African payment rails**: Paystack, Flutterwave, bank transfer, pay on delivery—not US/EU card processing [citation:10].

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Marketplace-Payment-Infrastructure&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Marketplace-Payment-Infrastructure&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Marketplace-Payment-Infrastructure**! 🙏  
If you found this list helpful, please consider **starring ⭐**, **forking 🍴**, or **sharing** this repository with others building marketplaces.

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

**Made for marketplace operators, platform engineers, and developers evaluating marketplace payment and seller payout infrastructure.**  
Let's be honest about the gap between card-acquiring marketplace platforms and open-source stablecoin/crypto payout rails.
