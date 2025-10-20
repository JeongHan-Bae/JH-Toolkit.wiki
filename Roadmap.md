# 🧭 Project Roadmap

[-> Jump to **LTS Availability Table**](#-lts-availability-table)

---

## 📅 Overview

The official roadmap record begins in **September 2025**.  
Earlier development stages (prior to this date) are regarded as *early-phase evolution* and do not follow the formal roadmap structure.

### **Before September 2025**
- **1.2.x-LTS** and **1.3.x-LTS** branches were maintained concurrently.
- These versions represented the first long-term-support stages for the toolkit.

### **September 2025**
- **1.3.3-dev** branch introduced with a major internal structural adjustment.
- Architectural changes were extensive across all modules.
- Simultaneously, **1.4.0-dev** branch development began, aiming for the next-generation structure.

### **October 2025**
- **1.3.3-dev** merged into `main` and prepared for release (**tag `JH-Toolkit-1.3.3`**).
- Upon release:
    - **1.2.x-LTS** transitioned to **1.2.x-Maintenance**,  
      meaning no new features or redesigns—only *hotfixes* for critical issues.
    - Due to architectural divergence, **1.2.x** and **1.3.x** can no longer be co-maintained.

### **November 2025**
- Parallel development continues on **1.3.4-dev** and **1.4.0-dev**.
- If **1.3.4-dev** demonstrates stability, its updates will be directly synchronized into **1.4.0** before the 1.3.4 release.

### **Late 2025 → Early 2026**
- Target release for **1.4.0**, followed by the creation of the **1.4.x-LTS** branch.
- This marks the beginning of **1.3.x** ↔ **1.4.x** concurrent maintenance.
- At this stage:
    - **1.2.x-Maintenance** becomes **1.2.x-EOL** (End of Life).
    - **1.1.x** and **1.0.x** tags remain archived as historical milestones,  
      but their GitHub release entries will be removed (tags retained as evolution markers).

---

## 📊 LTS Availability Table

| Period                    |                                 Active Development Branches                                  | LTS Branches          | Maintenance / EOL Notes                  |
|:--------------------------|:--------------------------------------------------------------------------------------------:|:----------------------|:-----------------------------------------|
| **≤ Aug 2025**            |                                    1.2.x-dev · 1.3.x-dev                                     | 1.2.x-LTS · 1.3.x-LTS | Early dual-LTS phase                     |
| **Sep 2025**              |                                    1.3.3-dev · 1.4.0-dev                                     | 1.2.x-LTS · 1.3.x-LTS | 1.3.3-dev introduces structural overhaul |
| **Oct 2025**              |                         1.3.3-dev → release (tag `JH-Toolkit-1.3.3`)                         | 1.3.x-LTS (ready)     | 1.2.x-LTS → Maintenance                  |
| **Nov 2025 – Dec 2025**   |                                    1.3.4-dev · 1.4.0-dev                                     | 1.3.x-LTS             | 1.3.4 updates synchronized into 1.4.0    |
| **Early 2026 → Mid 2026** | 1.3.4-dev → release (tag `JH-Toolkit-1.3.4`)<br>1.4.0-dev → release (tag `JH-Toolkit-1.4.0`) | 1.3.x-LTS · 1.4.x-LTS | Start of dual-LTS era                    |
| **Late 2026 onward**      |                            1.4.x-dev · (future 1.5.x-dev planned)                            | 1.3.x-LTS · 1.4.x-LTS | 1.2.x EOL · 1.1.x / 1.0.x archived       |

---

> 🕓 *This roadmap is subject to revision as development priorities evolve,  
> but structural milestones and LTS transitions will follow the schedule above.*