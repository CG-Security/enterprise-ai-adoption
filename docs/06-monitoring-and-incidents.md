# Step 6: Monitoring and Incidents

**Goal:** know whether the program is useful and safe, and act when it is not.

## What to Measure

Set targets before launch. The targets below are examples for Cedar Valley, not results.

| Area | Measure | Example target |
|---|---|---|
| Enrollment | Staff trained and offered access | 100% |
| Adoption | Enrolled staff active each month | 60% or more |
| Value | Staff who say it helps with an approved use | 70% or more |
| Quality | Sampled outputs with a serious error that reached the final work | 0 |
| Data safety | Confirmed cases of restricted data entered | 0, and every case reviewed |
| Access | Leavers removed the same day | 100% |
| Shadow AI | Use of unapproved AI sites | Falling each month |

**Read numbers carefully.** High use does not prove value, and time saved is usually self-reported. Zero reported incidents may mean people are not reporting.

## Review Schedule

| When | What |
|---|---|
| Weekly during rollout | Support requests, incidents, blocked sites |
| Monthly | Measures above, new use case requests |
| Quarterly | Risk register, access, licenses, vendor changes |
| Yearly | Policy, vendor review, training, whether to keep the tool |
| Right away | Major model change, new feature, new law or an incident |

## AI Incidents

| Example | First action |
|---|---|
| Restricted data entered | Save the details, delete the chat if records rules allow, reset any exposed password or key, notify privacy |
| Wrong AI output reached a customer | Correct it, tell those affected, find out why review missed it |
| AI showed files to the wrong person | Turn off the connector, fix permissions, check who else saw them |
| Agent took a harmful action | Stop the agent, revoke its access, undo the change, keep the logs |
| Vendor breach | Follow the contract, suspend use if needed, assess what data was held |

**Response steps:** report, contain, preserve evidence, assess who is affected, notify, fix, and record what was learned. Use the existing incident response plan and add AI to it instead of building a separate one.

## Practice Scenario

> An employee pastes a spreadsheet with 200 customer records into a personal AI account to clean up the formatting. They report it an hour later.

Discuss:

1. Who needs to know in the first hour?
2. What can be deleted, and how is that confirmed?
3. Is this a reportable breach? Who decides?
4. Why did they use a personal account?
5. What changes so it is less likely to happen again?

## Turning It Off

Plan the exit before you need it:

- Know who can pause the service and how
- Keep a non-AI way to do important work
- Export records that must be kept
- Remove access, connectors and API keys
- Get written confirmation that the vendor deleted your data
- Update the AI inventory

## Output of This Step

- A monthly report to the sponsor
- An updated risk register
- An incident plan that covers AI

**Back to:** [Overview](../README.md)
