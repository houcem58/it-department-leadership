# 05 — Infrastructure Standards

**Period:** 2017–2020  
**Context:** Standards established progressively as the infrastructure redesign programme delivered. Baseline standards did not exist at department takeover.

---

## Infrastructure Baseline at Takeover (2017)

| Area | State at takeover |
|---|---|
| Server naming | Inconsistent; some servers named after individuals who had left |
| Network documentation | Partial; 3 undocumented devices discovered during inventory |
| Backup policy | Manual, undocumented, tested rarely |
| Patch management | Ad hoc; some servers 18+ months behind on OS patches |
| Monitoring | None; failure discovered by users reporting issues |
| Incident response | Informal; no documented escalation path |

---

## Standards Implemented

### 1. Naming Conventions

Consistent naming across all managed infrastructure:

| Asset type | Convention | Example |
|---|---|---|
| Servers (physical/VM) | `[env]-[function]-[sequence]` | `prod-db-01`, `dev-app-02` |
| Network devices | `[type]-[location]-[sequence]` | `sw-fl2-01` (floor 2 switch 01) |
| Storage volumes | `[server]-[purpose]-[sequence]` | `prod-db-01-data-01` |
| Backup jobs | `[server]-[type]-[frequency]` | `prod-db-01-full-weekly` |

All names registered in the asset register with owner, location, and classification.

---

### 2. Availability and Resilience Architecture

**Availability target:** 99.3% sustained (achieved from 2018 to 2020)  
**Starting point:** ~96% (reactive management; single points of failure in 3 critical systems)

#### Changes made to reach 99.3%

| Change | Single point of failure removed | Availability contribution |
|---|---|---|
| Primary DB: added read replica + automated failover | DB server restart = 45-min downtime → <2 min | ~1.2 percentage points |
| Network: second uplink to internet provider | Provider outage = total loss → graceful degradation | ~0.6 percentage points |
| Virtualisation: critical services migrated to HA cluster | Physical server failure = unplanned outage → live migration | ~0.8 percentage points |
| Monitoring: Nagios deployment with alerting | Failure discovered by users → IT detects first | Indirectly supports all above |

**Availability = (Total minutes - Downtime minutes) / Total minutes × 100**  
Measured monthly. SLA clock includes all hours (24/7). Planned maintenance windows excluded from SLA calculation if announced ≥ 48h in advance and within the agreed 2-hour Sunday window.

---

### 3. Backup Policy

| Data classification | Backup frequency | Retention | Restore tested |
|---|---|---|---|
| Critical operational data (databases) | Daily full + hourly incremental | 30 days full / 7 days incremental | Monthly |
| User data (file shares) | Daily full | 14 days | Quarterly |
| System configuration | Weekly | 4 weeks | Quarterly |
| Archive (compliance) | As generated | 7 years (regulatory requirement) | Annually |

**Restore testing** is a calendar event, not optional. A backup that has never been restored is an assumption, not a guarantee.

---

### 4. Patch Management

**Cadence established (2018):**

| Patch type | Cadence | Window |
|---|---|---|
| Security patches (critical CVE) | Within 7 days of release | Emergency maintenance window |
| OS security patches (non-critical) | Monthly | Sunday 02:00–04:00 |
| Application patches | Quarterly (aligned with vendor release cycle) | Sunday 02:00–04:00 |
| Firmware updates | Semi-annual | Extended Sunday window |

**Process:**
1. Patch inventory reviewed weekly (vendor advisories + automated scanner)
2. Critical patches: test in dev environment → 48h soak → production
3. Non-critical: test in dev → next scheduled maintenance window
4. Post-patch: smoke test suite run within 30 minutes of window close

**Outcome:** Zero known production vulnerabilities exploited during 2017–2020 tenure.

---

### 5. Monitoring Stack

Deployed Nagios Core as the central monitoring platform:

| Check type | What it monitors | Alert threshold |
|---|---|---|
| Host availability | Ping every 2 minutes | 2 consecutive misses → P1 alert |
| Service checks | HTTP, HTTPS, database port, SMTP | 3 consecutive failures → alert |
| Resource utilisation | CPU, memory, disk per host | CPU >85% for 10 min / Disk >80% → warning; >90% → critical |
| Backup completion | Nightly backup job status | Any failure → P1 alert |
| Certificate expiry | TLS certificate validity | 30-day warning / 7-day critical |

**Alert routing:** P1 alerts page the on-call engineer directly (SMS gateway). P2/P3 alerts go to the IT team shared mailbox and are reviewed at morning standup.

---

### 6. Incident Response

#### Severity definition (aligned with SLA framework in docs/03)

| Severity | Definition |
|---|---|
| P1 | Core operational system unavailable or data loss risk |
| P2 | Significant degradation; workaround possible |
| P3 | Non-critical service impaired |

#### Response procedure (P1)

```
Alert received (monitoring or user report)
        │
        ▼
On-call engineer acknowledges within 30 min
        │
        ▼
Immediate: isolate impact scope
  • Which systems affected?
  • How many users impacted?
  • Is there a workaround?
        │
        ▼
Notification: IT Manager + relevant department head within 15 min of confirmation
        │
        ▼
Resolution or escalation (external vendor if hardware failure)
        │
        ▼
Service restored → user communication → post-incident review within 48h
```

#### Post-incident review (mandatory for all P1)

Written in the incident log within 48 hours:
- Timeline (when detected, when restored)
- Root cause
- What we did right / what we should improve
- Corrective actions with owner and deadline

---

## Standards Evolution

These standards were established iteratively, not all at once:

| Standard | When established | Trigger |
|---|---|---|
| Naming convention | 2017 Q2 | Infrastructure inventory revealed chaos |
| Backup policy | 2017 Q3 | Near-miss: backup found corrupt during routine test |
| Monitoring | 2017 Q4 | Two user-reported outages that IT detected after the fact |
| Patch management | 2018 Q1 | Industry advisory; identified 2 unpatched critical CVEs |
| HA architecture | 2018–2019 | Infrastructure redesign programme deliverable |
| Incident response | 2018 Q2 | P1 handling was inconsistent before formal process |
