# 03 — IT Governance Framework

**Period:** 2017–2020  
**Context:** First formal IT governance implementation for this division. Prior to 2017 there was no documented change control, no asset register, and no SLA framework.

---

## Governance Objectives

When I took over the department, IT operations were reactive and undocumented:
- Changes deployed directly to production without review
- No asset register (hardware and software inventory unknown)
- No SLA agreement with service consumers
- IT budget allocated ad hoc without a formal request process

By 2020, the department operated with formal governance across all four areas below.

---

## 1. IT Change Control Process

### Before

Changes were applied directly by whoever had access. This caused 3 major outages in 2016 (pre-tenure) attributed to untested configuration changes.

### After: Change Request Process

```
Engineer identifies change need
        │
        ▼
Change Request (CR) form submitted
  • Description and justification
  • Risk assessment (impact if fails)
  • Rollback plan
  • Proposed maintenance window
        │
        ▼
IT Manager review (me)
  • Low risk: approve or reject within 24h
  • High risk: escalate to weekly change board (IT + Operations stakeholder)
        │
        ▼
Implementation in agreed maintenance window
        │
        ▼
Post-implementation review (within 48h)
  • Successful: CR closed
  • Partially successful or failed: incident created, rollback executed
```

### Change Categories

| Category | Definition | Approval required |
|---|---|---|
| Standard | Pre-approved recurring change (e.g., OS patching) | Pre-approved template |
| Normal | Planned change with known risk | IT Manager |
| Emergency | Unplanned; needed to restore service | Post-hoc IT Manager review |

**Outcome:** Zero major outages attributable to untested changes from 2018 to 2020 (compared to 3 in 2016).

---

## 2. IT Asset Register

### Before

No inventory. Hardware procurement was ad hoc. Software licences were over-purchased and unused.

### After

Full asset register implemented using a lightweight CMDB approach:

| Asset type | Fields tracked |
|---|---|
| Hardware (servers, workstations, networking) | Asset ID, location, owner, warranty expiry, replacement date |
| Software licences | Product, vendor, licence count, expiry, cost, usage status |
| Infrastructure dependencies | What depends on what (for impact analysis during changes) |

**Immediate outcomes from the asset register:**
- Identified 12 unused software licences → cancelled renewals → €16,100/year saving
- Identified 3 servers past warranty with no replacement plan → phased out before failure
- Enabled impact analysis for the first time: "what breaks if server X goes down?"

---

## 3. SLA Framework

### Before

IT service consumers (other departments) had no agreed service levels. Support requests were handled in arrival order with no prioritisation.

### After: Service Desk SLA

| Priority | Definition | Response time | Resolution time |
|---|---|---|---|
| P1 — Critical | Core operational system down | 30 minutes | 4 hours |
| P2 — High | Significant degradation; workaround available | 2 hours | 8 hours |
| P3 — Medium | Service impaired; non-critical | 4 hours | 2 business days |
| P4 — Low | Information request, minor issue | 1 business day | 5 business days |

**SLA performance:** Compliance improved from 72% (pre-framework, all tickets treated equally) to 94% by 2020, driven by:
1. Priority routing: P1/P2 always assigned to an available engineer immediately
2. On-call formalisation: one engineer always reachable for P1 outside business hours
3. TOIL reduction: automated 6 repetitive tasks that consumed 2.5 hours/day of P3/P4 support time

---

## 4. IT Budget Governance

### Budget request process

```
Business unit identifies IT need
        │
        ▼
Budget request submitted (Q3 of preceding year)
  • Business justification
  • Cost estimate (vendor quote required > €5,000)
  • Alternatives considered
        │
        ▼
IT Manager consolidates requests → annual IT budget proposal
        │
        ▼
Division Director approval
        │
        ▼
Procurement: competitive benchmarking for contracts > €10,000
```

### Budget tracking

Monthly budget review against actuals. Variance > 10% flagged to Director with explanation.

**Outcome:** First year with formal IT budget governance (2018) identified €28,000 in planned spending that was avoidable — all three savings (infrastructure consolidation, vendor renegotiation, licence optimisation) came directly from the budget review process revealing redundancy.

---

## 5. Compliance and Audit

### Internal audit readiness

Prior to 2017, IT had never passed an internal audit without findings. The governance framework was partly designed to address audit requirements:

- All change requests archived with decision rationale (audit trail)
- Asset register exportable for asset verification
- SLA performance data available monthly (service delivery evidence)
- Vendor contracts consolidated and accessible (procurement compliance)

**Outcome:** Clean internal audit in 2019 (first in the department's history for that division).

---

## Governance Lessons

| Lesson | What happened | What I'd do the same or differently |
|---|---|---|
| Start with change control | The most damaging gap was uncontrolled changes causing outages. Change control in Month 1 immediately reduced risk. | Same — this is the highest-impact first governance step in any operational IT environment. |
| Asset register unlocks everything else | You cannot do impact analysis, budget planning, or licence management without knowing what you have. | Same — but I would automate the inventory scan earlier. Manual collection took 3 months. |
| SLA without measurement is theatre | The first SLA framework was defined but not tracked. It only became effective when I introduced monthly SLA reports. | Different — measure from Day 1, even informally. |
| Governance can feel bureaucratic | Engineers initially resisted the change request form as overhead. | Same overall approach, but I would involve engineers in designing the process earlier to get buy-in. |
