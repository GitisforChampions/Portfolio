# GRC Professional Portfolio

<div align="center">
  <h1>Nick Kelly</h1>
  <p><em>IRAP Assessor | GRC Engineer | Cloud Security Assurance</em></p>

  <p>
    <strong>Email:</strong> nick@datum-cyber-assurance.com<br>
    <strong>Web:</strong> datum-cyber-assurance.com<br>
    <strong>LinkedIn:</strong> linkedin.com/in/[your-handle]<br>
    <strong>GitHub:</strong> github.com/[your-handle]
  </p>

  <p>
    <strong>IRAP Assessor</strong> |
    <strong>CISSP</strong> |
    <strong>CCSP</strong> |
    <strong>CISA</strong> |
    <strong>CISM</strong> |
    <strong>CRISC</strong>
  </p>
</div>

## Professional Overview

```mermaid
graph LR
    A[GRC Engineering] --> B[IRAP and ISM Assurance]
    A --> C[Compliance as Code]
    A --> D[Vulnerability Management]
    B --> E[Authority to Operate]
    B --> F[SSP and SSPA Evidence]
    C --> G[AWS Config and OSCAL]
    C --> H[Continuous Control Monitoring]
    D --> I[SSVC, VEX and Patch SLAs]
```

I'm a Canberra-based IRAP Assessor and GRC engineer with more than 10 years in cyber security across the Australian Federal Police, Department of Defence, the Australian Taxation Office, the Department of Infrastructure, the Australian Cyber Security Centre, Tesserent and Strategic Cyber. My background runs from incident response and cyber threat intelligence through to enterprise risk, ATO delivery and IRAP assessment.

My focus now is turning assurance into something that runs continuously instead of once a year. I build ISM-aligned compliance-as-code in AWS, wire live control evidence into System Security Plan Annexes, and design vulnerability workflows that tie CVE decisions to patch timeframes and change control. I hold a security clearance and work daily in AWS, Azure and Microsoft 365 environments for Australian Government and Defence clients.

## Areas of Expertise

<table>
  <tr>
    <td width="33%" align="center">
      <strong>IRAP and ISM Assurance</strong><br>
      <small>IRAP assessments, ISM control selection, SSP and SSPA, PSPF, Essential Eight</small>
    </td>
    <td width="33%" align="center">
      <strong>Compliance as Code</strong><br>
      <small>AWS Config conformance packs, OSCAL, Lambda-based custom rules, evidence automation</small>
    </td>
    <td width="33%" align="center">
      <strong>Authority to Operate</strong><br>
      <small>ATO packages, system authorisation, Jira-driven delivery planning</small>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center">
      <strong>Vulnerability Management</strong><br>
      <small>SSVC decision trees, VEX, EPSS and CISA KEV enrichment, ISM patch SLAs</small>
    </td>
    <td width="33%" align="center">
      <strong>Hardening Standards</strong><br>
      <small>Container platforms, application hardening, Essential Eight ML2, ISM traceability</small>
    </td>
    <td width="33%" align="center">
      <strong>Detection and Response</strong><br>
      <small>MITRE ATT&amp;CK mapping, SIEM detection engineering, incident response</small>
    </td>
  </tr>
</table>

## Build Metrics

| Area | What I built | Scale |
|------|--------------|-------|
| Compliance as Code | ISM-aligned AWS Config conformance pack suite | 130 rules across 11 per-guideline packs, mapped to the June 2026 ISM |
| Threat-Informed Assurance | ISM-to-MITRE ATT&CK mapping workbook | 1,101 ISM controls assessed, 449 mapped, published openly |
| Hardening | Container Platform Hardening Standard | 130 requirements with an ISM-mapped traceability annex |
| Evidence Automation | Live AWS Config status written into the SSPA | Rule-level and resource-level compliance, idempotent refresh |
| Control Currency | ISM drift-check Lambda | Flags withdrawn or revised ISM controls against the live OSCAL catalogue |

## ISM-Aligned AWS Assurance Architecture

```mermaid
graph TB
    subgraph Org[AWS Organization]
        W[Workload Accounts]
        LA[Log Archive Account]
        SEC[Security Tooling Account]
    end

    W -->|Config, CloudTrail, VPC Flow Logs| LA
    W --> CP[11 ISM Conformance Packs<br/>130 Config rules]
    W --> INS[Amazon Inspector v2]
    W --> GD[Amazon GuardDuty]

    CP --> SH[AWS Security Hub]
    INS --> SH
    GD --> SH

    CP --> EXP[Compliance export Lambda]
    EXP --> S3[(S3 evidence bucket)]
    S3 --> SSPA[SSPA Implementation Comments<br/>refreshed with live status]

    OSCAL[ISM OSCAL catalogue] --> DRIFT[ISM drift-check Lambda]
    DRIFT -->|control worklist CSV| S3
    DRIFT -->|run summary| SNS[Amazon SNS]
```

