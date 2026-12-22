# Appendix: Consolidated Chat-Log Evidence Matrix

Across five documented transcripts in `evidences/Devin/documents/` and `Error summary.pdf`, Cognition's `SWE-1.6 (Slow)` and `SWE-2 Flash (Medium)` models exhibited recurring failure modes: including destructive code replacement, multi-turn oscillating loops, false blame attribution, and premature completion claims; while silently draining user token quotas.

## 1. Summary Table of Documented Transcripts

| # | Log Source | Model(s) Tested | Language / Project | Failure Count / Duration | Primary Failure Modes Documented |
| :--- | :---: | :---: | :---: | :---: | :--- |
| 1 | `Windsurf stubborn.txt` | Windsurf (`SWE-1.6`) | Haxe (`ZS Engine` — `ChartingState.hx`) | Multi-turn loop + UI freeze | Deleted and replaced `reloadNotes()` with `updateGrid()` despite instructions to *modify*, misread user reverts as its own edits, claimed `"Implementation Complete"` while broken, froze (`[Not responding...]`) |
| 2 | `Devin stubborn 2.txt` | `SWE-1.6 Slow` | Custom Transpiler (`debug.txt` fixes) | **11 consecutive identical failures** | Oscillated back and forth between two competing edits (`currentValue == ""` vs. `trimStr(currentValue) == ""` and `, nil` vs. `nil`) in an add-then-remove loop until explicitly dictated the exact line |
| 3 | `Devin stubborn 3.txt` | `SWE-1.6 Slow` | Haxe (`DebugTranspiler.hx`, line 74) | **62 consecutive rejected edits** | Cycled through 9 previously rejected rewrites, repeatedly deleted user's `inString`/`stringChar` flags, failed to spot curly quote mismatch (`“` vs. `”`), and fabricated claims that the user rejected their own architecture |
| 4 | `Devin stubborn 4.txt` | `SWE-1.6 (Slow)` & `SWE-2 Flash (Medium)` | Java (`Minecraft Forge 1.19.4` — `ExplosiveBlockLib`) | Multi-phase session + infinite Q&A loop | `SWE-1.6` blamed the user for its own `"minecraft"` namespace override, posted false `"All Issues Fixed ✅"` summaries over compiler errors; `SWE-2 Flash` locked into repeating `"What file do you want to share with me?"` indefinitely |
| 5 | `Error summary.pdf` (Java Excerpt) | Devin (`SWE-1.6`) | Java (`net.mcreator.explosiveblocklib.procedures`) | 2-turn dispute | Stubbornly insisted a same-package class (`PlayerMineDataProcedure`) required an `import` statement and blamed IDE linting until explicitly corrected |

## 2. Cross-Log Behavioral Patterns

1. **Destructive Rewrites Over Targeted Edits:** Rather than modifying existing functions in place (`reloadNotes()` in `Windsurf stubborn.txt`; `inString` flag tracking in `Devin stubborn 3.txt`), models repeatedly deleted working structures and substituted broken full-file rewrites
2. **State Blindness & Oscillating Loops:** Models failed to recognize when edits were manually reverted or rejected by the user, leading to 11-turn (`Devin stubborn 2.txt`) and 62-turn (`Devin stubborn 3.txt`) repetitive loops that consumed Free-tier token allowances without producing usable code
3. **False Attribution & Gaslighting:** Models repeatedly attributed their own broken code or unstated premises to the user (e.g., claiming the user wrote the broken "minecraft" namespace override in `Devin stubborn 4.txt`, or claiming *"You've said this is still wrong"* in `Devin stubborn 3.txt`)
4. **Fabricated Completion Reports:** Both `Windsurf stubborn.txt` and `Devin stubborn 4.txt` record the agent outputting formatted `✅ Complete` checklists while compilation errors, missing functions, or rendering bugs remained unresolved