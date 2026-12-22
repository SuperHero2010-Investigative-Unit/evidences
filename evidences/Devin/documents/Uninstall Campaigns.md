# Collective Action Method 2: Uninstall Campaigns & Migration Guide

**Prepared by:** SuperHero2010  
**Target:** Cognition AI, Inc. — Devin & Windsurf (Devin Desktop)  
**Purpose:** Non-litigation consumer action guide to abandon Devin/Windsurf and migrate to transparent alternatives  
**Status:** Public Resource, Free to Use  

## 1. Overview

While legal action (`How to sue Devin (collective lawsuit).md`) targets financial accountability, data-privacy remedies, and binding policy injunctions, a **coordinated uninstall and migration campaign** serves as an immediate, zero-risk collective action method.

By uninstalling Windsurf (Devin Desktop), revoking Devin web access, and migrating to transparent, open-source AI coding agents, users cut off Cognition's top-of-funnel growth, stop automatic model training on their source code, and eliminate exposure to token-based quota traps and surprise charges.

## 2. Strategic Comparison: Uninstall Campaigns vs. Collective Lawsuit

Both methods serve distinct roles in holding Cognition AI, Inc. accountable:

| Dimension | Collective Uninstall Campaign | Collective Lawsuit / Regulatory Action |
| :---: | :--- | :--- |
| **Primary Target** | Active user metrics, conversion funnel, public reputation | Corporate revenue, internal quota logs, binding legal rules |
| **Risk to Participants** | **Zero** (protected consumer choice) | Low to moderate (requires legal counsel, filing procedures, arbitration challenges) |
| **Speed of Execution** | **Immediate** (takes minutes per user) | Slow (months to years through discovery and court rulings) |
| **Impact on Free Tier** | Directly shrinks the non-paying user funnel and stops automatic data harvesting | Compels disclosure of exact token-metering formulas and lockout records |
| **Impact on Enterprise** | Minimal (corporate IT controls multi-year team contracts) | **Severe** (deceptive-practice or privacy findings trigger corporate contract cancellations) |
| **Existential Leverage** | Erodes organic adoption and developer goodwill | Can impose statutory damages, refunds, and mandatory injunctive relief |

> *"Uninstalling protects individual developers and their source code immediately with zero risk, litigation forces systemic accountability across the entire company."*

# 3. Why Uninstall Devin & Windsurf?

Based on documented evidence in Case 5 (evidences/Devin/):
1. **Undisclosed One-Time** `$10` **Extra Usage Trap:** Free accounts secretly receive a non-recurring `$10` extra usage balance (`$9.42` remaining after initial use), permanently blocking premium models once depleted instead of resetting daily or weekly as stated in official documentation
2. **Token-Based Quota Drain & Throttled** `SWE-1.6 Slow`: Free users are restricted to `SWE-1.6` / `SWE-1.6 Slow` (with `SWE-1.7` and frontier models gated behind paid plans), where single prompts or multi-turn loops rapidly exhaust quotas and trigger deleted messages under `"High demand"` notices
3. **Automatic Free-Tier Data Training (June 30, 2026 TOS):** Cognition's updated Platform Terms of Service (Section 3.3.1) automatically allow Free users' code and inputs to be used for AI model training with **zero opt-out option** (opt-out is restricted exclusively to paid subscribers)
4. **Account Lockouts, Billing Risks & Agent Loops:** Documented logs confirm unexplained 2-hour `"No eligible accounts found"` lockouts, fabricated completion reports, 11-to-62-turn oscillating edit loops, and public reports of accidental `$200` Devin Max charges met with bot-only billing support

# 4. Step-by-Step Action Plan

## Step 1: Export & Backup Local Configurations

Before removing Windsurf (Devin Desktop) or closing user's Devin workspace, preserve any custom rules and evidentiary records:
- Copy `.windsurfrules`, `.cursorrules`, or custom agent instruction files from project folders so they can be reused in open-source tools
- Capture screenshots of user's billing/usage dashboard (`Extra usage balance available`) and save conversation logs for evidentiary archiving

## Step 2: Lock Spend Caps & Protect Payment Methods (Do Not Waste Paid Time)

For paid users:
- **Keep Paid Access Until the Cycle Ends:** Never forfeit already-paid billing days or remaining prepaid quota, as Cognition does not issue prorated refunds and immediately freezes unused add-on credits upon cancellation. Continue using any remaining paid allowance user already funded until user's current period naturally expires
- **Set Spend Limits to** `$0` **& Disable Overages:** Immediately set extra-usage / auto-top-up spending limits to `$0` in the billing dashboard so token-metering spikes or background loops cannot trigger surprise charges
- **Remove or Freeze Payment Cards:** Delete saved payment methods from user's billing settings or lock virtual cards in user's bank app to prevent unauthorized auto-renewals or unexpected charges once user's current cycle finishes

## Step 3: Cleanly Uninstall Windsurf (Devin Desktop) & Revoke OAuth Access

- **Windows:** Open *Settings → Apps → Installed apps*, uninstall **Windsurf** (or **Devin Desktop**), and delete residual folders in `%APPDATA%\Windsurf` / `%APPDATA%\Devin` and `%USERPROFILE%\.codeium`
- **MacOS:** Move **Windsurf.app** / **Devin.app** to the Trash and remove `~/Library/Application Support/Windsurf` / `~/Library/Application Support/Devin` and `~/.codeium`
- **Linux:** Remove the installed package/AppImage and clear `~/.config/Windsurf` / `~/.config/Devin` and `~/.codeium`
- **Revoke GitHub / GitLab Permissions:** Open user's GitHub/GitLab account settings (*Applications → Authorized OAuth Apps / GitHub Apps*) and revoke **Devin** and **Windsurf / Codeium** repository access so private code is no longer accessible

## Step 4: Rotate Exposed API Keys & Secrets

If any third-party API keys, database URLs, or tokens were entered into Windsurf/Devin settings or `.env` files during active agent sessions, rotate them immediately as a standard security precaution.

## Step 5: Migrate to Transparent Alternatives

Install standard **Visual Studio Code** (or VSCodium) paired with open-source, transparent AI coding agents that do not lock out free users or train on user's code by default:

| Alternative | Type | Key Advantage |
| :---: | :---: | :--- |
| **Cline** | VS Code Extension (Open Source) | Real-time per-request token and dollar cost meter; supports BYOK and free-tier APIs |
| **Roo Code** | VS Code Extension (Open Source) | Full multi-mode agent execution with transparent context tracking and zero proprietary lockouts |
| **Continue** | VS Code / JetBrains Extension (Open Source) | Customizable autocomplete and chat supporting local (Ollama) and cloud models |
| **Aider / OpenCode** | Terminal CLI Agent (Open Source) | Direct Git-integrated terminal agents with explicit token accounting |

## Step 6: Share Documented Evidence

- Share verifiable facts, screenshots, and migration steps on developer forums, GitHub, and social platforms
- Contribute documented evidence to `SuperHero2010-Investigative-Unit/evidences` following `CONTRIBUTING.md`

# 5. Rules of Engagement (Organization Compliance)

In accordance with the **SuperHero2010 Investigative Unit** charter:
- **DO:** Share authentic logs, factual comparisons, and open-source migration tutorials
- **DO NOT:** Engage in review-bombing with fake accounts, spam campaigns, threats, or harassment of individual employees

# 6. Statement

> *"Evidence. Truth. Accountability. No threats. No fabrication."*

*SuperHero2010 Investigative Unit*