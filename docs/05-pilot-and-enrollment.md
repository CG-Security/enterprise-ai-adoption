# Step 5: Pilot and Enrollment

**Goal:** prove the tool works with a small group, then bring in everyone at a pace support can handle.

## Timeline

This is an example. Move on when the exit check is met, not when the date arrives.

| Phase | Weeks | Who | Exit check |
|---|---|---|---|
| Prepare | 1 to 4 | Working group | Policy approved, access and logging tested |
| Pilot | 5 to 10 | 40 volunteers from every department | [Test plan](../templates/pilot-test-plan.md) passed, no open high risks |
| Wave 1 | 11 to 14 | 120 staff | Support requests under control |
| Wave 2 | 15 to 20 | Remaining 240 staff | All departments trained and offered access |
| Operate | Ongoing | All 400 staff | Regular reviews are happening |

Include skeptics and people with different job types and accessibility needs in the pilot. A pilot full of AI fans hides problems.

## Go or No-Go

The executive sponsor decides after the pilot, based on evidence:

- Did it help with the approved uses?
- Did every critical test pass?
- Are the remaining risks written down and accepted?
- Can support handle more people?

"Not yet" and "no" are both acceptable answers.

## Technical Setup

1. Connect single sign-on and require multifactor authentication.
2. Create an access group and assign licenses to it.
3. Keep administrator accounts few and separate from daily accounts.
4. Turn off connectors, agents and public sharing until reviewed.
5. Set data retention and send audit logs to the SIEM.
6. Restrict unapproved AI sites once the approved tool is available, with a way to request exceptions.
7. Test removing a user, not just adding one.

## Training

Access is turned on only after a person finishes training.

| Audience | Length | Topics |
|---|---|---|
| All staff | 45 minutes | What AI can and cannot do, data rules, checking output, reporting |
| Managers | 30 minutes extra | Reviewing AI-assisted work, fair expectations, decisions about people |
| Champions | 60 minutes extra | Helping coworkers, collecting feedback, spotting risky uses |
| IT and security | 60 minutes extra | Administration, logs, incident response |

**Practice exercise:** give staff an AI summary with two planted errors and ask them to find both. It teaches checking better than a slide does.

**A simple prompt pattern:** state the task, give the context, describe the format you want, then ask what it is unsure about. Always check the answer against a trusted source.

## Common Concerns

| Concern | Helpful response |
|---|---|
| "Will this replace me?" | Leadership should answer honestly and say what it has and has not decided. Do not promise what you cannot guarantee |
| "Is it watching me?" | Explain what is logged, who can see it and why |
| "I don't trust it." | Good instinct. Show how to check answers, and do not force use |
| "My free tool is better." | Ask what it does better, log the gap and explain the data risk |

## Output of This Step

- A signed go or no-go decision
- A completed [enrollment checklist](../templates/enrollment-checklist.md) for each group
- Training and policy records

**Next:** [Step 6: Monitoring and Incidents](06-monitoring-and-incidents.md)
