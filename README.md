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

## 02 - RTL to GDS using OpenLane (Sky130)
**Setup:** Windows with WSL (Ubuntu) and Docker Desktop

**Design:** spm

**Steps:** `make`, `make pdk`, `make mount`, `./flow.tcl -design spm`, then viewed `spm.gds` in KLayout with the sky130A layer files.

**Result:** Flow complete with no setup or hold violations at the typical corner. Max fanout violations were reported as warnings.

### Flow output
![Flow complete](flow_complete.png)

### Layout
![spm layout](layout.png)

# Tutorial 1: Fault Simulation and ATPG using Atalanta

## What I did
1. Compiled Atalanta in Ubuntu (WSL) using `make`.
2. Wrote netlists for y = ab + c (`t1.bench`) and f = (ab)′·b (`t2.bench`).
3. Ran `./atalanta -t t1.test -v t1.bench` and `./atalanta -v t2.bench`.
4. Checked the test patterns, vectors and undetected faults.

## Results
| Item | t1: ab + c | t2: (ab)′·b |
|---|---|---|
| Collapsed faults | 6 | 8 |
| Fault coverage | 100% | 87.5% |
| Test patterns | 4 | 3 |
| Redundant faults | 0 | 1 |
| Aborted faults | 0 | 0 |

## Observation
All faults in t1 were detected. In t2, the fault b→n1 stuck-at-1 is redundant because (ab)′·b simplifies to a′b.

## Files
- `.bench`: circuit netlist
- `.test`: test patterns with fault-free responses
- `.vec`: input vectors only
- `.ufaults`: redundant or aborted faults
