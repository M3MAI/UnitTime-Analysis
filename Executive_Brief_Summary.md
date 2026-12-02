# Executive Briefing Memo: Campus 1 3-Way Timetable Benchmark & Student Registration Replay (`Term 202710`)
**Prepared for:** University President, Vice President for Academic Affairs, IT Director & Campus-1 Deans  
**Evaluated Generations:** `Manual_Banner` (Banner SSRMEET CSV) vs. `Old_UniTime (v1)` vs. `New_UniTime (v2 — Committed Solution #1227620352)`  
**Ground-Truth Benchmark:** `300,601` actual student course registrations (`22,734` Campus-1 students across `DENT 1, MED 8, PHAR 9, PT 10, NURS 12, HST 13`)

---

## 1. Top 5 Strategic Wins for University Leadership
1. **`-67.3%` Student Conflict Reduction (`Old_UniTime v1` -> `New_UniTime v2`):** On identical 5-college student baskets (**Scope A**: `17,337` evaluated students), `New_UniTime` lifts time-feasible conflict-free schedules from **`95.39%` (`16,538`) to `98.49%` (`17,076`)**, rescuing **`538` additional students** (`799 -> 261` clashes) and eliminating 100% of v1's worst mega-cohort bottlenecks (`PHAR PHCE21`, `DENT ANAT201`, `DENT DMAT202`, `NURS NUR303`).
2. **`3.1x` Higher Verified Physical-Room Seating Than `Manual_Banner` (`91.1%` vs. `28.1%`):** While `Manual_Banner` appears `99.9%` conflict-free in naïve *time-only* checks (because students self-selected sections *after* `Manual_Banner` was published and `42.5%` of Manual rows lacked valid `<900` physical rooms), enforcing real physical room capacities (`<900` seats) collapses `Manual_Banner` to **`28.1%`** (`29.4%` in Scope B) and `Old_UniTime` to **`56.1%`** (due to 17 `RmCap=999` clinic lectures), whereas **`New_UniTime` seats `91.1%` (Scope A) / `90.2%` (Scope B) in verified real physical rooms**.
3. **`100%` Elimination of Manual Operational Hazards & Post-5 PM Evening Classes:** Across all 6 colleges (**Scope B**), `Manual_Banner` suffered **`418` hard physical room double-bookings** (`461` distinct-course overlaps), **`410` over-capacity room violations (`22,705` overflow seats)**, **`292` dummy `>=900` rows**, **`1,138` missing/TBA rooms**, and **`402` evening classes (`>=17:00`, running until `22:50`)**. `New_UniTime` achieves **`0` room clashes, `0` instructor clashes, `0` dummy `>=900` rooms, `0` missing rooms (`100.0%` real-room cleanliness), and `0` evening classes (all finish `<= 16:50`)**.
4. **Transformational Space Right-Sizing (`87.8%` Mean / `94.5%` Median Fill & `-84.8%` Empty Seat-Hours):** `New_UniTime` places **`89.0%`** of classes inside the optimal `75–100%` room fill band (up from `25.5%` in `Manual_Banner`), slashes oversized rooms (`>1.5x` class size) from **`53.1%` -> `8.1%`** (Solver metric: `6.84%`), and cuts empty wasted seat-hours from **`227,469` -> `34,562` seat-hrs/wk (`-85.1%` Scope A / `-84.8%` Scope B)**.
5. **Seamless Onboarding of College `13 (HST)` into Shared Campus-1 Halls:** `New_UniTime` absorbed **all `202` `HST` classes (`3,477` students)** across `TC, MC, PH, SS, HS, KC` — sharing 250–500 seat halls (`MC 457`, `SS 218`, `SS 220`, `PH 115`) across up to all 6 colleges with **`0` collisions**, lifting `HST` verified real-room seating from **`36.5%` -> `85.0%`** and eliminating all `45` `HST` evening meetings.

---

## 2. Executive KPI Summary Tables (Scope A & Scope B)

