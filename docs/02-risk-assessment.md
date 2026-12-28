# Step 2: Risk Assessment

**Goal:** list what could go wrong, score it and decide what to do about it.

## What Makes AI Trustworthy

NIST AI RMF describes seven characteristics. They make a useful checklist when looking for risks.

| Characteristic | Question to ask |
|---|---|
| Valid and reliable | Is it right often enough for this use? |
| Safe | Could it hurt someone? |
| Secure and resilient | Can it be attacked, and can we recover? |
| Accountable and transparent | Do we know who is responsible and when AI was used? |
| Explainable and interpretable | Can we understand and check the answer? |
| Privacy-enhanced | Is personal information protected? |
| Fair, with harmful bias managed | Does it treat people fairly? |

## Generative AI Risks

NIST's Generative AI Profile (NIST AI 600-1) lists 12 risks. This is how they apply to a general workplace assistant.

| NIST risk | Workplace example | Focus here |
|---|---|---|
| Confabulation | An invented policy or source | High |
| Data privacy | Personal data in a prompt | High |
| Information security | Prompt injection, or AI-written phishing | High |
| Human-AI configuration | Staff trust it too much, or too little | High |
| Value chain and component integration | Unknown subcontractors or models | High |
| Harmful bias and homogenization | Unfair wording in a job review | High |
| Intellectual property | Output that copies protected work | Medium |
| Information integrity | Convincing false content | Medium |
| Dangerous, violent or hateful content | Harmful output shown to staff | Lower, rely on vendor safeguards |
| Obscene, degrading or abusive content | Fake images of a coworker | Lower, banned by policy |
| Environmental impacts | Energy use at scale | Lower, consider when choosing a vendor |
| CBRN information or capabilities | Help with chemical, biological, radiological or nuclear weapons | Lower, rely on vendor safeguards |

NIST does not rank these risks. The focus column is my judgment for this scenario.

## Scoring

Score = likelihood (1 to 5) x impact (1 to 5).

| Score | Level | Action |
|---|---|---|
| 15 to 25 | High | Do not launch until reduced |
| 8 to 14 | Medium | Launch only with controls and sponsor approval |
| 1 to 7 | Low | Accept and monitor |

This scale is an example. NIST AI RMF does not set a scoring method or a risk tolerance, so each organization must choose its own.

## Cedar Valley Risk Register

| ID | Risk | Starting score | Main controls | Remaining score |
|---|---|---|---|---|
| R1 | Staff enter confidential or restricted data | 20 (High) | Approved tool, data rules, training, data loss prevention | 10 (Medium) |
| R2 | Staff trust a wrong answer (confabulation) | 16 (High) | Human review, limited uses, training with planted errors | 8 (Medium) |
| R3 | Staff keep using unapproved AI tools | 20 (High) | Offer an approved tool, monitoring, site restrictions, no-blame survey | 9 (Medium) |
| R4 | Vendor uses company data to train models | 15 (High) | Contract term required before scoring, yearly review | 5 (Low) |
| R5 | Connected AI reveals files that were shared too widely | 16 (High) | Connectors off at launch, permission cleanup before any review | 4 (Low) |
| R6 | Hidden instructions in a file or web page manipulate the AI (prompt injection) | 12 (Medium) | No agent actions, connectors off, testing, human review | 6 (Low) |
| R7 | AI output treats people unfairly | 15 (High) | No AI decisions about people, HR review | 5 (Low) |
| R8 | Published output copies protected work | 8 (Medium) | Review before publishing, vendor contract terms | 4 (Low) |
| R9 | Vendor outage, price change or model change | 9 (Medium) | Non-AI fallback, exit plan, change notices | 6 (Low) |
| R10 | Attackers use AI to send convincing phishing or fake voices | 16 (High) | Awareness training, call-back checks for payment and access requests | 9 (Medium) |

The [full register](../templates/risk-register.csv) adds owners and responses. The remaining scores are estimates until the pilot tests the controls.

## What This Shows

- The biggest risks come from everyday behavior: what people paste in and what they believe.
- Leaving connectors and agents off at launch removes a large share of the risk.
- Banning AI does not remove R3. It can make it worse.

## Output of This Step

- A scored risk register with an owner for each risk
- A list of controls that must be working before the pilot

**Next:** [Step 3: Governance and Policy](03-governance-and-policy.md)
