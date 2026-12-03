---
title: "SRE and Platform Engineer"
note_type: career-path-overview
career_family: specialist-engineering
level: senior-specialist
entry_from:
  - "[[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/02_Senior_Software_Engineer/00_overview|Senior Software Engineer]]"
next_paths:
  - "[[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/03_Staff_Engineer/00_overview|Staff Engineer]]"
  - "[[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/06_Software_Architect/00_overview|Software Architect]]"
  - "[[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/11_Engineering_Manager/00_overview|Engineering Manager]]"
source_frameworks:
  - "[SWEBOK v4 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/SWEBOK/SWEBOK%20v4%20-%20Overview.md)"
  - "[CyBOK v1 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/CyBOK/CyBOK%20v1%20-%20Overview.md)"
  - "[SEBoK v2 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/System%20Engineer%20BOK/SEBoK%20v2%20-%20Overview.md)"
created: 2026-10-21
tags:
  - career-path
  - sre
  - platform-engineering
  - reliability
---

# SRE and Platform Engineer

> **Positioning:** A specialist engineering path focused on making production systems reliable, observable, scalable, secure, and easier for other engineers to operate.

## What This Path Is

Site Reliability Engineering combines a job function, a mindset, and engineering practices for running reliable production systems. Platform engineering applies similar thinking to internal platforms, developer workflows, deployment systems, and paved roads that reduce unnecessary cognitive load for product teams.

The role is not only infrastructure administration. It treats operations as an engineering problem: define service objectives, automate repetitive work, measure reliability, reduce toil, and design safe paths for change.

## Primary Outcomes

- Reliable services with measurable service objectives
- Safe, repeatable, and observable delivery
- Reduced toil and faster recovery from failure
- Platforms that improve developer productivity without hiding important trade-offs
- Capacity, resilience, and disaster-recovery readiness
- Shared operational practices across product teams

## Capability Areas

| Capability | Specialist behavior | Existing vault anchor | Status | Files |
|---|---|---|---|---|
| [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/07_SRE_and_Platform_Engineer/01_Service_Objectives/00_overview\|Service Objectives]] | Defines SLIs, SLOs, and error-budget policies | [054 SLOs & Error Budgets](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/02_Software_Architecture/Microservice/05%20Observability/054%20SLOs%20%26%20Error%20Budgets.md) | ✅ Complete | 6 files |
| [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/07_SRE_and_Platform_Engineer/02_Observability/00_overview\|Observability]] | Uses logs, metrics, traces, and events to understand systems | [051 Logging & Monitoring](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/02_Software_Architecture/Microservice/05%20Observability/051%20Logging%20%26%20Monitoring.md) | ✅ Complete | 6 files |
| [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/07_SRE_and_Platform_Engineer/03_Incident_Response/00_overview\|Incident Response]] | Coordinates response and turns incidents into learning | [08_Service_Operations_and_Support](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/06_Software_Engineering_Operations/08_Service_Operations_and_Support.md) | ✅ Complete | 6 files |
| [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/07_SRE_and_Platform_Engineer/04_Delivery_Automation/00_overview\|Delivery Automation]] | Builds safe CI/CD, progressive delivery, and rollback | [Software Engineering Operations Overview](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/06_Software_Engineering_Operations/Software%20Engineering%20Operations%20Overview.md) | ✅ Complete | 6 files |
| [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/07_SRE_and_Platform_Engineer/05_Capacity_and_Resilience/00_overview\|Capacity and Resilience]] | Plans for load, failure, recovery, and growth | [07_Capacity_and_Disaster_Recovery](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/06_Software_Engineering_Operations/07_Capacity_and_Disaster_Recovery.md) | ✅ Complete | 6 files |
| [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/07_SRE_and_Platform_Engineer/06_Developer_Platform/00_overview\|Developer Platform]] | Provides reusable paths that balance standardization and autonomy | [074 GitOps & CI-CD Pipelines](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/02_Software_Architecture/Microservice/07%20Deployment/074%20GitOps%20%26%20CI-CD%20Pipelines.md) | ✅ Complete | 6 files |

**Total:** 36 files across 6 capability areas (1 overview + 5 topics each)

## Typical Progression

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#19362D','primaryTextColor':'#CDD3D1','primaryBorderColor':'#1FB854','lineColor':'#1FB854','background':'#1B1717','mainBkg':'#19362D','clusterBkg':'#161212','edgeLabelBackground':'#161212','titleColor':'#1FB854','fontSize':'14px'}}}%%
flowchart LR
    SENIOR["Senior Software Engineer"] --> OPERATE["Own production operation"]
    OPERATE --> RELIABILITY["Define reliability objectives"]
    RELIABILITY --> PLATFORM["Build reusable platform capabilities"]
    PLATFORM --> ORG["Improve reliability across the organization"]
```

## Signals for Moving Forward

- You are interested in how systems behave after deployment, not only how they are built.
- You use operational data to guide engineering decisions.
- You can balance reliability, delivery speed, and cost.
- You prefer automating recurring operational work over handling it manually.
- Other teams can adopt your platform without needing constant support.

## Evidence to Build

- SLI and SLO definitions
- Error-budget policy
- Observability dashboard
- Incident response playbook
- Post-incident review
- Capacity plan and load-test report
- Disaster-recovery exercise
- Platform service catalog
- Progressive-delivery or rollback design

## Nearby Paths

- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/06_Software_Architect/00_overview|Software Architect]]: broader system structure and trade-offs
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/08_Security_Engineer/00_overview|Security Engineer]]: security risk and controls
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/03_Staff_Engineer/00_overview|Staff Engineer]]: cross-team technical influence
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/11_Engineering_Manager/00_overview|Engineering Manager]]: people and delivery leadership

## Background Reading

1. [Software Engineering Operations Overview](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/06_Software_Engineering_Operations/Software%20Engineering%20Operations%20Overview.md)
2. [Microservice Overview](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/02_Software_Architecture/Microservice/Microservice%20Overview.md)
3. [07_Capacity_and_Disaster_Recovery](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/06_Software_Engineering_Operations/07_Capacity_and_Disaster_Recovery.md)
4. [08_Service_Operations_and_Support](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/06_Software_Engineering_Operations/08_Service_Operations_and_Support.md)
5. [Software Security Overview](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/13_Software_Security/Software%20Security%20Overview.md)
6. [CyBOK v1 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/CyBOK/CyBOK%20v1%20-%20Overview.md)

## Sources

- [Google Cloud: Site Reliability Engineering](https://cloud.google.com/sre)
- [SWEBOK v4 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/SWEBOK/SWEBOK%20v4%20-%20Overview.md)
- [CyBOK v1 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/CyBOK/CyBOK%20v1%20-%20Overview.md)

## Related

- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/00_path|00_Career_Path_Overview]]
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/02_Senior_Software_Engineer/00_overview|Senior Software Engineer]]
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/06_Software_Architect/00_overview|Software Architect]]
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/08_Security_Engineer/00_overview|Security Engineer]]
