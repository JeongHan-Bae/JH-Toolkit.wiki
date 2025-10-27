# 🧭 Project Roadmap

[→ Jump to **LTS Availability Table**](#-lts-availability-table)

---

## 📅 Overview

The official roadmap record begins in **September 2025**.
Earlier development stages (prior to this date) are regarded as *early-phase evolution* and do not follow the formal roadmap structure.

---

### **Before September 2025**

* **1.2.x-LTS** and **1.3.x-LTS** branches were maintained concurrently.
* These versions represented the first long-term-support stages for the toolkit.

---

### **September 2025**

* **1.3.3-dev** branch introduced with a major internal structural adjustment.
* Architectural changes were extensive across all modules.
* Simultaneously, **1.4.0-dev** branch development began, aiming for the next-generation structure.

---

### **October 2025**

* **1.3.3-dev** merged into `main` and released (**tag `JH-Toolkit-1.3.3`**).
* This marks **the final mainline release** of the 1.3.x series.
* From this point on, all 1.3.x updates are derived from a dedicated long-term support base.

---

### **Late October 2025**

* **1.3.4-LTS** focuses exclusively on **pod module enhancement and stability improvement**.
* The pod subsystem is now regarded as **stable and production-ready**.
* Its results are synchronized into **1.4.0-dev** to ensure forward compatibility.
* The **1.3.x-support-dev** branch is established as the *central development base* for all future 1.3.x updates.

  * It is cloned from the `1.3.3` release state.
  * All subsequent 1.3.x releases (1.3.4, 1.3.5, …) originate from this branch.
  * When preparing a specific release, a dedicated branch (e.g. `1.3.4-dev`) is created to:

    * Update version metadata and CI configurations.
    * Apply release-specific tagging and documentation updates.
    * Merge back into `1.3.x-LTS` upon release.
  * This mechanism guarantees that **changes from 1.3.x-support-dev remain conflict-free** with both
    **1.3.x-LTS** and **1.4.0-dev / 1.4.x-LTS**.
  * `1.3.x-support-dev` will remain active until the 1.3.x line enters the *Maintenance phase* (hotfix-only).

---

### **November 2025**

* The **1.3.5-dev** cycle begins, developed in **parallel with 1.4.0-dev**.
* **1.3.5** focuses on **`jh::ranges` enhancements**, including:

  * Strengthening the `<jh/views>` utilities.
  * Introducing the new `<jh/ranges_ext>` extension layer.
* Consistency rules for 1.3.x are enforced:

  * No new test units will be introduced.
  * Existing test names remain unchanged to avoid Makefile or CI conflicts with 1.4.0+.
  * New feature tests will be appended at the end of existing suites to preserve compatibility.

---

### **Late 2025 → Early 2026**

* Target release for **1.4.0**, followed by the creation of the **1.4.x-LTS** branch.
* At this stage:

  * **1.3.x** enters *stabilization*, continuing as LTS with maintenance and minor enhancements.
  * **1.2.x-Maintenance** transitions to **1.2.x-EOL** (End of Life).
  * **1.1.x** and **1.0.x** remain archived as historical milestones (tags retained).
* During the late 1.4.x lifecycle (when 1.3.x is ready to enter the Maintenance phase),
  test suites will be **refactored and split** to improve modular clarity —
  separating legacy compatibility tests from next-generation units.

---

## 📊 LTS Availability Table

| Period                    |                     Active Development Branches                      | LTS Branches          | Maintenance / EOL Notes                                                 |
|:--------------------------|:--------------------------------------------------------------------:|:----------------------|:------------------------------------------------------------------------|
| **≤ Aug 2025**            |                        1.2.x-dev · 1.3.x-dev                         | 1.2.x-LTS · 1.3.x-LTS | Early dual-LTS phase                                                    |
| **Sep 2025**              |                        1.3.3-dev · 1.4.0-dev                         | 1.2.x-LTS · 1.3.x-LTS | 1.3.3-dev introduces structural overhaul                                |
| **Oct 2025**              |             1.3.3-dev → release (tag `JH-Toolkit-1.3.3`)             | 1.3.x-LTS (active)    | 1.3.3 is the final mainline 1.3.x release                               |
| **Late Oct 2025**         |            1.3.4-LTS (pod refinement, stable) · 1.4.0-dev            | 1.3.x-LTS             | pod finalized; changes synchronized to 1.4.0                            |
| **Nov 2025 – Early 2026** | 1.3.5-dev (ranges/views extensions) · 1.4.0-dev (next-gen structure) | 1.3.x-LTS · 1.4.x-LTS | 1.3.x-support-dev remains active (until 1.3.x enters Maintenance phase) |
| **Late 2026 onward**      |                              1.4.x-dev                               | 1.3.x-LTS · 1.4.x-LTS | 1.2.x EOL · 1.1.x / 1.0.x archived                                      |

---

> 🕓 *This roadmap may evolve with development priorities,
> but all LTS transitions and synchronization policies will remain consistent with the structure above.*
