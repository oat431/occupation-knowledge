---
title: "Solutions and Enterprise Architect"
note_type: career-path-overview
career_family: enterprise-and-customer-facing
level: senior-to-enterprise
entry_from:
  - "[[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/06_Software_Architect/00_overview|Software Architect]]"
  - "[[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/03_Staff_Engineer/00_overview|Staff Engineer]]"
  - "[[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/14_Product_Manager/00_overview|Product Manager]]"
next_paths:
  - "[[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/04_Principal_and_Distinguished_Engineer/00_overview|Principal and Distinguished Engineer]]"
  - "[[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/11_Engineering_Manager/00_overview|Engineering Manager]]"
source_frameworks:
  - "[SEBoK v2 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/System%20Engineer%20BOK/SEBoK%20v2%20-%20Overview.md)"
  - "[DMBOK v2 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/DMBOK/DMBoK%20v2%20-%20Overview.md)"
  - "[BABOK v3 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/BABOK/BABOK%20v3%20-%20Overview.md)"
  - "[SWEBOK v4 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/SWEBOK/SWEBOK%20v4%20-%20Overview.md)"
created: 2026-10-21
tags:
  - career-path
  - solutions-architect
  - enterprise-architect
  - architecture
---

# Solutions and Enterprise Architect

> **Positioning:** A broader architecture path that connects software and technology decisions to customer needs, business capabilities, enterprise strategy, and organizational change.

## What This Path Is

A **Solutions Architect** typically shapes a solution for a customer, business problem, or major initiative. An **Enterprise Architect** works at a wider organizational scope, connecting business, information, application, and technology concerns to strategy and transformation.

Titles and boundaries vary. The common feature is that the architect must operate beyond one codebase: understanding stakeholders, constraints, business capabilities, integration, data, security, procurement, operating models, and long-term change.

## Primary Outcomes

- A feasible and valuable solution aligned with stakeholder needs
- Coherent relationships among business, data, application, and technology architecture
- Clear options, trade-offs, assumptions, and constraints
- Technology decisions that support organizational strategy
- Safe transition from current state to future state
- Alignment among customers, vendors, engineers, operations, and executives

## Capability Areas

| Capability | Architect behavior | Detailed notes |
|---|---|---|
| Business analysis | Understands needs, capabilities, and desired change | [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/15_Solutions_and_Enterprise_Architect/01_Business_Analysis_and_Capability_Mapping/00_overview\|00_overview]] |
| Solution architecture | Translates needs into a feasible system and delivery approach | [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/15_Solutions_and_Enterprise_Architect/02_Solution_Architecture_and_Design/00_overview\|00_overview]] |
| Enterprise architecture | Connects business, information, applications, and technology | [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/15_Solutions_and_Enterprise_Architect/03_Enterprise_Architecture_Practice/00_overview\|00_overview]] |
| Data architecture | Aligns data ownership, flow, governance, and value | [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/15_Solutions_and_Enterprise_Architect/04_Enterprise_Data_Architecture/00_overview\|00_overview]] |
| Security and risk | Integrates security, privacy, resilience, and compliance | [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/15_Solutions_and_Enterprise_Architect/05_Security_Risk_and_Compliance/00_overview\|00_overview]] |
| Roadmaps | Defines transition steps, dependencies, and investment choices | [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/15_Solutions_and_Enterprise_Architect/06_Transformation_Roadmaps_and_Portfolio/00_overview\|00_overview]] |
| Communication | Presents architecture in stakeholder-relevant views | [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/15_Solutions_and_Enterprise_Architect/07_Architecture_Communication/00_overview\|00_overview]] |

## Solutions Architect versus Enterprise Architect

