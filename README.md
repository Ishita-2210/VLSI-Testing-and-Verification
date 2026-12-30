# VLSI Testing and Verification

## 01 - ATPG using Atalanta
**Aim:** Install Atalanta and generate test patterns for stuck-at faults.

**Tool:** https://github.com/hsluoyz/Atalanta

**Steps (Windows):**
1. Downloaded the source code as a ZIP.
2. Compiled it with the Microsoft C++ compiler (cl).
3. Ran `atalanta.exe -N c17.bench` (compaction off).

**Results for c17:**
| Item | Value |
|---|---|
| Primary inputs / outputs | 5 / 2 |
| Gates | 6 |
| Collapsed faults | 22 |
| Test patterns | 7 |
| Fault coverage | 100% |
| Redundant / aborted faults | 0 / 0 |

**Files:** in the `01-atalanta` folder
