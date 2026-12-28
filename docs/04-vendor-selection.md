# Step 4: Vendor Selection

**Goal:** choose a product based on evidence, not a demo.

Vendors A, B and C are fictional. This guide does not rank real products because their terms, features and prices change often.

## Stage 1: Pass or Fail

A vendor must pass every item before it is scored. Use the [vendor questions](../templates/vendor-questions.md) and get answers in writing.

| Requirement | Vendor A | Vendor B | Vendor C |
|---|---|---|---|
| Contract bars training on our data unless we agree | Pass | Pass | **Fail** |
| Data retention and deletion controls | Pass | Pass | Pass |
| Single sign-on and multifactor authentication | Pass | Pass | Pass |
| Central user administration | Pass | Pass | **Fail** |
| Security incident notice in the contract | Pass | Pass | **Fail** |
| Current independent security report | Pass | Pass | Pass |

Vendor C is out, even though staff liked its demo the most.

## Stage 2: Weighted Score

Each item is scored from 1 to 5. Set the weights before seeing any demos, so nobody can adjust them to favor a product.

| Criteria | Weight | Vendor A | Vendor B |
|---|---|---|---|
| Data protection and privacy | 25 | 4 | 5 |
| Security and access controls | 20 | 5 | 4 |
| Fit with approved use cases | 20 | 4 | 4 |
| Answer quality in testing | 15 | 4 | 4 |
| Administration and logging | 10 | 5 | 3 |
| Cost over three years | 10 | 3 | 4 |
| **Total out of 100** | **100** | **84** | **83** |

Points = weight x score / 5. See the [scorecard](../templates/vendor-scorecard.csv).

## Stage 3: Decide

The totals are close, so the score alone does not settle it. The working group looks at what separates them:

- **Vendor A** has stronger access controls, administration and logging.
- **Vendor B** has stronger data terms and a lower cost.

**Example decision:** pilot Vendor A. Both vendors met the data requirements, and Cedar Valley needs strong logging to monitor 400 users. Vendor B stays as the backup.

Record the reasons. In a year, someone will ask why.

## Common Mistakes

- **Reading the wrong terms.** Consumer and business plans from one vendor can handle data differently. Check the exact plan.
- **Treating a security report as proof.** Check its dates, the products it covers and any exceptions.
- **Ignoring AI you already own.** Existing software may add AI features without a new purchase.
- **Forgetting total cost.** Include training, support, administration and staff time, not just licenses.
- **Skipping the exit.** Agree on data export and deletion before signing.

## Output of This Step

- Completed vendor answers and scorecard
- A written decision with reasons
- Contract terms approved by legal, privacy and security

**Next:** [Step 5: Pilot and Enrollment](05-pilot-and-enrollment.md)
