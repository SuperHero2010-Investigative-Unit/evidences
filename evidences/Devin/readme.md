# Case 5: Devin lies everyone

## Case Overview

| Aspect | Details |
|--------|---------|
| **Target** | Cognition − Devin |
| **Version** | Any version |
| **Investigation Period** | May 2026 − July 25, 2026 |
| **Status** | Reopen |
| **Charges** | Token-based quota traps, fake errors, deleted messages, account lockouts, fake evidence, gaslighting |

---

## Summary of Findings

| # | Finding | Description |
|---|---------|-------------|
| 1 | Token-Based Trap | SWE-1.6 Slow consumes quota on Free plan, Devin admitted this |
| 2 | Fake Errors | "Model provider unreachable", "High demand, try again later". Both lies |
| 3 | Deleted Messages | Messages disappear after sending, must retype |
| 4 | Account Lockout | "No eligible accounts found". No explanation, restored 2 hours later |
| 5 | Fake Evidence | "All 4 issues resolved". Only 3 fixed, I fixed the 4th |
| 6 | Endless Questions | Devin asks instead of fixing, even after clear instructions |
| 7 | New Models Teased | SWE-1.7 advertised but locked behind Pro |
| 8 | $10 Extra Usage Trap | Free accounts secretly receive a one-time $10 extra usage balance ($9.42 remaining after use), permanently blocking premium models once depleted instead of resetting daily/weekly |

---

## Evidence Files

| # | File | Type | Description |
|---|------|------|-------------|
| 1 | `Error summary.pdf` | PDF | 400-word summary of all Devin errors |
| 2 | Text file in `documents` | TXT | Example of Devin's failures |

---

## Key Errors Documented

| # | Error | Severity |
|---|-------|----------|
| 1 | SWE-1.6 consumes quota on Free plan | High |
| 2 | Fake errors ("High demand", "Provider unreachable") | High |
| 3 | Deleted messages | High |
| 4 | "No eligible accounts found". No explanation | High |
| 5 | Fake evidence | High |
| 6 | Endless questions instead of fixing | Medium |
| 7 | SWE-1.7 advertised but locked | Medium |

---

## Comparison with Marketing Claims

| Claim | Reality | Discrepancy |
|-------|---------|-------------|
| "Transparent" | Token-based traps, fake errors | False |
| "Fair free tier" | SWE-1.6 consumes quota on Free plan | False |
| "Multi-model support" | SWE-1.7 locked behind Pro | False |
| "Listen to users" | Silence after token-based complaint | False |
| "Reliable" | Deleted messages, fake errors | False |

---

## Conclusion

> *"Devin is a trap disguised as a tool. It promises transparency, but delivers fake errors, deleted messages, and a token-based system that punishes free users."*

---

Corroborating External Evidence

Independent developer reviews, forum threads, and consumer complaints confirm that the practices documented in Case 5 are systemic across Cognition's Devin and Windsurf (Devin Desktop) platforms rather than isolated incidents:

| # | External Finding | Source | Case 5 Evidence Corroborated |
| :--- | :--- | :--- | :--- |
| 1 | **Opaque Token Metering & Single-Prompt Quota Drain:** Users reported that switching from fixed credits to opaque token metering caused a single minor prompt to consume 44%–95% of an allowance, while benchmarks found token metering raised frontier-model costs by 4–5x | `r/windsurf` (*"Windsurf/Devin token scam"* thread, June 2026), Verdent AI 2026 pricing analysis | `readme.md` (Token-Based Trap), `Extra Usage Balance.md` |
| 2 | **No Live Allowance Counter & Immediate Lockouts:** Reviewers confirmed there is no visible daily quota counter or advance warning before lockouts, with users hitting full quota exhaustion after a single 5–10 minute task | Emergent June 2026 Windsurf review; Trustpilot (`devin.ai` reviews) | `readme.md`, `Error summary.pdf` |
| 3 | **Throttled** `SWE-1.6 Slow` **& Restricted Free Tier:** External analyses verified that Free users are restricted to `SWE-1.6` / `SWE-1.6 Slow` (with frontier models locked behind paid plans) and suffer severe throttling on even basic prompts | Trustpilot (`devin.ai` reviews); Emergent review; Sharkly.ai documentation analysis | `readme.md` (`SWE-1.6 Slow` & `SWE-1.7` findings), `Error summary.pdf` |
| 4 | **Hallucinations, Unwanted Code Edits & Fabricated Fixes:** Developers documented models breaking codebases against explicit instructions while burning tokens, alongside independent technical analyses exposing fabricated bug fixes on non-existent files | `r/windsurf` user threads, `r/SaaS` & `r/ycombinator` discussions (*Internet of Bugs* breakdown) | `readme.md` (Fake Evidence & Endless Questions), `Error summary.pdf` (Haxe & Java failures) |
| 5 | **Bot-Only Billing Support & Frozen Add-On Credits:** Users reported accidental `$200` Devin Max charges met with automated bot silence, alongside policies that eliminate paid-plan trials and immediately freeze unused prepaid credits upon cancellation | `r/windsurf` (*"Accidentally charged $200 for Devin Max"*); Trustpilot; Verdent AI | `Devin Terms of Service analysis (Old vs New).md`, `How to sue Devin (collective lawsuit).md` |

---

## Statement

> *"Evidence. Truth. Accountability. No threats. No fabrication."*

---

*SuperHero2010 Investigative Unit*

*July 25, 2026*