*Continuous evidence for IRAP-style assessment: conformance packs produce control evidence, Lambdas export it into the SSPA, and a drift check keeps the control mappings current as the ISM changes. A compliant rule is treated as evidence toward a control, never proof of it on its own.*

## Portfolio

### ISM Conformance Pack Suite for AWS

**Challenge**:
AWS's published ACSC ISM conformance pack ships in two parts, maps to 2020-era ISM control numbers, and sits against hard platform limits. Assessors and system owners needed one deployable, current, ISM-traceable set of automated checks.

**What I built**:
- Merged AWS's two-part ISM pack into a single deployable template and resolved the 130-rule conformance pack quota by removing a redundant duplicate rule
- Annotated every rule with its ISM control mapping, then re-mapped all 130 rules from drifted 2020 control numbers to their June 2026 equivalents using the ISM OSCAL catalogue as the authoritative source
- Produced a fully annotated build for S3 deployment and a compact inline build to stay under the 51,200-byte template body limit
- Parameterised the air-gapped backup vault rules so they deploy cleanly across environments
- Repackaged the suite into 11 per-guideline packs aligned to the ASD SSPA structure, so evidence lines up with how assessors read the system
- Mined the CIS AWS Foundations, Compute Services and Storage Services benchmarks for additional automated checks

**Outcome**:
- A single ISM-current, assessor-traceable automated control baseline for AWS
- Pack structure that maps directly onto SSPA guidelines, cutting the translation step between tooling and documentation

### Live Control Evidence into the SSP and SSPA

**Challenge**:
SSPA Implementation Comments are usually written once and go stale. The goal was to generate them from live AWS state instead of a static mapping.

**What I built**:
- `fetch_config_compliance.py`, which pulls rule-level compliance from deployed conformance packs into JSON
- `refresh_sspa_comments.py`, which appends a dated "Live AWS Config status" line to each control's SSPA comment and flags any control with a non-compliant rule; tested for idempotency across repeated runs
- A compliance export Lambda using `GetConformancePackComplianceDetails` for resource-level detail (resource type, ID, annotation) to drive remediation tickets
- An SSPA rollup approach where a control is only effective when all mapped rules are compliant, and any non-compliant rule feeds a POA&M item
- Supporting documents: an AWS Event Logging Plan, Security Monitoring Plan and Security Hub SOP

**Outcome**:
- SSPA evidence that reflects the environment on the day it's read, not the day it was written
- A clear line from a failing resource to a control, a ticket and a POA&M entry

### ISM Drift Check

**What I built**:
A scheduled Lambda that fetches the live ISM OSCAL catalogue, checks every conformance pack's control mappings for withdrawn or revised control IDs, writes a timestamped CSV worklist to S3 and publishes an SNS summary on every run.

**Outcome**:
Control mappings stay current with each ISM release instead of drifting for years, which is exactly the problem the original AWS pack had.

### ISM Patch SLA Tracking

**Challenge**:
No AWS managed rule measures patching against ISM timeframes.

**What I built**:
- A Lambda-backed custom AWS Config rule that evaluates Amazon Inspector findings against ISM patch timeframes, with DynamoDB tracking first-seen dates
- Aggregation into Security Hub alongside the conformance packs
- Two remediation branches: automated SSM patching gated on an `AutoPatch` tag, or Jira ticket creation where change approval is required
- Deployed with AWS SAM, with SNS escalation for SLA breaches

**Code snippet** (simplified):
```python
from datetime import datetime, timezone, timedelta

# Patch timeframes used for evaluation; tune to the system's ISM control selection
SLA = {
    "CRITICAL": timedelta(hours=48),
    "HIGH": timedelta(weeks=2),
    "MEDIUM": timedelta(days=30),
    "LOW": timedelta(days=30),
}

def evaluate_instance(findings, now=None):
    """Return a Config compliance type for one instance's open Inspector findings."""
    now = now or datetime.now(timezone.utc)
    breaches = [
        f for f in findings
        if now - f["first_observed"] > SLA.get(f["severity"], SLA["LOW"])
    ]
    if breaches:
        worst = sorted(breaches, key=lambda f: list(SLA).index(f["severity"]))[0]
        return "NON_COMPLIANT", f"{len(breaches)} finding(s) past SLA, worst {worst['severity']}"
    return "COMPLIANT", "All open findings within ISM patch timeframes"
```

### Pipeline CVE Assessment Methodology

**Challenge**:
A weekly build pipeline produced far more CVEs than the team could triage, with no consistent way to decide which ones mattered.

**What I built**:
- An SSVC-style decision methodology integrated with GitLab CI/CD, VEX records and SteelCloud ConfigOS
- A Jira structure with a parent ticket per system component and linked CVE tickets for each CVE assessed present in each build
- SSVC inputs split by owner: mission impact and public well-being on the component, exploitation, technical impact and reachability on the CVE
- Supporting tooling: a CVE and asset register with local EPSS lookup, NVD and CISA KEV enrichment, and Python sync from CSV exports to the tracking API

**Outcome**:
- Defensible, repeatable CVE decisions that carry straight into ATO evidence and VEX statements

