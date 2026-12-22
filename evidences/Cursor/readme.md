# Case 4: Cursor lies everyone

## Case Overview

| Aspect | Details |
|--------|---------|
| **Target** | Anysphere, Inc. *(original author)* / SpaceX *(new owner)* − Cursor AI/Grok Build |
| **Version** | Any version |
| **Investigation Period** | November 2025 − July 25, 2026 |
| **Status** | Reopen |
| **Charges** | Hidden limits, silent cuts, disproportionate punishment (1 message = 31-day lockout), gaslighting users, hidden meter |

---

## Summary of Findings

| # | Finding | Description |
|---|---------|-------------|
| 1 | Hidden Limits | Cursor reduced message limits from 24 → 1 over 8 months without announcement |
| 2 | Disproportionate Punishment | 1 message → 31-day lockout. Same punishment regardless of usage |
| 3 | Hidden Meter | Meter exists but is inaccessible through normal UI, only via direct link |
| 4 | Gaslighting Emails | "You were setting up Pro but didn't finish" when I never started a Pro setup |
| 5 | Staff Deflection | @milichab (staff): "Upgrade to $20". No apology, no explanation |
| 6 | Usage web | Hidden, go to [this link](https://cursor.com/dashboard/usage) |

---

## Evidence Files

| # | File | Type | Description |
|---|------|------|-------------|
| 1 | `Error summary.pdf` | PDF | 400-word summary of all Cursor errors |
| 2 | `My CSV.csv` | CSV | My raw usage data exported from Cursor dashboard |

---

## Key Errors Documented

| # | Error | Severity |
|---|-------|----------|
| 1 | No visible meter | High |
| 2 | 1 message → 31-day lockout | High |
| 3 | Gaslighting users ("You didn't finish") | High |
| 4 | Staff deflecting instead of addressing evidence | Medium |
| 5 | Hidden meter, inaccessible through UI | High |

---

## Comparison with Marketing Claims

| Claim | Reality | Discrepancy |
|-------|---------|-------------|
| "Free tier available" | 1 message then 31-day lockout | False |
| "Transparent" | No meter, hidden dashboard | False |
| "Listen to users" | Emails ignored, staff deflects | False |
| "Build with AI" | 1 message isn't enough to build anything | False |

---

## Conclusion

> *"Cursor isn't a tool. It's a trap disguised as a tool, designed to tease free users, then lock them out for 31 days."*

---

## Corroborating External Evidence

Independent public reports, developer forum records, and consumer complaints confirm that the practices documented in Case 4 are systemic across Cursor's user base rather than isolated incidents:

| # | External Finding | Source | Case 4 Evidence Corroborated |
| :--- | :--- | :--- | :--- |
| 1 | **Silent Switch to Hidden Dollar/Credit Caps:** Cursor quietly replaced fixed request counts with undisclosed dollar-based API credit pools, causing large-context prompts to exhaust monthly quotas immediately | Cursor CEO Michael Truell's June–July 2025 public apology, `r/cursor` user reports | `My CSV.csv` (`$1.23–$4.41` monthly cutoffs), `Chart_1_NrYDvN.png` (`24 → 1 message` drop) |
| 2 | **Hard Free-Tier Lockouts & UI Meter Lag:** Free-tier users hit hard 31-day lockouts without warning, while visible UI percentages lag behind backend enforcement or remain hidden from standard navigation | Cursor Forum (*Free Plan Limit Bug* thread); `@grok` Oct 10, 2026 X acknowledgment | `Error summary.pdf`, `Chart_2_KC3t-q.png`, `Chart_3_xbusd9.png`, `The Beginning of Cursor AI Being Exposed.md` |
| 3 | **Opaque Quota & Top-Up Pricing:** Cursor omits fixed public request numbers and hides effective token consumption rates until users hit an abrupt mid-task lockout | Cursor Forum (*Top-up pricing is opaque* thread) | `readme.md` (Hidden Meter & Hidden Limits findings) |
| 4 | **Scripted Support Deflection & Lockouts:** Affected users report a 1.5/5 Trustpilot rating driven by automated support replies, month-long silence, and instructions telling locked-out users to upgrade to paid plans | Trustpilot (`cursor.com` reviews), `r/cursor` support threads | `readme.md` (`@milichab` deflection), `Error summary.pdf` |
| 5 | **Spend-Cap Bypass & Billing Failures:** Security researchers and users documented spend-cap flaws, including a `$0` limit bypass charging 97M tokens in one second and continued billing after cancellation, prompting public class-action discussions | ITPro (OX Security research, Dec 2025), Şikayetvar complaint (Dec 2026), `r/cursor` | `Cursor Terms of Service analysis.md`, `How to sue Cursor (collective lawsuit).md` |

---

## Post-Investigation Context (August – December 2026)

- **SpaceX Acquisition & Grok Build Rebrand:** Following SpaceX's $60B acquisition of Anysphere in August 2026 and the November 30, 2026 rebrand to **Grok Build**, Cursor retired the legacy `$20` Pro plan for new signups and removed third-party models (Claude, GPT, Gemini) from the Free tier entirely
- **Platform Governance & Security:** Disclosures of unencrypted local API key storage (*CursorJacking*, April 2026) and an 11-hour malicious extension supply-chain breach (October 29, 2026) further highlight the contrast between Cursor's infrastructure ambitions (`Origin & Continuity.md`) and its treatment of user security and transparency

---

## Statement

> *"Evidence. Truth. Accountability. No threats. No fabrication."*

---

*SuperHero2010 Investigative Unit*

*July 25, 2026*