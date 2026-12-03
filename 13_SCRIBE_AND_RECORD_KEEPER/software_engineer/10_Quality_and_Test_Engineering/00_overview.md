---
title: "Quality and Test Engineering"
note_type: career-path-overview
career_family: specialist-engineering
level: senior-specialist
entry_from:
  - "[[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/01_Software_Engineer/00_overview|Software Engineer]]"
  - "[[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/02_Senior_Software_Engineer/00_overview|Senior Software Engineer]]"
next_paths:
  - "[[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/03_Staff_Engineer/00_overview|Staff Engineer]]"
  - "[[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/05_Tech_Lead/00_overview|Tech Lead]]"
  - "[[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/11_Engineering_Manager/00_overview|Engineering Manager]]"
source_frameworks:
  - "[SWEBOK v4 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/SWEBOK/SWEBOK%20v4%20-%20Overview.md)"
  - "[CyBOK v1 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/CyBOK/CyBOK%20v1%20-%20Overview.md)"
  - "[SEBoK v2 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/System%20Engineer%20BOK/SEBoK%20v2%20-%20Overview.md)"
created: 2026-10-21
tags:
  - career-path
  - quality-engineering
  - test-engineering
  - specialist-engineering
---

# Quality and Test Engineering

> **Positioning:** A specialist engineering path focused on building confidence that software is fit for purpose, safe to change, secure, reliable, and useful in its operating context.

## What This Path Is

Quality and test engineering is broader than executing test cases. It includes quality strategy, test design, automation, verification, validation, observability, defect prevention, and continuous improvement.

A strong quality engineer helps the whole team build quality in. The role may be called Quality Engineer, Test Engineer, SDET, Software Quality Engineer, or Test Architect depending on the organization.

## Primary Outcomes

- Meaningful confidence in software behavior
- Fast feedback for developers and delivery teams
- Appropriate test coverage for risks and quality attributes
- Fewer escaped defects and less costly rework
- Evidence for release and operational decisions
- A culture that treats quality as a shared engineering responsibility

## Capability Areas

| Capability | Specialist behavior | Module | Existing vault anchor |
| --- | --- | --- | --- |
| Test strategy | Selects test levels and techniques according to risk | [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/10_Quality_and_Test_Engineering/01_Test_Strategy/00_overview\|Test Strategy]] | [Software Testing Overview](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/05_Software_Testing/Software%20Testing%20Overview.md) |
| Test design | Uses equivalence, boundaries, decisions, paths, models, and exploratory methods | [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/10_Quality_and_Test_Engineering/02_Test_Design/00_overview\|Test Design]] | [02_Boundary_and_Equivalence](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/05_Software_Testing/02_Boundary_and_Equivalence.md) |
| Automation | Builds maintainable, fast, and trustworthy automated checks | [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/10_Quality_and_Test_Engineering/03_Automation/00_overview\|Automation]] | [09_Testing_Tools_and_Standards](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/05_Software_Testing/09_Testing_Tools_and_Standards.md) |
| Quality engineering | Prevents defects through reviews, design, process, and feedback | [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/10_Quality_and_Test_Engineering/04_Quality_Engineering/00_overview\|Quality Engineering]] | [Software Quality Overview](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/12_Software_Quality/Software%20Quality%20Overview.md) |
| Specialized testing | Handles performance, security, reliability, AI, and domain risks | [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/10_Quality_and_Test_Engineering/05_Specialized_Testing/00_overview\|Specialized Testing]] | [10_Domain_Specific_Testing](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/05_Software_Testing/10_Domain_Specific_Testing.md) |
| Measurement | Uses defect, coverage, flow, and quality-cost measures responsibly | [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/10_Quality_and_Test_Engineering/06_Measurement/00_overview\|Measurement]] | [12_Test_Process_and_Measures](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/05_Software_Testing/12_Test_Process_and_Measures.md) |

## Typical Progression

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#19362D','primaryTextColor':'#CDD3D1','primaryBorderColor':'#1FB854','lineColor':'#1FB854','background':'#1B1717','mainBkg':'#19362D','clusterBkg':'#161212','edgeLabelBackground':'#161212','titleColor':'#1FB854','fontSize':'14px'}}}%%
flowchart LR
    ENGINEER["Software Engineer"] --> TEST["Design effective tests"]
    TEST --> AUTOMATE["Automate feedback"]
    AUTOMATE --> QUALITY["Own quality strategy"]
    QUALITY --> ORG["Improve quality across teams"]
```

## Signals for Moving Forward

- You think in terms of risk, behavior, and evidence rather than only test counts.
- You can choose what not to test and explain the risk of that choice.
- Developers involve you early in requirements and design discussions.
- Your automation is trusted and gives fast, useful feedback.
- You improve the development system instead of becoming a final-stage gate.

## Evidence to Build

- Risk-based test strategy
- Test plan and traceability matrix
- Automated test architecture
- Performance-test report
- Security-test report
- Defect trend and quality-cost analysis
- Release quality report
- Quality improvement proposal

## Nearby Paths

- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/02_Senior_Software_Engineer/00_overview|Senior Software Engineer]]: broad software ownership
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/07_SRE_and_Platform_Engineer/00_overview|SRE and Platform Engineer]]: production reliability
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/08_Security_Engineer/00_overview|Security Engineer]]: security verification and assurance
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/06_Software_Architect/00_overview|Software Architect]]: quality attributes and architecture trade-offs
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/11_Engineering_Manager/00_overview|Engineering Manager]]: people and delivery leadership

## Background Reading

1. [Software Testing Overview](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/05_Software_Testing/Software%20Testing%20Overview.md)
2. [01_Testing_Fundamentals](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/05_Software_Testing/01_Testing_Fundamentals.md)
3. [06_Model_Based_and_Lifecycle](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/05_Software_Testing/06_Model_Based_and_Lifecycle.md)
4. [09_Testing_Tools_and_Standards](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/05_Software_Testing/09_Testing_Tools_and_Standards.md)
5. [10_Domain_Specific_Testing](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/05_Software_Testing/10_Domain_Specific_Testing.md)
6. [11_AI_ML_Testing_and_Emerging](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/05_Software_Testing/11_AI_ML_Testing_and_Emerging.md)
7. [12_Test_Process_and_Measures](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/05_Software_Testing/12_Test_Process_and_Measures.md)
8. [Software Quality Overview](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/12_Software_Quality/Software%20Quality%20Overview.md)

## Sources

- [SWEBOK v4 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/SWEBOK/SWEBOK%20v4%20-%20Overview.md)
- [SEBoK v2 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/System%20Engineer%20BOK/SEBoK%20v2%20-%20Overview.md)
- [CyBOK v1 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/CyBOK/CyBOK%20v1%20-%20Overview.md)

## Related

- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/00_path|00_Career_Path_Overview]]
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/01_Software_Engineer/00_overview|Software Engineer]]
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/07_SRE_and_Platform_Engineer/00_overview|SRE and Platform Engineer]]
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/08_Security_Engineer/00_overview|Security Engineer]]
