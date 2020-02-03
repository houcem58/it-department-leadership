# 07 — Lessons Learned

**Period:** 2017–2020  
**Context:** End-of-tenure retrospective on 3 years running the IT department. Written with the benefit of hindsight and subsequent roles in enterprise programme management and AI platform leadership.

---

## What Worked Well

### 1. The 60/40 capacity split was the right model

Protecting 60% of team capacity for transformation and 40% for operations sounds rigid, but it was the only way to prevent operational drag from consuming all improvement capacity. Without the explicit split, urgent operational tickets would crowd out every planned initiative. Every week the split was challenged by something "urgent" — holding the line was one of the harder management calls.

**In retrospect:** The ratio is probably right for a department in reactive mode transforming toward proactive management. I'd apply the same model again, and make it explicit from Day 1 rather than implementing it 3 months in.

### 2. Starting with change control had the highest ROI

The biggest pain point on arrival was uncontrolled changes causing outages. Implementing change control in Month 1 — before the budget analysis, before the infrastructure redesign — had immediate, visible impact. Engineers initially resisted it, but after the first change request that caught a misconfiguration before it reached production, resistance dropped.

**In retrospect:** The sequence matters. Tackle the highest-pain governance gap first. In operational IT, that is almost always change control.

### 3. Tying training to delivery created better ROI

Training budget that exists independently of delivery tends to be used for credentials with no immediate application. Tying ITIL training to the service desk transformation and VMware training to the virtualisation project meant engineers applied learning within weeks. Retention and motivation were visibly higher than training for its own sake.

**In retrospect:** I'd apply this principle more systematically. By 2019 I had formalised it as a policy: training proposals must specify which active initiative they support.

### 4. The vendor renegotiation approach was replicable

The method worked: tier vendors by strategic value (Tier 1 = business-critical, Tier 2 = important, Tier 3 = commodity), benchmark Tier 3 contracts aggressively, and use the benchmarking data as leverage even if you don't intend to switch. Vendors responded. Three contract renewals saved €26,500/year — not because we switched, but because we demonstrated we had researched alternatives.

**In retrospect:** I would start the vendor tiering exercise earlier — in Year 1, not Year 2. The data takes time to collect, and the savings compound.

---

## What I'd Do Differently

### 1. Involve engineers in governance design earlier

Change control and the patch management process were designed largely by me and then rolled out to the team. Both were initially resisted. The asset register — which I designed collaboratively with the infrastructure engineer — was adopted immediately. The pattern is clear in retrospect.

**What I'd change:** Co-design governance processes with the people who will operate them. The process may be less clean, but adoption will be significantly faster.

### 2. Start measuring SLA from Day 1

The SLA framework was defined in 2017 Q3 but SLA tracking didn't begin until 2018 Q1 — there was a 6-month gap. During that time, the SLA existed on paper but had no operational effect. SLA compliance at 2018 Q1 baseline was 72%, which may have been worse than 2017 (we don't know because we weren't measuring).

**What I'd change:** Define the metric, instrument the measurement, and start tracking before announcing the SLA. A metric without a baseline is a policy statement.

### 3. Automate the asset inventory from the start

The asset register was initially built manually by walking the floor and cataloguing devices. It took 3 months and was immediately outdated as devices were added. In 2019 we added automated network scanning (Nmap + manual reconciliation). The manual approach was necessary given the initial state, but I could have accelerated the automation.

**What I'd change:** Accept a less complete initial inventory in exchange for an automated process that keeps it current from Week 1.

### 4. On-call was formalised too late

On-call rotation was informal for the first 18 months. The most available or most senior person handled P1s. This created burnout (always the same two people) and resentment. Formal rotation with explicit compensation was introduced in 2019 Q1.

**What I'd change:** Formalise on-call in the first quarter. The discomfort of the conversation about compensation and rotation is much smaller than the long-term cost of informal on-call on team morale.

---

## Key Decisions in Retrospect

| Decision | What I decided | Would I decide the same? |
|---|---|---|
| Implement change control before SLA | Yes — change control first | Yes. Governance of change has higher immediate ROI than governance of service |
| Consolidate to single virtualisation platform (VMware) | Yes — standardise on one platform | Yes, with the caveat that vendor lock-in risk should be evaluated explicitly |
| Renegotiate vendor contracts rather than switch | Yes — use competitive benchmarking as leverage | Yes, for Tier 1/2 vendors. For Tier 3 commodities I'd consider switching more readily |
| 60/40 capacity split | Yes — protect transformation capacity | Yes. The number matters less than the explicit commitment |
| Hold budget variance review monthly (not quarterly) | Yes — monthly cadence caught issues early | Yes, especially in Year 1 when baseline data is being established |

---

## Transferable Principles

These principles shaped my approach in subsequent roles (enterprise programme management, AI platform leadership):

1. **Sequence matters.** Fix the highest-pain gap first, even if it is not the most strategic gap. Early wins build trust and create space for harder changes later.

2. **Measure before you announce.** Never announce a target without already measuring the baseline. A SLA announced without measurement is a commitment you cannot track.

3. **Governance is only as good as its adoption.** A policy that exists on paper but not in practice is worse than no policy — it creates false confidence. Adoption requires co-design.

4. **Budget reduction is not the same as cost cutting.** 30% cost reduction was achieved without reducing service quality or headcount. Every saving came from eliminating waste: redundant infrastructure, unused licences, unreviewd contracts. The analysis required data (asset register, contract inventory); without data, you are guessing.

5. **On-call informal = on-call unfair.** Informal on-call always concentrates on the same people. Formalise it early, compensate it explicitly.
