---
title: "Software Architect"
note_type: career-path-overview
career_family: technical-leadership
level: senior-to-enterprise
entry_from:
  - "[[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/02_Senior_Software_Engineer/00_overview|Senior Software Engineer]]"
  - "[[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/05_Tech_Lead/00_overview|Tech Lead]]"
next_paths:
  - "[[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/03_Staff_Engineer/00_overview|Staff Engineer]]"
  - "[[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/04_Principal_and_Distinguished_Engineer/00_overview|Principal and Distinguished Engineer]]"
  - "[[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/15_Solutions_and_Enterprise_Architect/00_overview|Solutions and Enterprise Architect]]"
source_frameworks:
  - "[SWEBOK v4 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/SWEBOK/SWEBOK%20v4%20-%20Overview.md)"
  - "[SEBoK v2 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/System%20Engineer%20BOK/SEBoK%20v2%20-%20Overview.md)"
  - "[DMBOK v2 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/DMBOK/DMBoK%20v2%20-%20Overview.md)"
  - "[CyBOK v1 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/CyBOK/CyBOK%20v1%20-%20Overview.md)"
created: 2026-10-21
tags:
  - career-path
  - software-architect
  - architecture
---

# Software Architect

> **Positioning:** A role focused on the significant structural decisions that shape software systems, their quality attributes, their evolution, and their relationship to surrounding systems.

## What This Path Is

A software architect helps stakeholders and engineers make decisions about system boundaries, responsibilities, interfaces, data, technology, deployment, security, and quality attributes. The role is not simply drawing diagrams or approving designs. It is about understanding the problem, evaluating alternatives, and making the system's important decisions explicit.

Architecture scope varies. An architect may work within one product, across a platform, or at an enterprise level. The role should stay connected to implementation and operation so that architecture remains useful rather than becoming documentation detached from reality.

## Primary Outcomes

- A system structure that supports required behavior and quality attributes
- Clear boundaries, interfaces, and ownership
- Explicit and reviewable architecture decisions
- Controlled technical debt and evolution
- Alignment between business, product, security, data, and operational concerns
- Architecture guidance that engineers can apply in practice

## Capability Areas

| Capability | Architect behavior | Detailed notes |
|---|---|---|
| Architecture fundamentals | Distinguishes architecture from implementation detail; understands patterns, styles, and significance | [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/06_Software_Architect/01_Architecture_Fundamentals/00_overview\|00_overview]] |
| Quality attribute analysis | Converts stakeholder quality needs into measurable scenarios and design responses | [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/06_Software_Architect/02_Quality_Attribute_Analysis/00_overview\|00_overview]] |
| Architecture description and views | Communicates structure to diverse stakeholders using views and viewpoints | [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/06_Software_Architect/03_Architecture_Description_and_Views/00_overview\|00_overview]] |
| Evaluation and trade-offs | Uses structured evaluation and explicit trade-off analysis instead of opinion | [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/06_Software_Architect/04_Architecture_Evaluation_and_Trade_Offs/00_overview\|00_overview]] |
| Security architecture | Designs security into system structure: trust boundaries, patterns, and threat modeling | [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/06_Software_Architect/05_Security_Architecture/00_overview\|00_overview]] |
| Data architecture | Designs data ownership, flow, storage, and lifecycle at the architecture level | [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/06_Software_Architect/06_Data_Architecture/00_overview\|00_overview]] |
| Operations and infrastructure architecture | Designs deployment, resilience, observability, and infrastructure into the structure | [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/06_Software_Architect/07_Operations_and_Infrastructure_Architecture/00_overview\|00_overview]] |

## Typical Progression

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#19362D','primaryTextColor':'#CDD3D1','primaryBorderColor':'#1FB854','lineColor':'#1FB854','background':'#1B1717','mainBkg':'#19362D','clusterBkg':'#161212','edgeLabelBackground':'#161212','titleColor':'#1FB854','fontSize':'14px'}}}%%
flowchart LR
    SENIOR["Senior Software Engineer"] --> DECISIONS["Make significant design decisions"]
    DECISIONS --> SYSTEM["Shape system architecture"]
    SYSTEM --> TRADEOFFS["Lead architecture evaluation"]
    TRADEOFFS --> ENTERPRISE["Connect architecture to enterprise direction"]
```

## Signals for Moving Forward

- You can explain why a design is appropriate for its context.
- You can identify the quality attributes and constraints that drive an architecture.
- You can make trade-offs visible to both technical and non-technical stakeholders.
- You can help teams evolve architecture without requiring a perfect up-front design.
- You can validate architecture through prototypes, tests, operational data, and reviews.

## Evidence to Build

- Architecture Decision Record set
- Architecture description with relevant views
- Quality Attribute Scenario catalog
- Architecture Evaluation Report
- Technology or platform roadmap
- Migration and modernization strategy
- Secure-by-design review
- Data and integration architecture

## Nearby Paths

- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/05_Tech_Lead/00_overview|Tech Lead]]: team-level technical leadership
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/03_Staff_Engineer/00_overview|Staff Engineer]]: cross-team technical influence
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/15_Solutions_and_Enterprise_Architect/00_overview|Solutions or Enterprise Architect]]: customer and enterprise scope
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/07_SRE_and_Platform_Engineer/00_overview|SRE and Platform Engineer]]: operational and platform specialization
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/08_Security_Engineer/00_overview|Security Engineer]]: security specialization

## Background Reading

1. [Software Architecture Overview](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/02_Software_Architecture/Software%20Architecture%20Overview.md)
2. [09_Evaluation_and_Governance](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/02_Software_Architecture/09_Evaluation_and_Governance.md)
3. [07_Design_Rationale_and_Decisions](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/03_Software_Design/07_Design_Rationale_and_Decisions.md)
4. [SEBoK v2 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/System%20Engineer%20BOK/SEBoK%20v2%20-%20Overview.md)
5. [07_System_Definition_and_Architecture](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/System%20Engineer%20BOK/07_System_Definition_and_Architecture.md)
6. [DMBOK v2 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/DMBOK/DMBoK%20v2%20-%20Overview.md)
7. [CyBOK v1 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/CyBOK/CyBOK%20v1%20-%20Overview.md)

## Sources

- [SWEBOK v4 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/SWEBOK/SWEBOK%20v4%20-%20Overview.md)
- [OWASP Secure by Design Framework](https://owasp.org/www-project-secure-by-design-framework/)
- [The Open Group: TOGAF Standard](https://www.opengroup.org/togaf)
- [SEBoK v2 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/System%20Engineer%20BOK/SEBoK%20v2%20-%20Overview.md)

## Related

- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/00_path|00_Career_Path_Overview]]
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/05_Tech_Lead/00_overview|Tech Lead]]
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/03_Staff_Engineer/00_overview|Staff Engineer]]
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/15_Solutions_and_Enterprise_Architect/00_overview|Solutions and Enterprise Architect]]
