# 04 — Budget & Vendor Management

Achieving 30% operational cost reduction over 3 years without reducing service quality. This section documents the approach, the levers used, and the evidence.

---

## Budget Management Philosophy

IT departments in operational organisations often treat budget as a constraint to manage rather than a lever to optimise. My approach: treat the IT budget as a P&L, not a cost centre. Every line item should have a clear service it enables and a cost-per-unit of that service.

This framing has two practical consequences:
1. **Unused capacity is visible** — a server running at 8% utilisation has an implicit cost-per-workload that can be quantified and challenged
2. **Vendor contracts have a benchmark** — "we've always paid this" is not a reason; market rate is the reason

---

## Cost Reduction: The Three Levers

### Lever 1 — Infrastructure consolidation (largest impact)

The virtualisation and data centre consolidation programme (Initiative 2 + 5) enabled decommissioning 12 physical servers. Each physical server carried:
- Hardware maintenance cost: ~€2,400/year
- Power and cooling (estimated): ~€800/year
- Physical space / hosting: ~€600/year
- **Total per server: ~€3,800/year**

12 servers decommissioned × €3,800 = **~€45,600/year saving**

This was the single largest cost lever. The saving funded part of the virtualisation infrastructure investment in Year 1, then became net positive from Year 2.

### Lever 2 — Vendor contract renegotiation

All major vendor contracts (hardware maintenance, software licences, hosting, support) were allowed to auto-renew without renegotiation since 2014. In 2019, I benchmarked every contract:

| Contract | Previous annual cost | Renegotiated cost | Saving | Method |
|---|---|---|---|---|
| Primary hosting vendor | Baseline | -22% | ~€12,000 | Competitive quotes from 2 alternatives |
| Hardware maintenance (2 vendors) | Baseline | -15% avg | ~€6,500 | Extended contract term in exchange for discount |
| Enterprise software (main vendor) | Baseline | -8% | ~€3,200 | Licence consolidation + 3-year term |
| ISP (internet + MPLS links) | Baseline | -18% | ~€4,800 | New provider for MPLS; renegotiated internet |

**Total vendor renegotiation saving: ~€26,500/year**

**Process used:** For each vendor, I prepared a competitive benchmark using market rates from 2–3 alternatives. I always had a credible alternative before entering negotiation. Vendors who would not negotiate competitively were replaced (MPLS provider) or had scope reduced.

### Lever 3 — Licence optimisation

Software licence audit in 2019 (using GLPI CMDB + vendor portal):

| Finding | Licences | Annual saving |
|---|---|---|
| Unused software licences (not assigned to any user) | 23 | ~€8,200 |
| Over-licensed: edition higher than required features | 8 | ~€3,100 |
| Duplicate tools (2 tools serving same purpose) | 1 suite retired | ~€4,800 |

**Total licence optimisation saving: ~€16,100/year**

---

## Total Cost Reduction Summary

| Lever | Annual saving |
|---|---|
| Infrastructure consolidation | €45,600 |
| Vendor contract renegotiation | €26,500 |
| Licence optimisation | €16,100 |
| **Total** | **~€88,200/year** |

**vs. 2017 baseline:** 30% reduction in operational IT budget.

The saving was achieved without: reducing headcount, degrading service levels, or deferring maintenance. Service desk SLA compliance improved from 72% to 94% over the same period. Infrastructure availability improved from 96% to 99.3%.

---

## Vendor Management Framework

After the 2019 renegotiation, I implemented a vendor management framework to prevent contract drift from recurring:

### Vendor tiering

| Tier | Criteria | Review frequency | Owner |
|---|---|---|---|
| **Strategic** | >€10,000/year or operationally critical | Quarterly + annual contract review | Department Head |
| **Operational** | €2,000–€10,000/year | Annual contract review | Infrastructure Lead |
| **Transactional** | <€2,000/year | Annual audit | Systems Engineer |

### Contract review calendar

All contracts entered into a review calendar 3 months before renewal date. No contract auto-renewed without a review. Each review answered:
1. Are we using what we're paying for? (licence utilisation check)
2. Is the price at or below market rate? (benchmark check)
3. Is there a credible alternative? (competitive assessment)
4. Should we renegotiate, replace, or accept? (recommendation to Director if >€10k)

### Supplier performance scorecard (strategic vendors)

Reviewed quarterly for strategic vendors:

| Dimension | Metric | Target |
|---|---|---|
| SLA compliance | % of SLA commitments met | ≥ 95% |
| Incident response | Response within contracted time | ≥ 95% |
| Account management quality | Response to queries | ≤ 24h |
| Value evolution | Features/capacity delivered vs. contract | Improving or stable |

Vendors consistently below target were first given a written performance notice. One vendor was replaced during 2019–2020 (MPLS provider, response time SLA persistently missed).
