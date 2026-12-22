# Collective Action Method 2: Uninstall Campaigns & Migration Guide

**Prepared by:** SuperHero2010  
**Target:** Cursor AI / Grok Build (Anysphere, Inc. / SpaceX)  
**Purpose:** Non-litigation consumer action guide to abandon Cursor AI and migrate to transparent alternatives  
**Status:** Public Resource, Free to Use  

## 1. Overview

While legal action (`How to sue Cursor (collective lawsuit).md`) targets financial accountability and binding policy injunctions, a **coordinated uninstall and migration campaign** serves as an immediate, zero-risk collective action method.

By uninstalling Cursor AI and migrating to transparent, open-source AI coding agents, users cut off Cursor's top-of-funnel growth, stop feeding telemetry and usage data into a closed ecosystem, and eliminate exposure to hidden limits and surprise billing.

## 2. Strategic Comparison: Uninstall Campaigns vs. Collective Lawsuit

Both methods serve distinct roles in holding Cursor AI accountable:

| Dimension | Collective Uninstall Campaign | Collective Lawsuit / Regulatory Action |
| :---: | :--- | :--- |
| **Primary Target** | Active user metrics, conversion funnel, public reputation | Corporate revenue, internal records, binding legal rules |
| **Risk to Participants** | **Zero** (protected consumer choice) | Low to moderate (requires legal counsel, filing procedures, arbitration challenges) |
| **Speed of Execution** | **Immediate** (takes minutes per user) | Slow (months to years through discovery and court rulings) |
| **Impact on Free Tier** | Directly shrinks the ~5–6M non-paying user funnel | Compels disclosure of exact quota formulas and lockout logs |
| **Impact on Enterprise** | Minimal (corporate IT controls multi-year licenses) | **Severe** (fraud or regulatory findings trigger Fortune 500 contract cancellations) |
| **Existential Leverage** | Erodes organic growth and developer goodwill | Can impose statutory damages, refunds, and mandatory injunctive relief |

> *"Uninstalling protects individual developers immediately with zero risk, litigation forces systemic accountability across the entire company"*

# 3. Why Uninstall Cursor AI?

Based on documented evidence in Case 4 (evidences/Cursor/):
1. **Hidden Quotas & 31-Day Lockouts:** Free-tier allowances were silently cut from 14–24 messages down to 1 single message, followed by an invariant 31-day lockout
2. **Obscured Metering:** Real-time usage visibility is omitted from the standard editor UI, leaving users blind until they hit an abrupt lockout wall
3. **Post-Acquisition Downgrades:** Following SpaceX's acquisition and the November 2026 rebrand to Grok Build, legacy `$20` Pro tiers were retired for new signups and third-party models (Claude, GPT, Gemini) were stripped from Free and Plus plans
4. **Billing & Security Risks:** Public reports and security disclosures documented `$0` spend-cap bypasses, post-cancellation charges, unencrypted local credential storage (*CursorJacking*), and an 11-hour malicious extension breach in October 2026

# 4. Step-by-Step Action Plan

## Step 1: Export & Backup Local Configurations

Before removing Cursor, save any custom rules, prompts, or workspace settings:
- Copy `.cursorrules` or `.cursor/rules/` files from project directories so they can be reused in open-source agents
- Export any needed chat logs or usage CSVs from `https://cursor.com` for evidentiary archiving

## Step 2: Lock Spend Caps & Protect Payment Methods (Do Not Waste Paid Time)

For paid users:
- **Keep Paid Access Until the Cycle Ends:** Never forfeit already-paid billing days or remaining prepaid quota, as Cursor does not issue prorated refunds. Continue using any remaining paid allowance user already funded until user's current period naturally expires
- **Set Spend Limits to** `$0` **& Disable Overages:** Immediately set on-demand/usage-based spending caps to `$0` in the billing dashboard so background agent loops or hidden rate spikes cannot trigger surprise charges
- **Remove or Freeze Payment Cards:** Delete saved payment methods from the billing settings or lock virtual cards in user's bank app to prevent unauthorized auto-renewals or unexpected charges once user's current cycle finishes

## Step 3: Cleanly Uninstall Cursor AI

- **Windows:** Open Settings → Apps → Installed apps, uninstall Cursor, and delete residual data in `%APPDATA%\Cursor` and `%USERPROFILE%\.cursor`
- **MacOS:** Move **Cursor.app** to the Trash and remove `~/Library/Application Support/Cursor` and `~/.cursor`
- **Linux:** Remove the package or AppImage and clear `~/.config/Cursor` and `~/.cursor`

## Step 4: Rotate Exposed API Keys

If any third-party API keys (OpenAI, Anthropic, Google, AWS, GitHub) were entered into Cursor settings or `.env` files during active agent sessions, rotate them immediately as a standard security precaution.

## Step 5: Migrate to Transparent Alternatives

Install standard **Visual Studio Code** (or VSCodium) paired with open-source, transparent AI coding agents:

| Alternative | Type | Key Advantage |
| :---: | :---: | :--- |
| **Cline** | VS Code Extension (Open Source) | Real-time per-request token and dollar cost meter; supports BYOK and free-tier APIs |
| **Roo Code** | VS Code Extension (Open Source) | Full multi-mode agent execution with transparent context tracking and zero proprietary lockouts |
| **Continue** | VS Code / JetBrains Extension (Open Source) | Customizable autocomplete and chat supporting local (Ollama) and cloud models |
| **Aider / OpenCode** | Terminal CLI Agent (Open Source) | Direct Git-integrated terminal agents with explicit token accounting |

## Step 6: Share Documented Evidence

- Share verifiable facts, usage logs, and migration steps on developer forums, GitHub, and social platforms
- Contribute documented evidence to `SuperHero2010-Investigative-Unit/evidences` following `CONTRIBUTING.md`

# 5. Rules of Engagement (Organization Compliance)

In accordance with the **SuperHero2010 Investigative Unit** charter:
- **DO:** Share authentic logs, factual comparisons, and open-source migration tutorials
- **DO NOT:** Engage in review-bombing with fake accounts, spam campaigns, threats, or harassment of individual employees

# 6. Statement

> *"Evidence. Truth. Accountability. No threats. No fabrication."*

*SuperHero2010 Investigative Unit*