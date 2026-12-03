---
title: "Identity, Access and Data Protection"
note_type: capability-area-overview
capability_area: identity-access-and-data-protection
career_path: security-engineer
source_frameworks:
  - "[03_Access_Control_and_Architecture](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/13_Software_Security/03_Access_Control_and_Architecture.md)"
  - "[05_Data_Security](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/DMBOK/05_Data_Security.md)"
  - "[08_Security_Management_and_Governance](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/13_Software_Security/08_Security_Management_and_Governance.md)"
created: 2026-08-06
tags:
  - career-path
  - security-engineer
  - identity
  - access-control
  - data-protection
  - overview
---

# Identity, Access and Data Protection

> **Core idea:** Make every identity, authorization decision, secret, and sensitive data use accountable, proportionate, observable, and recoverable.

## What This Capability Means at Senior Level

Identity and data controls are not isolated configuration tasks. They form the control plane for the product: who can act, what they can reach, what evidence is produced, and what happens when a credential, session, or data store is compromised. A senior security engineer connects those decisions to threat paths, user experience, privacy obligations, operational ownership, and the cost of failure.

The specialist does not respond to every risk with maximum friction. They set assurance levels, define reusable authorization patterns, reduce secret blast radius, and make data protection practical for delivery teams. They can explain why a control is needed, who owns it, how it will be tested, and what evidence proves it works.

## Topic Notes

| # | Topic | Senior-specialist focus | Status | File |
|---|---|---|---|---|
| 01 | Identity Threat Model | Map identity attack paths, trust boundaries, and accountable owners | ✅ Done | [[01_Identity_Threat_Model]] |
| 02 | Authentication and Session Strategy | Choose assurance, recovery, and session controls without unnecessary friction | ✅ Done | [[02_Authentication_and_Session_Strategy]] |
| 03 | Authorization and Least Privilege | Design enforceable permissions, delegation, and reviewable entitlements | ✅ Done | [[03_Authorization_and_Least_Privilege]] |
| 04 | Service Identity and Secrets | Manage workload identity, rotation, provenance, and blast radius | ✅ Done | [[04_Service_Identity_and_Secrets]] |
| 05 | Data Classification and Protection | Translate data value and sensitivity into lifecycle controls | ✅ Done | [[05_Data_Classification_and_Protection]] |
| 06 | Privacy and Auditability | Make sensitive processing explainable, traceable, and evidence-ready | ✅ Done | [[06_Privacy_and_Auditability]] |

**Completion:** 6/6 : 100%

## How the Topics Connect

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#19362D','primaryTextColor':'#CDD3D1','primaryBorderColor':'#1FB854','lineColor':'#1FB854','background':'#1B1717','mainBkg':'#19362D','clusterBkg':'#161212','edgeLabelBackground':'#161212','titleColor':'#1FB854','fontSize':'14px'}}}%%
flowchart TD
    THREAT["01 Identity threat model"] --> AUTHN["02 Authentication and session strategy"]
    AUTHN --> AUTHZ["03 Authorization and least privilege"]
    AUTHZ --> SERVICE["04 Service identity and secrets"]
    SERVICE --> DATA["05 Data classification and protection"]
    DATA --> PRIVACY["06 Privacy and auditability"]
    PRIVACY --> THREAT
```

**Reading order:** Start with threat paths and trust boundaries. Then set human authentication and session assurance, design authorization, and extend the model to workload identities and secrets. Finish with data lifecycle decisions, privacy, and evidence so controls remain accountable after deployment.

## Existing Vault Anchors

These notes layer senior judgment over existing foundations rather than repeating them:

| Senior topic | Existing foundation |
|---|---|
| Identity threat model | [03_Access_Control_and_Architecture](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/13_Software_Security/03_Access_Control_and_Architecture.md) and [01 Authentication Security](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/13_Software_Security/Cybersecurity/01%20Security%20Fundamentals/01%20Authentication%20Security.md) |
| Authentication and session strategy | [01 Authentication Security](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/13_Software_Security/Cybersecurity/01%20Security%20Fundamentals/01%20Authentication%20Security.md) |
| Authorization and least privilege | [03_Access_Control_and_Architecture](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/13_Software_Security/03_Access_Control_and_Architecture.md) |
| Service identity and secrets | [03_Access_Control_and_Architecture](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/13_Software_Security/03_Access_Control_and_Architecture.md) and [08_Security_Management_and_Governance](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/13_Software_Security/08_Security_Management_and_Governance.md) |
| Data classification and protection | [05_Data_Security](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/DMBOK/05_Data_Security.md) |
| Privacy and auditability | [05_Data_Security](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/DMBOK/05_Data_Security.md) and [08_Security_Management_and_Governance](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/13_Software_Security/08_Security_Management_and_Governance.md) |

## Self-Assessment Checklist

- [ ] I can draw the identity trust boundaries and abuse paths for a critical user journey.
- [ ] I can choose authentication assurance by consequence rather than applying one MFA rule everywhere.
- [ ] I can explain every high-risk permission in terms of subject, action, resource, context, and owner.
- [ ] I can show how workload identities are issued, rotated, revoked, and attributed.
- [ ] I can identify where secrets or logs could expand the blast radius of a compromise.
- [ ] I can classify data with an explicit business owner and lifecycle decision.
- [ ] I can demonstrate that privacy-sensitive actions produce useful, protected audit evidence.
- [ ] I can design a safe exception path that is time-bound and reviewable.
- [ ] I can balance user friction, engineering cost, privacy, and security consequence in one decision record.

## Evidence of Capability

A strong evidence set includes an identity threat model, an authentication decision record, an authorization contract, a service identity inventory, a data flow classification, and an auditability or privacy impact review. Each artifact names owners, assumptions, control tests, and the next review trigger.

## Related

- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/08_Security_Engineer/00_overview|Security Engineer]]
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/08_Security_Engineer/06_Detection_Incident_Response_and_Resilience/00_overview|Detection, Incident Response and Resilience]]
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/08_Security_Engineer/07_Vulnerability_Management_and_Governance/00_overview|Vulnerability Management and Governance]]
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/07_SRE_and_Platform_Engineer/06_Developer_Platform/00_overview|Developer Platform]]