| Dimension | Solutions Architect | Enterprise Architect |
|---|---|---|
| Main scope | One solution, customer, product, or initiative | Organization or enterprise landscape |
| Main question | How should this solution work? | How should the enterprise evolve? |
| Time horizon | Initiative and solution lifecycle | Multi-year strategy and transformation |
| Main stakeholders | Customer, product, engineering, delivery, operations | Executives, business units, portfolio, architecture, governance |
| Typical artifacts | Solution architecture, options, interfaces, transition plan | Capability map, target architecture, principles, transformation roadmap |

## Typical Progression

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#19362D','primaryTextColor':'#CDD3D1','primaryBorderColor':'#1FB854','lineColor':'#1FB854','background':'#1B1717','mainBkg':'#19362D','clusterBkg':'#161212','edgeLabelBackground':'#161212','titleColor':'#1FB854','fontSize':'14px'}}}%%
flowchart LR
    ARCH["Software Architect"] --> SOLUTION["Shape one complex solution"]
    SOLUTION --> DOMAIN["Lead architecture across a domain"]
    DOMAIN --> ENTERPRISE["Shape enterprise architecture"]
    ENTERPRISE --> TRANSFORM["Lead business and technology transformation"]
```

## Signals for Moving Forward

- You can connect technical design to business capability and organizational change.
- You are comfortable discussing constraints such as procurement, regulation, budget, operating model, and vendor capability.
- You can present several viable options rather than defending one preferred technology.
- You can design a transition path, not only a target state.
- You can work with people who do not share your technical vocabulary.

## Evidence to Build

- Solution architecture document
- Architecture views for different stakeholders
- Business capability map
- Current-state and target-state architecture
- Technology or application portfolio assessment
- Architecture principles
- Transition roadmap
- Vendor or platform evaluation
- Architecture governance proposal

## Nearby Paths

- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/06_Software_Architect/00_overview|Software Architect]]: software system structure
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/03_Staff_Engineer/00_overview|Staff Engineer]]: cross-team technical influence
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/04_Principal_and_Distinguished_Engineer/00_overview|Principal or Distinguished Engineer]]: organization-wide technical direction
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/14_Product_Manager/00_overview|Product Manager]]: product outcomes and customer value
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/13_Project_and_Program_Manager/00_overview|Project or Program Manager]]: coordinated change delivery

## Background Reading

1. [SEBoK v2 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/System%20Engineer%20BOK/SEBoK%20v2%20-%20Overview.md)
2. [07_System_Definition_and_Architecture](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/System%20Engineer%20BOK/07_System_Definition_and_Architecture.md)
3. [11_Enterprise_Systems_Engineering](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/System%20Engineer%20BOK/11_Enterprise_Systems_Engineering.md)
4. [04_Strategy_Analysis](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/BABOK/04_Strategy_Analysis.md)
5. [05_Requirements_Analysis_and_Design](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/BABOK/05_Requirements_Analysis_and_Design.md)
6. [02_Data_Architecture](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/DMBOK/02_Data_Architecture.md)
7. [CyBOK v1 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/CyBOK/CyBOK%20v1%20-%20Overview.md)
8. [08_ADLs_and_Architecture_Frameworks](https://github.com/oat431/swe-knowledge/blob/main/software-engineering-note/02_Software_Architecture/08_ADLs_and_Architecture_Frameworks.md)

## Sources

- [The Open Group: TOGAF Standard](https://www.opengroup.org/togaf)
- [SEBoK v2 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/System%20Engineer%20BOK/SEBoK%20v2%20-%20Overview.md)
- [DMBOK v2 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/DMBOK/DMBoK%20v2%20-%20Overview.md)
- [BABOK v3 - Overview](https://github.com/oat431/swe-knowledge/blob/main/body-of-knowledge/BABOK/BABOK%20v3%20-%20Overview.md)

## Related

- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/00_path|00_Career_Path_Overview]]
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/06_Software_Architect/00_overview|Software Architect]]
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/03_Staff_Engineer/00_overview|Staff Engineer]]
- [[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/14_Product_Manager/00_overview|Product Manager]]
