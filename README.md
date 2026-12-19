# Awesome-Embedded-Finance-UI-Components

## Top Embedded Finance UI Components Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on White-Label Banking UIs, Drop-In Widgets & Self-Hosted Fintech Component Libraries*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Embedded Finance UI Components**. These tools help platforms embed banking, payments, and card management interfaces directly into their own products—covering everything from drop-in white-label banking apps and Stripe's Connect components to open-source Flutter and React component libraries that let you own the entire frontend stack.

**Examples** include Stripe Embedded Components, Unit White-Label UI, Plaid Link, Bank UI Kit, Flowlet, and Capital UI Kit (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted fintech UI components, open-source banking widgets, and community-driven embedded finance frontends—ideal for fintech builders seeking data sovereignty, avoiding per-viewer or per-account fees, and maintaining full control over the user experience. The open-source landscape is genuinely functional: **Bank UI Kit** provides 173 themeable Flutter components for retail and Islamic banking , **Flowlet** delivers a complete React 19 embedded finance dashboard with wallet, cards, and compliance features , and **Capital UI Kit** offers MIT-licensed financial widgets with Zod schemas and JSON layouts .

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Stripe Embedded Components](https://docs.stripe.com/connect/supported-embedded-components)**  
  **The most comprehensive drop-in UI catalog for embedded finance.** **Stripe-maintained components** for payments, payouts, account onboarding, Capital, Tax, Issuing, and financial accounts—place them directly inside your dashboard with a few lines of code . **Account Session** controls which components and features are enabled per connected account; **features** mapping lets you scope permissions by platform user role (e.g., `refund_management: isAdmin`) . **Appearance API** matches components to your site's look and feel . **Prebuilt embedded finance** (private preview) adds financial accounts, money movement, and card issuing without custom compliance reviews . **Open-source demo**: [stripe-connect-furever-demo](https://github.com/stripe/stripe-connect-furever-demo) . Best for platforms already on Stripe Connect wanting Stripe-maintained UI with minimal frontend work.

- **[Unit White-Label UI](https://unit.co/)**  
  **Drop-in white-label banking app with deep customization.** **`<unit-elements-white-label-app>`** web component with `jwt-token` or `customer-token`; **demo token** available for preview without setup . **Products**: Banking and BillPay . **Language configuration** via uploaded JSON with global and component-specific overrides—variables like `{{accountName}}` and `{{maskedAccountNumber}}` . **Theme object** controls colors, button radii, and card designs . **Router modes**: `memory` (invisible to browser URL, for SPA embedding) or `hash` (bookmarks and deep links) . **Push provisioning** for "Add to Wallet" on card pages . **Native SDKs**: React Native and iOS (`UNWhiteLabelAppComponentView`) . Best for BaaS platforms wanting a complete white-label banking UI without building screens from scratch.

- **[Plaid Link](https://plaid.com/docs/link/)**  
  **The standard drop-in bank account linking flow.** **Link SDKs** for Web, iOS, Android, React Native, and Flutter—handles credential validation, MFA, and error handling without passing sensitive PII to your server . **`link_token`** created server-side; **OAuth redirect** support for banks requiring it . **Embedded Link** via `Plaid.createEmbedded` for iframe-based integration . **SolidJS wrapper** (`@dschz/solid-plaid-link`) provides `createPlaidLink` hook and `<PlaidEmbeddedLink />` with automatic token caching for OAuth resilience . Best for any fintech needing bank account connectivity with a proven, low-friction UX.

## Open-Source GitHub Projects

- **[Bank UI Kit](https://github.com/sayed3li97/bank-ui-kit)**  
  **The most complete open-source Flutter component library for digital banking.** **173 components across 23 modules**—accounts, payments, cards, onboarding/KYC, PFM, lending, rewards, Islamic banking, business-banking approvals, disputes, secure messaging, statements . **Backend-agnostic**: data in through constructors, events out through callbacks; nothing in `lib/` opens a network connection or depends on a state-management package . **Four built-in themes**: Studio (editorial, petrol-green), Voltage (dark-native, violet-cyan gradient), Bloom (coral, consumer-friendly), Heritage (Islamic-banking ready with Shariah badges and profit-rate labels) . **Rebranding is a constructor argument**—`BankThemeData` and `BankTokens` serialize back to JSON . **WCAG 2.1 AA gates enforced in CI**; **RTL + Arabic-Indic numerals** first-class . **Flagship reference app**: Meridian, a complete banking product suite built entirely from the kit's widgets . **Best for Flutter teams** wanting a production-grade, themeable banking UI without building 173 components from scratch.

- **[Flowlet Web Frontend](https://github.com/QuantSingularity/Flowlet)**  
  **The most complete open-source React embedded finance platform UI.** **React 19, TypeScript, Redux Toolkit, Tailwind CSS v4** . **Feature-based structure**: dashboard, wallet, cards, transactions, analytics, budgeting, AI (chat, fraud detection), security, settings, compliance (GDPR, audit trail, PCI), and workflow designer . **Demo mode** works without a backend using demo credentials . **Optimistic UI** for immediate form feedback . **CSS custom properties** design tokens in `globals.css` for consistent theming . **Shadcn/Radix UI primitives** for accessible components . **Best for React teams** wanting a full-featured embedded finance dashboard UI to adapt or learn from—not a drop-in component library, but a complete reference implementation.

- **[Capital UI Kit](https://www.npmjs.com/package/capital-ui-kit)**  
  **MIT-licensed financial widgets with Zod schemas and JSON layouts.** **Components**: `PaymentTimeline` (vertical audit trail, horizontal checkout stepper, card hero view), `SavingsGoalTracker` (currency formatting, relative time estimation, automatic "Goal Reached" state), `PrivacyBadge`, `StatusBadge`, `OmniInput`, `HoldToConfirmButton`, `FinancialCalculator` . **Plain CSS with zero-specificity selectors**—any CSS you write overrides without `!important`; Tailwind v4 utilities win by default . **CSS variables** for theming inner parts (e.g., `--ui-pb-bg`, `--pt-accent`) . **Zod schemas** document every component as JSON Schema; **layouts are plain JSON** validated before use . **Best for teams wanting small, composable financial widgets** with a schema-first approach and no framework lock-in.

- **[Plaid Link Android](https://github.com/plaid/plaid-link-android)**  
  **Official open-source Android SDK for Plaid Link.** **Drop-in module** handling credential validation, MFA, and error handling without passing sensitive PII to your server . **`link_token`** created server-side; **`android_package_name`** registered in Plaid Dashboard . **Gradle dependency**: `com.plaid.link:sdk-core` . **Reference implementation** in Java and Kotlin . **Best for Android teams** needing bank account connectivity with Plaid's proven UX.

- **[solid-plaid-link](https://github.com/dsnchz/solid-plaid-link)**  
  **SolidJS wrapper for Plaid Link with OAuth-safe token caching.** **`createPlaidLink`** hook for full lifecycle control; **`<PlaidEmbeddedLink />`** for iframe-based embedded UI . **Automatic token caching** (sessionStorage by default) survives OAuth redirects and avoids repeated backend calls . **`receivedRedirectUri`** resumes sessions after OAuth . **Configurable cache** with custom storage, key, and expiration buffer . **Best for SolidJS teams** wanting Plaid Link integration with OAuth resilience built in.

### Additional Strong Open-Source Options

- **bank_ui_kit (Flutter)** — **Themeable Flutter UI component library for mobile banking** with RTL awareness, privacy-aware widgets, and WCAG 2.1 AA gates . **Best as a reference for accessible fintech UI patterns** in Flutter .
- **Flowlet** and **Capital UI Kit** represent two ends of the open-source spectrum: **Flowlet is a complete application**, while **Capital UI Kit is a set of composable widgets** with schema validation . **Validate whether you need a full dashboard (Flowlet), a component library (Bank UI Kit, Capital UI Kit), or a specific integration SDK (Plaid Link)** before committing.

**Frameworks for building custom systems**: Choose **Bank UI Kit** for Flutter mobile banking, **Flowlet** as a React dashboard reference, and **Capital UI Kit** for small composable widgets. For bank linking, **Plaid Link** (Web/iOS/Android) or **solid-plaid-link** (SolidJS) provide the drop-in flow.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Embedded finance UI components handle sensitive financial data and user credentials; enforce PCI DSS compliance where card data is involved, and ensure components inherit your platform's authentication and authorization model.
- **The line between "component library" and "complete app" matters.** **Bank UI Kit is a component library**—you compose widgets into an app you already own; it is backend-agnostic and does not open network connections . **Flowlet is a complete dashboard application**—useful as a reference but not a drop-in component . **Stripe Embedded Components and Unit White-Label UI are managed UI**—Stripe and Unit maintain the screens, but you are bound to their platform and pricing . **Plaid Link is a specific integration flow**, not a general UI kit—it solves bank linking, not banking interfaces . **Capital UI Kit is a small set of widgets** with Zod schemas and JSON layouts—useful for specific financial UI patterns but not a full suite . **Validate whether you need a managed UI (Stripe, Unit), a component library (Bank UI Kit, Capital UI Kit), or a reference application (Flowlet)** before committing.

---

**Made for fintech developers, frontend engineers, and organizations building embedded finance interfaces.**  
Let's make embedded finance UI components more open, themeable, and developer-friendly.
