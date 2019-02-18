# 02 — Digital Transformation Portfolio

Five digital transformation initiatives delivered between 2017 and 2020. All delivered by an 8-person IT team running at 60% transformation capacity while maintaining full operational support.

---

## Initiative 1 — IT Governance Implementation ✅

**Year:** 2017–2018 (first priority — everything else depends on it)  
**Lead:** Houcem Hammami  
**Team involved:** All 8 (process, not project — embedded in daily work)

**Problem:** No formal IT governance existed. Changes were made to production systems without review. No asset register. No SLAs. No audit trail. This was the root cause of the 96% availability baseline and 72% service desk SLA compliance.

**What was implemented:**

| Governance element | Before | After |
|---|---|---|
| Change control | None — ad-hoc changes | Formal CR process, 3 categories, approval workflow |
| Asset register | Informal spreadsheet | CMDB covering 100% of hardware and software assets |
| SLA framework | No formal SLAs | P1–P4 SLA matrix, measurement, and monthly reporting |
| IT audit | Never performed | Quarterly internal audit; annual external audit |
| IT security baseline | No formal standard | CIS Controls Level 1 baseline adopted and enforced |

**Outcomes:**
- Change-related P1 incidents: from ~60% of all P1s to <10%
- Asset licence compliance: from unknown (audit risk) to 100% tracked
- Service desk SLA compliance: 72% → 94% by end of 2018

---

## Initiative 2 — Infrastructure Redesign ✅

**Year:** 2018–2019  
**Lead:** Infrastructure Engineering Lead (under Houcem's oversight)  
**Team involved:** 2 Infrastructure Engineers, 1 Systems Engineer

**Problem:** Single-point-of-failure infrastructure. Key servers with no redundancy. Backup process untested. Infrastructure availability averaging ~96% — unacceptable for operational continuity.

**Approach:**
- Infrastructure audit: full mapping of SPOF (single points of failure) across all systems
- Virtualisation: 80% of workloads migrated to hypervisor (VMware) — enabling rapid failover and snapshot-based recovery
- High-availability pairs: critical services (domain controller, file server, application servers) moved to active-passive HA
- Backup redesign: 3-2-1 backup policy implemented; weekly restore tests; quarterly full DR simulation
- Monitoring: Nagios-based monitoring for all critical services; alert → on-call within 5 min

**Outcomes:**
- Infrastructure availability: **96% → 99.3%** sustained
- Recovery time objective (RTO): worst case 4 hours → worst case 45 minutes (tested)
- Recovery point objective (RPO): daily → 4-hour RPO for critical systems
- Backup restore success rate: 100% (quarterly tests, 3-year track record)

---

## Initiative 3 — Enterprise Application Modernisation ✅

**Year:** 2018–2019  
**Lead:** Systems Engineering Lead  
**Team involved:** 2 Systems Engineers, Software Engineer

**Problem:** 3 enterprise applications running on end-of-life (EOL) platforms — no vendor support, security patching stopped, integration brittleness increasing. One application on Windows Server 2008 R2 (EOL January 2020).

**Approach:**
- EOL risk register: all applications and OS versions mapped to EOL dates; business impact assessed
- Priority ranking: Windows Server 2008 R2 app was P1 (EOL 6 months away at discovery)
- Migration options evaluated per application: upgrade in-place / migrate to new platform / replace with modern alternative / retire
- 2 applications retired (replaced by vendor SaaS); 1 application migrated to supported Windows Server 2019

**Outcomes:**
- EOL applications in production: 3 → 0
- Security risk from unpatched EOL systems: eliminated
- Licence cost impact: SaaS replacements cost 15% less annually than on-premise licences + maintenance
- Application integration stability: integration failure rate reduced by 40% after migrations

---

## Initiative 4 — Service Desk Transformation ✅

**Year:** 2019  
**Lead:** Houcem Hammami (direct ownership)  
**Team involved:** 3 Support engineers + Systems Engineer (tooling)

**Problem:** Service desk operating on email + spreadsheet. No ticket tracking. No SLA visibility. Resolution times inconsistent. User satisfaction low. Support engineers had no visibility of their own workload.

**What was implemented:**
- **ITSM tooling:** Deployed open-source ITSM platform (GLPI) — categorisation, assignment, SLA tracking, escalation, reporting
- **Knowledge base:** 47 articles written (top recurring issues documented — reduced repeat tickets by 30%)
- **Self-service portal:** Basic user portal for P3/P4 requests — support engineers focused on P1/P2
- **SLA dashboards:** Real-time SLA compliance visible to department head and team
- **On-call rotation:** Formalised — one support engineer on-call per week; escalation path to infrastructure for P1

**Outcomes:**
- Ticket resolution time: **reduced by 35%** (baseline: avg 3.2 days, post: avg 2.1 days)
- SLA compliance: 72% → **94%**
- User satisfaction: not formally measured pre-2019; post-2019 quarterly survey: 4.1/5 average
- Repeat ticket reduction: **30%** (knowledge base self-service effect)

---

## Initiative 5 — Data Centre Consolidation & Cost Reduction ✅

**Year:** 2019–2020  
**Lead:** Houcem Hammami (budget ownership)  
**Team involved:** 2 Infrastructure Engineers

**Problem:** IT infrastructure spread across 2 physical locations with redundant hardware, overlapping vendor contracts, and maintenance agreements that had not been renegotiated since 2014.

**Approach:**
1. **Infrastructure audit:** Full asset inventory with cost-per-unit analysis
2. **Utilisation analysis:** 40% of server capacity running below 15% utilisation
3. **Consolidation plan:** Virtualisation (Initiative 2) enabled workload consolidation — decommissioned 12 physical servers
4. **Vendor renegotiation:** All major contracts benchmarked against market rates; renegotiated with 3 vendors
5. **Licence optimisation:** Application licence audit identified 23 unused licences; reclaimed and reallocated or cancelled

**Outcomes:**
- Physical servers decommissioned: 12 (replaced by VMs on consolidated hardware)
- Hosting: consolidated from 2 locations to 1 (secondary site retained as DR only)
- Operational cost reduction: **30%** vs. 2017 baseline
- Vendor contract savings: largest single contract reduced 22% after competitive benchmarking
- Licence savings: 23 unused licences reclaimed; annual saving of approximately €18,000

---

## Portfolio Summary

```mermaid
gantt
    title Digital Transformation Portfolio — 2017–2020
    dateFormat YYYY-MM
    axisFormat %Y

    section Governance
    IT Governance Implementation   :done, i1, 2017-06, 18M

    section Infrastructure
    Infrastructure Redesign        :done, i2, 2018-03, 15M

    section Applications
    Application Modernisation      :done, i3, 2018-09, 12M

    section Service Desk
    Service Desk Transformation    :done, i4, 2019-01, 9M

    section Cost Reduction
    Data Centre Consolidation      :done, i5, 2019-06, 15M
```
