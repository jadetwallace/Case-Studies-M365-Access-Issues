# Case Study: Microsoft 365 Incident Resolution & RCA
> **Focus:** Root Cause Analysis, ITIL-aligned Incident Management, and Process Hardening.

## 1. Executive Summary
This case study documents the resolution of a recurring high-priority access issue within a Microsoft 365 tenant. By shifting from reactive "ticket-closing" to proactive **Root Cause Analysis (RCA)**, I identified a systemic synchronization failure in group-based permissions. 

**Outcome:** Achieved a 100% reduction in recurrence for the affected department and developed an operational playbook to standardize future troubleshooting.

---

## 2. Incident Summary
* **Environment:** Microsoft 365 (Exchange, Teams, SharePoint)
* **Issue Type:** Recurring User Access / Persistent Permission Loss
* **Priority:** High (Direct impact on daily operations)
* **Initial Status:** Three "resolved" tickets re-opened within a 10-day window.

---

## 3. Incident Timeline
| Day | Status | Action Taken |
| :--- | :--- | :--- |
| **Day 1** | Initial Report | User lost access to Teams/SharePoint. Performed standard permission reset. |
| **Day 5** | Recurrence | Symptoms returned. Applied temporary fix; verified immediate access. |
| **Day 10** | **Investigation** | Linked 3 separate tickets; escalated to "Recurring Problem" status. |
| **Day 11** | **Resolution** | Identified group policy sync misalignment. Applied permanent fix. |

---

## 4. Problem Analysis & Root Cause
### The "Loop"
Initial troubleshooting focused on the symptoms (loss of access) rather than the source. Each time the system performed a background synchronization, the "manual fix" was overwritten by a misaligned group policy.

### The Root Cause
* **Inconsistent Group Assignments:** Permission updates were applied to the application level but not reflected in the core Security Group.
* **Sync Latency:** A misalignment between the Identity Provider (IdP) and the M365 Service Principal caused persistent permission degradation.

---

## 5. Outcome & Process Improvement
* **Stability:** Zero reported incidents from the user over a 30-day follow-up period.
* **Documentation:** Created a standardized **Incident Playbook** (see below) to assist the Service Desk in identifying sync-related issues earlier.
* **Efficiency:** Reduced average "Time to Resolve" for similar issues by an estimated 40% through pattern recognition training.

---

## 6. Skills Demonstrated
* **M365 Administration:** (Teams, SharePoint, Exchange Online)
* **Identity Access Management (IAM):** Group-based access control and policy auditing.
* **Analytical Rigor:** Root Cause Analysis (RCA) and ITIL Problem Management.
* **Communication:** Technical documentation and cross-functional reporting.

---

## 7. Operational Playbook (Standard Operating Procedure)
*Standardized steps for handling suspected recurring M365 access issues.*

### **Phase 1: Triage**
* [ ] Check ticket history for the user over the last 14 days.
* [ ] Verify if the issue affects **all** M365 apps or a specific subset (e.g., just Teams).

### **Phase 2: Deep Dive Investigation**
1.  **Validate Group Membership:** Ensure the user is a member of the correct Security/M365 Group.
2.  **Verify Cross-System Consistency:**
    * Compare permissions in the **Azure AD / Entra ID** portal vs. the **Teams Admin Center**.
    * Check for "hidden" SharePoint Site Collection permissions that may override group settings.

### **Phase 3: Final Resolution**
* [ ] Re-apply the policy at the **Group level**, not the User level.
* [ ] Force a manual sync or wait for a full cycle (30–60 mins).
* [ ] Request the user to perform a "hard logout" and sign back in to refresh tokens.

---

### 8. Key Takeaways
> "A ticket closed without a known root cause is a ticket that will eventually return. Efficiency is found in the analysis, not just the action."
