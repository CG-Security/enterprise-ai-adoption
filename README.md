# AI Workplace Rollout

A step-by-step case study on bringing generative AI to a whole workplace safely, from the first use case to full enrollment. It follows the NIST AI Risk Management Framework (AI RMF 1.0).

I have worked on enrolling a workplace in AI tools. This repository rebuilds that process as a lab so I can share how it works without sharing anything about my employer.

> **What is real and what is an example:** Cedar Valley Services, its vendors, scores and decisions are fictional. The process, templates and NIST references are meant to be reused.

---

## The Scenario

Cedar Valley Services is a fictional organization with 400 employees. Staff already use free AI chatbots at work, and nobody knows what data they are sharing. Leadership wants the benefits of AI without a data leak.

**The goal:** give every employee an approved AI assistant, with clear rules, training and monitoring.

---

## The Rollout

| Step | Question it answers | NIST AI RMF function |
|---|---|---|
| [1. AI basics and use cases](docs/01-ai-basics-and-use-cases.md) | What is AI good for here? | MAP |
| [2. Risk assessment](docs/02-risk-assessment.md) | What could go wrong? | MAP, MEASURE |
| [3. Governance and policy](docs/03-governance-and-policy.md) | Who decides, and what are the rules? | GOVERN |
| [4. Vendor selection](docs/04-vendor-selection.md) | Which product is safe enough and useful enough? | GOVERN, MAP |
| [5. Pilot and enrollment](docs/05-pilot-and-enrollment.md) | How do we bring everyone on board? | GOVERN, MANAGE |
| [6. Monitoring and incidents](docs/06-monitoring-and-incidents.md) | Is it working, and what if it goes wrong? | MEASURE, MANAGE |

[NIST AI RMF mapping](docs/nist-ai-rmf-mapping.md) shows which NIST outcomes each step supports.

---

## Templates

| Template | Use it to |
|---|---|
| [AI acceptable use policy](templates/ai-acceptable-use-policy.md) | Set the rules for staff |
| [Use case request](templates/use-case-request.md) | Review a new AI idea before anyone builds it |
| [Risk register](templates/risk-register.csv) | Score and track risks |
| [Vendor scorecard](templates/vendor-scorecard.csv) | Compare products with weighted scores |
| [Vendor questions](templates/vendor-questions.md) | Get data and security answers in writing |
| [Pilot test plan](templates/pilot-test-plan.md) | Test accuracy, privacy and security before launch |
| [Enrollment checklist](templates/enrollment-checklist.md) | Prepare, launch and support each group |

---

## Key Lessons

- **Start with the work, not the tool.** A use case with a clear owner and a way to check the output is worth more than a long feature list.
- **Blocking alone does not work.** If staff have no approved option, many will keep using their personal accounts.
- **Data terms come before features.** A product that can train on your data by default should fail before anyone scores it.
- **Enrollment is mostly people work.** Training, clear rules and quick support matter more than turning on licenses.
- **Launch is not the finish.** AI products change often, so approval needs a review date.

---

## Skills Demonstrated

AI governance, NIST AI RMF, risk assessment, third-party risk management, policy writing, identity and access management, security awareness training and change management.

**Related project:** [enterprise-ai-governance](https://github.com/CG-Security/enterprise-ai-governance) covers controls for AI tools already in use.

---

## Disclaimer

This is an educational case study, not legal advice. Check your own laws, contracts and records rules before using the templates. This project is not affiliated with or endorsed by NIST.