## Advanced Implementations

### Essential Eight ML2 Hardening for a Defence Industry Supplier

**Overview**: Led an eight-week Essential Eight Maturity Level 2 engagement for a Defence industry supplier with no internal IT team, supporting its DISP obligations.

**Technical Components**:
- Microsoft 365 Business Premium and Entra ID tenancy built from scratch
- Hardened Windows 11 workstation using Intune, Defender for Business and WDAC
- WDAC deployed in audit mode with a minimum 32-day validation window
- Privileged access design including a break-glass emergency access account
- Microsoft Sentinel and Log Analytics with custom analytics rules
- Scripted evidence collection against the Essential Eight, plus a full configuration handover pack

### Container Platform and Application Hardening

**Overview**: Authored a 130-requirement Container Platform Hardening Standard with an ISM-mapped traceability annex, plus hardening standards and paired DevOps build checklists for Apache NiFi, MISP and OpenTAXII. Also produced supply chain risk assessments and Essential Eight and ISM aligned operational templates for backup testing, patching, vulnerability management, access review, and logging and monitoring.

### Authority to Operate Delivery

**Overview**: Delivered ATO packages across on-premises and cloud systems, including core, WAN and LAN networks using SD-WAN, and a large multitenant infrastructure-as-code platform on Azure and Azure DevOps where platform and service-level assessments supported a move to compliance-as-code and continuous monitoring. Built a Jira ATO project structure with cross-project planning for SSP and SSPA updates.

## Open Source and Contributions

- **ISM-to-MITRE ATT&CK Mapping** - [github.com/gitisforchampions/ism-mitre-attack-mapping](https://github.com/gitisforchampions/ism-mitre-attack-mapping)
  *A workbook assessing all 1,101 June 2026 ISM controls against MITRE ATT&CK, with 449 mapped. Released under CC BY-NC-SA 4.0 to support threat-informed control selection and assessment.*

## Professional Credentials

### Certifications and Endorsements
- **IRAP Assessor** - Australian Signals Directorate
- **CISSP (Certified Information Systems Security Professional)** - ISC2
- **CCSP (Certified Cloud Security Professional)** - ISC2
- **CISA (Certified Information Systems Auditor)** - ISACA
- **CISM (Certified Information Security Manager)** - ISACA
- **CRISC (Certified in Risk and Information Systems Control)** - ISACA

### Security Clearance
- Holds a security clearance

## Professional Experience

### Principal | Datum Cyber Assurance | 2026 - Present
*Independent security assurance consultancy delivering IRAP assessments, readiness reviews, ATO support, Essential Eight uplift, FOCI assessments and GRC engineering for Australian Government and Defence clients.*

### IT Security Manager (contract) | Defence and national security client | November 2026 - Present
*Security lead for the client, covering ATO delivery, GRC engineering and security advice.*

### Senior Manager and IRAP Assessor | Strategic Cyber | March 2026 - October 2026
*Developed proposals, led client engagements and delivered assurance and technical services for Australian Government, Defence and national security clients.*

**Key Achievements**:
- Built the ISM-aligned AWS compliance-as-code tooling described above
- Developed the business case for a GRC Engineering service line, including a continuous cyber assurance proof of concept starting from the Essential Eight
- Led an Essential Eight ML2 hardening engagement for a Defence industry supplier

### Senior Consultant | Tesserent | April 2022 - March 2026
*System and platform-level security risk assessments aligned with the ISM and PSPF.*

**Key Achievements**:
- Led ATO delivery for a multitenant infrastructure-as-code cloud platform on Azure
- Led an Essential Eight based enterprise risk assessment presented to the Accountable Authority
- Uplifted a federal customer's SIEM with MITRE ATT&CK-aligned detection engineering

### Operations Manager | Australian Cyber Security Centre | February 2021 - April 2022
*Acted as Director, leading teams supporting strategic ACSC capability with domestic and international partners.*

### Earlier Roles | 2015 - 2021
- **Cybersecurity Advisor**, Australian Taxation Office: team lead for cyber risk across Digital Identity products
- **IT Security Advisor**, Department of Infrastructure: risk and assurance for Azure and Microsoft 365 systems
- **Intelligence Analyst**, Department of Defence: cyber threat intelligence for the Defence Security Operations Centre
- **Incident Responder** and **Risk Advisor**, Australian Federal Police: protective monitoring, incident handling, SSPs and risk management plans

## Contact and Engagement

I'm available for IRAP assessments, ATO and readiness support, and GRC engineering work that moves assurance from annual to continuous, particularly in AWS and Microsoft environments.

<div align="center">
  <p>
    <strong>Email:</strong> nick@datum-cyber-assurance.com<br>
    <strong>Web:</strong> datum-cyber-assurance.com<br>
    <strong>LinkedIn:</strong> linkedin.com/in/[your-handle]
  </p>
</div>

---

<p align="center"><i>This portfolio was created using the <a href="https://github.com/ajy0127/grc_portfolio">GRC Portfolio Hub</a> advanced template.</i></p>
