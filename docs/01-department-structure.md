# 01 — Department Structure & Operating Model

## Team Composition

```
Head of IT Department (Houcem Hammami)
│
├── Infrastructure Engineer × 2
│   Servers, networking, virtualisation, storage, backups
│
├── Systems Engineer × 2
│   Enterprise applications, OS administration, integrations
│
├── Software Engineer × 1
│   Internal tooling, custom integrations, reporting automation
│
└── IT Support × 3
    Service desk, user support, hardware, asset management
```

**Total: 8 IT professionals + 1 Department Head**

The department was responsible for: all IT infrastructure for the division, enterprise application support and upgrades, software development for internal tools, and the IT service desk.

---

## The Operational vs. Transformation Tension

The fundamental challenge of leading an IT department in an operational organisation is that the same team is expected to **keep existing systems running** (non-negotiable, 24/7) and **deliver transformation** (strategic, multi-month, complex).

Without a structured approach, transformation work gets squeezed out by operational demands every time — because operational failures have immediate, visible consequences, while transformation delays are invisible until they become crises.

The solution I implemented: a **capacity split enforced in sprint planning.**

| Capacity bucket | % allocation | What it covers |
|---|---|---|
| Operational support | 40% | Incidents, service requests, scheduled maintenance, on-call |
| Transformation delivery | 60% | Digitalisation initiatives, infrastructure redesign, process improvement |

This was agreed with the Director at the start of each planning quarter. It gave the team permission to protect transformation capacity — without it, every urgent operational request would consume everything.

**Rule:** Operational incidents can pull from transformation capacity (emergencies happen). The reverse is never true — transformation work cannot delay incident response.

---

## Roles and Responsibilities

### Infrastructure Engineers (×2)

- Availability: primary owners of the ≥99% uptime SLA
- Capacity planning: monthly review of server, storage, and network utilisation
- Backup and recovery: weekly backup validation; quarterly DR test
- Vendor: primary contact for infrastructure hardware and hosting vendors

### Systems Engineers (×2)

- Enterprise application lifecycle: patching schedule, version management, EOL planning
- Integration management: API and data flow between enterprise applications
- Security: OS hardening, patch compliance, access review
- Transformation: owned the enterprise application modernisation initiatives

### Software Engineer (×1)

- Internal tooling development: reporting automation, process digitisation
- Integration scripting: ETL between applications where no connector existed
- Service desk tool customisation

### IT Support (×3)

- Service desk: triage, first-line resolution, escalation to L2/L3
- Asset management: hardware register, licence tracking, end-of-life schedule
- On-call rotation: one support engineer on-call each week

### My role as Head of IT

| Responsibility | Cadence |
|---|---|
| Team 1:1s | Weekly (30 min each) |
| Departmental planning | Sprint planning every 2 weeks |
| IT governance committee | Monthly |
| Director reporting | Monthly status report |
| Vendor management | Monthly (strategic vendors); as-needed (others) |
| Budget review | Monthly P&L review vs. allocation |
| Hiring and headcount | As needed (1 hire over 3 years) |
| Security and audit | Quarterly security review; annual audit |
| Transformation steering | Weekly during active initiatives |

---

## Department Operating Model

### Service desk SLA

| Priority | Definition | Response | Resolution |
|---|---|---|---|
| P1 | System down, all users affected | 15 min | 4 hours |
| P2 | System degraded, key users affected | 1 hour | 8 hours |
| P3 | Single user issue, workaround exists | 4 hours | 2 business days |
| P4 | Service request (non-incident) | 1 business day | 5 business days |

SLA compliance at handover (2020): **94%** (from 72% baseline in 2017).

### Change control

All changes to production systems go through the change control process introduced in 2018:

1. **Request:** Change Request submitted by engineer
2. **Assessment:** Risk and impact assessed (Standard / Major / Emergency categories)
3. **Approval:** Standard changes: Department Head; Major changes: IT Governance Committee
4. **Implementation:** Change window (standard: weekends; emergency: any time with post-hoc review)
5. **Verification:** Post-change confirmation and update to CMDB

Before formal change control: ad-hoc changes caused 60% of P1 incidents. After implementation: change-related incidents reduced to <10%.
