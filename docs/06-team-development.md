# 06 — Team Development

Managing an 8-person team in an operational environment where every person is also on-call, running a service desk, and expected to deliver transformation. Burnout is a real risk. Stagnation is a real risk. This section documents what I did about both.

---

## Starting Point (2017)

When I took over the department:
- No formal 1:1s existed — engineer feedback happened only during incidents or annual reviews
- Training budget had not been used in 18 months
- Two engineers had not had a performance conversation in over 2 years
- Career paths were unclear — most engineers saw "Head of IT" as the only step up and had no plan to get there
- Team morale: low (evidenced by 2 resignations in the 18 months before my arrival)

**Outcome after 3 years:** 0 involuntary departures. 1 voluntary departure (engineer relocated for personal reasons). 3 engineers promoted or expanded in scope within the department.

---

## 1:1 Programme

Introduced weekly 30-minute 1:1s for all 8 direct reports in Month 1.

**What changed:**
- Problems surfaced in 1:1s within 2 weeks that had been festering for months (workload imbalance between the 2 infrastructure engineers; unacknowledged on-call fatigue in the support team)
- Performance feedback moved from annual to continuous — no annual review conversation was a surprise after Month 3
- Engineers started bringing ideas in 1:1s within 6 months (service desk knowledge base proposal came from a support engineer in a 1:1, not from me)

---

## Training and Certification

**Training budget:** Negotiated a formal training allocation from the Director in 2018 (previously: informal, often unused).

| Year | Training delivered | Engineers |
|---|---|---|
| 2018 | ITIL Foundation (3 engineers) · VMware vSphere admin (2) | 5 |
| 2019 | ITSM tooling (GLPI) for all support staff · Security awareness (all 8) | 8 |
| 2020 | Linux administration (1 engineer) · Python scripting for automation (2) | 3 |

**Total certifications obtained by the team: 9 across 3 years.**

**Approach:** Training was tied to initiative delivery, not abstract CPD. The VMware training preceded the infrastructure redesign. The ITSM tooling training preceded the service desk transformation. Engineers saw the immediate application — engagement was higher than when training was disconnected from work.

---

## On-Call and Sustainability

With a small team responsible for 24/7 infrastructure availability, on-call fatigue was a chronic risk.

**Problems found in 2017:**
- On-call rotation was informal — 2 engineers were effectively always on-call
- No limit on call-out frequency; some engineers had been called out 3+ nights in the same week
- No compensation or time-off-in-lieu process
- Alert noise: monitoring fired false positives frequently, causing alert fatigue

**Changes made:**
- Formalised rotation: weekly rotation, documented in advance, everyone in the rotation
- Alert quality: deduplicated and tuned monitoring alerts — alert volume reduced by 60% (fewer interruptions per engineer)
- TOIL (Time Off In Lieu): formal TOIL recording introduced; Director approved TOIL for out-of-hours callouts
- P1 on-call limit: no engineer on-call for more than 2 consecutive weeks without a break

**Outcome:** 0 burnout-related departures. On-call reported as "manageable" or better in team surveys by 2019.

---

## Career Development

Each engineer had a development conversation in 1:1 within their first month, structured around:
- Where do you want to be in 3 years?
- What's the gap between here and there?
- What can we do in the next 6 months to close part of that gap?

**Outcomes for the team across 3 years:**

| Engineer | 2017 role | 2020 role / trajectory |
|---|---|---|
| Infrastructure Eng 1 | Junior Infrastructure | Senior Infrastructure; took over HA design in Initiative 2 |
| Infrastructure Eng 2 | Infrastructure | Infrastructure Lead; managed VMware estate independently |
| Systems Eng 1 | Systems | Led Initiative 3 (app modernisation) end-to-end |
| Systems Eng 2 | Systems | Promoted to Systems Lead; expanded scope to cover security baseline |
| Software Eng | Software | Extended scope to data automation (ETL scripting for Initiative 5) |
| Support Eng 1 | Support | Proposed and led knowledge base initiative; grew into L2 support |
| Support Eng 2 | Support | Trained as backup for infrastructure monitoring |
| Support Eng 3 | Support | Remained in support; improved SLA compliance owning P3/P4 queue |

**3 scope expansions / promotions in 3 years from an 8-person team without adding headcount.**

---

## What I Would Do Differently

1. **Start 1:1s on Day 1, not Month 1** — I waited 2 weeks to "learn the landscape." The problems I found in Month 1 1:1s had already been problems for months; they could have been surfaced faster.
2. **Formalise the on-call rotation before the first incident, not after** — I formalised it after hearing about fatigue in a 1:1 in Month 2. Should have been Week 1.
3. **Tie training to delivery explicitly from the start** — it took until 2019 for engineers to see the pattern. State it explicitly in the development conversation.