### Scope A — Apples-to-Apples 3-Way Comparison (5 Core Colleges: `DENT 1, MED 8, PHAR 9, PT 10, NURS 12`)
| KPI Metric | `Manual_Banner` | `Old_UniTime (v1)` | `New_UniTime (v2)` | Strategic Verdict |
|---|---:|---:|---:|---|
| **Evaluated Students (`19,257` in Scope)** | 19,232 | 17,337 | **17,337** | Identical 5-college core student cohort on v1 vs. v2 |
| **Time-Feasible Conflict-Free (%)** | 99.91%* | 95.39% | **98.49%** | **`-67.3%` clashes eliminated vs. v1 (`799 -> 261`)** |
| **Capacity-Aware Seated (`Excl >=900` %)** | 84.54% | 89.76% | **91.14%** | **`New_UniTime` beats `Manual_Banner` by `+6.60 pts`** |
| **Strict Real-Room (`<900`) Seated (%)** | 28.08% | 56.07% | **91.14%** | **`+63.06 pts` vs. Manual (`+35.07 pts` vs. Old v1)** |
| **Hard Room / Instructor Double-Bookings** | 404 / N/A | 0 / 0 | **0 / 0** | 100% collision-free rooms & faculty |
| **Over-Capacity / Dummy `>=900` / Missing** | 357 / 292 / 915 | 0 / 17 / 0 | **1\*\* / 0 / 0** | **100.0% real-room cleanliness (`169` rooms)** |
| **Mean / Median Seat Fill Rate (%)** | 58.7% / 61.8% | 73.8% / 87.3% | **87.7% / 95.0%** | Optimal right-sizing across 8 time patterns (`1h..6h`) |
| **Too-Big (`>1.5x`) / Wasted Seat-Hrs/Wk** | 53.5% / 208,661 | 27.7% / 107,448 | **8.6% / 31,040** | **`-85.1%` weekly empty seat-hours vs. Manual** |
| **Evening Meetings (`>=17:00`) / Latest End** | 357 (`22:50`) | 0 (`16:50`) | **0 (`16:50`)** | Reclaims ~30 evening building-hours/week |

### Scope B — Full 6-College Campus 1 Footprint (`1, 8, 9, 10, 12` + `13 HST`)
| KPI Metric | `Manual_Banner (6 Col)` | `New_UniTime v2 (6 Col)` | `HST (13)` Manual -> New v2 |
|---|---:|---:|---:|
| **Evaluated Students (`22,734` Total)** | 22,709 | **20,626** | 3,477 -> **3,289** |
| **Time-Feasible Conflict-Free (%)** | 99.90%* | **96.57%** | 99.86%* -> **86.41%** |
| **Strict Real-Room (`<900`) Seated (%)** | 29.38% | **90.17%** | 36.55% -> **85.04%** |
| **Scheduled Classes / Real-Room Rate** | 3,995 (58.4%) | **2,014 (100.0%)** | 516 (43.1%) -> **202 (100.0%)** |
| **Hard Room Clashes / Over-Cap Rows** | 418 / 410 | **0 / 1\*\*** | 12 / 53 -> **0 / 0** |
| **Mean Fill % / Wasted Seat-Hrs/Wk** | 60.1% / 227,469 | **87.8% / 34,562** | 73.1% -> **88.9% (`-81.3%` waste)** |

*\*Manual time-only % reflects post-publication student self-selection in Banner plus unroomed/over-stuffed sections. \*\*Single New_UniTime over-cap row is `PT BS341 Lec 1` (`277` cap in `275`-seat `PH 116 TH PH`, `+2` seats / `0.7%`).*

---

## 3. Transparent Caveats & High-ROI Phase-2 Recommendations
1. **Surgical Fix for `HST (13)` 2nd-Year Medical Lab Cohort (`MLT.202`):** `196` of `HST`'s `447` clashes stem from single-section `MLT.202 Lec 1` (`SUN 15:00`) overlapping core co-requisites (`MLT.201` / `MLT.203`). Splitting `MLT.202` into 2 sections or adding a `Block` curriculum reservation lifts `HST` conflict-free % from `86.4%` to **`>96%`**.
2. **Tag Hybrid/Online University Requirement Sections Explicitly:** `COMP101` (Medicine: `1,182` reg vs `550` physical seats), `UENGL101` (Dentistry: `345` reg vs `60` physical seats), and `ENGL098` (Pharmacy: `224` reg vs `50` physical seats) only imported their in-person subsets into UniTime; tagging online sections cleanly lifts real-room seated % above **`96%`** campus-wide.
3. **Standardize Banner `COLL_CODE` for Nursing (`06` -> `12`) & `RPROT301` (`00` -> `01`):** Banner `SSBSECT` still tags Nursing sections as `COLL_CODE=6` while `SGBSTDN` student records use `12`; aligning Banner section ownership prevents downstream reporting gaps.
