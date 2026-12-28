# NIST AI RMF Mapping

This page shows where each part of the case study supports the NIST AI Risk Management Framework. Descriptions are short summaries, not NIST's exact wording.

## The Four Functions

| Function | Plain meaning |
|---|---|
| **GOVERN** | Set the rules, roles and culture. Supports the other three |
| **MAP** | Understand the use, the people affected and the risks |
| **MEASURE** | Test and track the risks |
| **MANAGE** | Decide what to do, act and keep improving |

The functions are not a one-time checklist. The case study returns to MAP and MEASURE after launch.

## Mapping

| NIST outcome | Summary | Where it is covered |
|---|---|---|
| GOVERN 1.1 | Legal requirements are understood | [Step 3](03-governance-and-policy.md) |
| GOVERN 1.2 | Trustworthy AI characteristics are built into policy | [Acceptable use policy](../templates/ai-acceptable-use-policy.md) |
| GOVERN 1.5 | Reviews are planned, with roles and frequency | [Step 6](06-monitoring-and-incidents.md) |
| GOVERN 1.6 | AI systems are inventoried | [Step 3](03-governance-and-policy.md) |
| GOVERN 1.7 | AI systems can be retired safely | [Step 6](06-monitoring-and-incidents.md) |
| GOVERN 2.1 | Roles and communication lines are clear | [Step 3](03-governance-and-policy.md) |
| GOVERN 2.2 | Staff and partners receive AI risk training | [Step 5](05-pilot-and-enrollment.md) |
| GOVERN 2.3 | Executives take responsibility for AI risk decisions | [Step 3](03-governance-and-policy.md) |
| GOVERN 3.2 | Human oversight roles are defined | [Acceptable use policy](../templates/ai-acceptable-use-policy.md) |
| GOVERN 4.3 | Testing, incident identification and information sharing are supported | [Step 6](06-monitoring-and-incidents.md) |
| GOVERN 6.1 | Third-party AI risks are covered by policy | [Step 4](04-vendor-selection.md) |
| GOVERN 6.2 | There is a plan for third-party failures | [Step 6](06-monitoring-and-incidents.md) |
| MAP 1.1 | Intended use and context are documented | [Use case request](../templates/use-case-request.md) |
| MAP 1.4 | Business value is defined | [Step 1](01-ai-basics-and-use-cases.md) |
| MAP 1.5 | Risk tolerance is documented | [Step 2](02-risk-assessment.md) |
| MAP 2.2 | Limits of the AI and human oversight are documented | [Step 1](01-ai-basics-and-use-cases.md) |
| MAP 3.4 | Users' proficiency is addressed | [Step 5](05-pilot-and-enrollment.md) |
| MAP 4.1 | Third-party technology and legal risks are mapped | [Vendor questions](../templates/vendor-questions.md) |
| MAP 5.1 | Likelihood and size of each impact are assessed | [Risk register](../templates/risk-register.csv) |
| MEASURE 1.1 | Metrics are chosen for the most significant risks | [Step 6](06-monitoring-and-incidents.md) |
| MEASURE 2.3 | Performance is tested in realistic conditions | [Pilot test plan](../templates/pilot-test-plan.md) |
| MEASURE 2.7 | Security and resilience are evaluated | [Pilot test plan](../templates/pilot-test-plan.md) |
| MEASURE 2.10 | Privacy risk is examined | [Pilot test plan](../templates/pilot-test-plan.md) |
| MEASURE 2.11 | Fairness and bias are evaluated | [Pilot test plan](../templates/pilot-test-plan.md) |
| MEASURE 3.3 | Users can report problems | [Step 6](06-monitoring-and-incidents.md) |
| MANAGE 1.1 | A go or no-go decision is made | [Step 5](05-pilot-and-enrollment.md) |
| MANAGE 1.3 | High-priority risks have a planned response | [Risk register](../templates/risk-register.csv) |
| MANAGE 1.4 | Remaining risks are documented | [Risk register](../templates/risk-register.csv) |
| MANAGE 2.1 | Non-AI alternatives are considered | [Step 1](01-ai-basics-and-use-cases.md) |
| MANAGE 2.4 | The system can be turned off, by a named person | [Step 6](06-monitoring-and-incidents.md) |
| MANAGE 3.1 | Third-party risks are monitored | [Step 6](06-monitoring-and-incidents.md) |
| MANAGE 4.1 | Monitoring continues after launch | [Step 6](06-monitoring-and-incidents.md) |

## What Is Not Covered

This is a selected mapping, not full coverage. The largest gaps are:

- **MEASURE 2.2:** formal studies that involve people
- **MEASURE 2.12:** measuring environmental impact
- **MANAGE 3.2:** monitoring pre-trained models used to build AI. Cedar Valley buys a finished product and relies on its vendor
- **GOVERN 5.1:** gathering feedback from the public or other outside groups

## Framework Status

Checked December 28, 2026:

- **AI RMF 1.0** (NIST AI 100-1) was released January 26, 2023. It is voluntary, and this project is based on it.
- **A draft update** was released December 9, 2026, titled Super Intelligence Risk Management Framework (SI RMF) 2.0. Public comments are open until February 8, 2027. It is a draft, so it is not used here. This mapping should be reviewed when the final version is released.
- **The Generative AI Profile** (NIST AI 600-1) was published in July 2024 and is used in [Step 2](02-risk-assessment.md).

## References

- [NIST AI RMF 1.0 (PDF)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf)
- [NIST Generative AI Profile (PDF)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf)
- [NIST framework page and current status](https://www.nist.gov/itl/ai-risk-management-framework)
- [NIST AI RMF Playbook](https://airc.nist.gov/airmf-resources/playbook)
