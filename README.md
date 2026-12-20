<p align="center">
  <img src="assets/banner.svg" alt="Awesome Embedded Finance UI Components — White-Label Banking UIs, Drop-In Widgets & Self-Hosted Fintech Component Libraries" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Embedded-Finance-UI-Components/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Embedded-Finance-UI-Components?style=flat-square&logo=github" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Embedded-Finance-UI-Components/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Embedded-Finance-UI-Components?style=flat-square&logo=github" alt="GitHub forks"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🏦 Awesome Embedded Finance UI Components

**Curated List of Embedded Finance UI Components, White-Label Banking UIs, Drop-In Payment Widgets & Self-Hosted Fintech Component Libraries**  
*Last updated: March 2026*

This repository tracks notable **SaaS platforms** and **open-source GitHub projects** for **Embedded Finance UI Components**. Whether you are building embedded banking, payments, card issuing, or account-linking experiences, this guide helps fintech engineers and product teams compare managed drop-in UIs (Stripe Embedded Components, Plaid Link, Unit White-Label UI) against self-hosted open-source fintech component libraries (Hyperswitch, Bank UI Kit, Flowlet, Capital UI Kit).

**Why open-source?** Open-source embedded finance frontends give builders full data sovereignty, eliminate per-viewer or per-account UI fees, and provide complete control over UX, accessibility, and theming.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [💻 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **embedded finance market** is estimated at **$116.7 billion to $189.2 billion in 2026** (up from ~$100B–$149B in 2025), growing at a **16%–30% CAGR** as vertical SaaS platforms, marketplaces, and non-financial apps integrate banking, payments, and lending directly into their user flows. The sector is **moderately fragmented** rather than winner-take-all: while major infrastructure leaders like Stripe, Plaid, Adyen, and Marqeta command significant share in core payments and connectivity, hundreds of specialized BaaS providers, regional sponsor-bank enablers, and open-source UI kits compete across vertical niches.

---

## ☁️ SaaS / Hosted Platforms

| Product | Description | Pricing | Free Tier Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Stripe Embedded Components](https://docs.stripe.com/connect/supported-embedded-components)** | Drop-in Stripe-maintained UI catalog for payments, payouts, onboarding, Capital, Tax, Issuing, and financial accounts with Account Session role scoping and Appearance API. | $0 platform fee (Stripe handles pricing; 2.9% + $0.30/card tx) or $2.00/monthly active account + 0.25% + $0.25/payout (platform handles pricing). | Free forever in test/sandbox mode (unlimited test API calls & connected accounts; $0/mo). | $159B valuation (Feb 2026); ~$6.8B revenue (2025) |
| **[Plaid Link](https://plaid.com/docs/link/)** | Drop-in bank account linking flow for Web, iOS, Android, React Native, and Flutter handling credential validation, MFA, OAuth redirects, and Embedded Link. | $0/mo platform fee (Pay-as-you-go: per-product fees per connected account/request); Growth/Custom annual plans available. | Free Sandbox (unlimited test items); Free Trial Plan ($0/mo) capped at 10 real Production Items. | $8.0B valuation (Feb 2026); $546M ARR (2025) |
| **[Unit White-Label UI](https://unit.co/)** | Drop-in white-label banking web component (`<unit-elements-white-label-app>`) for Banking & BillPay with JSON language overrides, theming, push provisioning, and React Native/iOS SDKs. | Custom enterprise contract (no public price sheet; combines platform fees, per-account/tx fees, and sponsor bank rev-share). | Free forever Sandbox environment (full production replica with unlimited API/simulation testing; production requires KYC/KYB & contract). | $1.2B valuation (Series C); >$100B annual tx volume |

---

## 💻 Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending):*

- **[Hyperswitch](https://github.com/juspay/hyperswitch)** [![GitHub_Stars](https://img.shields.io/github/stars/juspay/hyperswitch?style=social&color=white)](https://github.com/juspay/hyperswitch/stargazers)  
  🚀 **Open-source payment orchestration platform & unified checkout UI (Rust / Web).** Provides modular backend routing and a customizable, embeddable payment sheet / checkout widget that unifies multiple payment processors under a single UI.

- **[stripe-connect-furever-demo](https://github.com/stripe/stripe-connect-furever-demo)** [![GitHub_Stars](https://img.shields.io/github/stars/stripe/stripe-connect-furever-demo?style=social&color=white)](https://github.com/stripe/stripe-connect-furever-demo/stargazers)  
  🐾 **Official open-source Stripe Connect Embedded Components reference app.** Demonstrates embedded onboarding, payouts, payments, and account management UIs in a full-stack marketplace/SaaS template.

- **[Plaid Link Android](https://github.com/plaid/plaid-link-android)** [![GitHub_Stars](https://img.shields.io/github/stars/plaid/plaid-link-android?style=social&color=white)](https://github.com/plaid/plaid-link-android/stargazers)  
  🤖 **Official open-source Android SDK for Plaid Link.** Drop-in module (`com.plaid.link:sdk-core`) handling credential validation, MFA, and OAuth without passing sensitive PII to your server, with Java and Kotlin reference implementations.

- **[stripe-pwa-elements](https://github.com/hideokamoto/stripe-pwa-elements)** [![GitHub_Stars](https://img.shields.io/github/stars/hideokamoto/stripe-pwa-elements?style=social&color=white)](https://github.com/hideokamoto/stripe-pwa-elements/stargazers)  
  🧩 **Framework-agnostic Web Components for Stripe payment UI elements.** Wraps Card, Payment Element, Express Checkout, and Address components so they work natively across React, Vue, Svelte, or plain HTML.

- **[Nivomoney](https://github.com/1mb-dev/nivomoney)** [![GitHub_Stars](https://img.shields.io/github/stars/1mb-dev/nivomoney?style=social&color=white)](https://github.com/1mb-dev/nivomoney/stargazers)  
  🏛️ **Open-source neobank & embedded finance blueprint.** Features Go microservices, a Postgres double-entry ledger, and a React frontend dashboard for accounts, transfers, and transaction history.

- **[solid-plaid-link](https://github.com/dsnchz/solid-plaid-link)** [![GitHub_Stars](https://img.shields.io/github/stars/dsnchz/solid-plaid-link?style=social&color=white)](https://github.com/dsnchz/solid-plaid-link/stargazers)  
  ⚡ **SolidJS wrapper for Plaid Link with OAuth-safe token caching.** Provides `createPlaidLink` hook and `<PlaidEmbeddedLink />` with automatic `sessionStorage` token caching that survives OAuth redirects.

- **[Flowlet Web Frontend](https://github.com/QuantSingularity/Flowlet)** [![GitHub_Stars](https://img.shields.io/github/stars/QuantSingularity/Flowlet?style=social&color=white)](https://github.com/QuantSingularity/Flowlet/stargazers)  
  ⚛️ **Complete open-source React 19 embedded finance dashboard UI.** Built with TypeScript, Redux Toolkit, Tailwind CSS v4, and Shadcn/Radix UI primitives—covering wallet, cards, transactions, analytics, compliance (GDPR/PCI), and demo mode.

- **[Bank UI Kit](https://github.com/sayed3li97/bank-ui-kit)** [![GitHub_Stars](https://img.shields.io/github/stars/sayed3li97/bank-ui-kit?style=social&color=white)](https://github.com/sayed3li97/bank-ui-kit/stargazers)  
  📱 **173 themeable Flutter components across 23 banking modules.** Backend-agnostic, WCAG 2.1 AA tested, RTL + Arabic-Indic numerals first-class, with 4 built-in themes (Studio, Voltage, Bloom, Heritage) and the Meridian reference app.

- **[Capital UI Kit](https://www.npmjs.com/package/capital-ui-kit)** *(npm package)*  
  📦 **MIT-licensed financial widgets with Zod schemas and JSON layouts.** Includes `PaymentTimeline`, `SavingsGoalTracker`, `PrivacyBadge`, `StatusBadge`, `OmniInput`, `HoldToConfirmButton`, and `FinancialCalculator` with zero-specificity CSS.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add or update entries in `README.md` (follow the existing table/list format).
3. Include: name, link, 1–2 sentence description, and whether it is SaaS or open-source.
4. Submit a Pull Request with a short explanation.

---

## 📈 Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Embedded-Finance-UI-Components&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Embedded-Finance-UI-Components&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Embedded Finance UI Components**! 🙏  
If you found this curated list helpful:
- ⭐ **Star** this repository
- 🍴 **Fork** it to customize for your team
- 📢 **Share** it with fellow fintech builders and frontend engineers
- ☕ **Buy me a coffee** / sponsor my work on the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Embedded finance UI components handle sensitive financial data and user credentials; enforce PCI DSS compliance where card data is involved, and ensure components inherit your platform's authentication and authorization model.
- **Managed UI vs. Component Library vs. Reference App:** Stripe Embedded Components, Plaid Link, and Unit White-Label UI are managed UIs tied to their respective platforms; Bank UI Kit and Capital UI Kit are composable component libraries; Flowlet and Nivomoney are full-stack/frontend reference applications.

---

**Made for fintech developers, frontend engineers, and organizations building embedded finance interfaces.**
