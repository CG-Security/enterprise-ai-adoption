# Step 1: AI Basics and Use Cases

**Goal:** agree on what AI is good for before choosing a product.

## AI in Plain Terms

| Term | Meaning |
|---|---|
| Artificial intelligence (AI) | Software that makes predictions, recommendations, content or decisions |
| Generative AI | AI that creates text, images, code or audio |
| Large language model (LLM) | The model behind most AI assistants. It predicts likely text, so it can be fluent and wrong |
| Prompt | The instructions and information you give the AI |
| Hallucination | A confident but false answer. NIST calls this confabulation |
| Grounding | Pointing the AI at trusted sources, such as company documents, to improve its answers |
| Agent | AI that can take actions, such as sending email or changing files, not just answer |
| Shadow AI | AI tools staff use without approval |

## Three Types of AI Use

Risk rises as AI gets closer to your data and your systems.

| Type | Example | Main concern |
|---|---|---|
| Assistant | Staff ask a chatbot to draft an email | What they paste in, and whether they check the answer |
| Connected | AI searches company files and email | It can surface files that were shared too widely |
| Agent | AI updates tickets or runs scripts | It can take a wrong or harmful action |

Cedar Valley starts with assistants only. Connected tools and agents need a separate review.

## Common Use Cases

| Team | Good first use | How a person checks it |
|---|---|---|
| Everyone | Draft emails, summarize long documents, rewrite in plain language | Read it against the original |
| IT support | Draft help articles and ticket replies | Test the steps before publishing |
| Security | Explain a log entry, draft an awareness message | Confirm against the log or a trusted source |
| HR | Draft job descriptions and onboarding guides | HR reviews for accuracy and bias |
| Finance | Explain a formula, draft report wording | Recalculate the numbers |
| Developers | Explain code, draft tests | Code review and security scanning |

## Choosing What to Approve

Ask four questions about each idea:

1. **Value:** does it save real time or improve quality?
2. **Data:** what is the most sensitive information involved?
3. **Checkable:** can a person tell when the answer is wrong?
4. **Harm:** what happens if a wrong answer gets through?

| Decision | When | Examples |
|---|---|---|
| Approve | Public or internal data, easy to check, low harm | Drafting, summarizing, brainstorming |
| Review first | Confidential data, or connected to company systems | Searching shared files, meeting transcripts |
| Do not allow | AI would make an important decision about a person without meaningful human review | Rejecting job applicants, deciding discipline |

Sometimes the right answer is no AI. A template, a search page or a simple script may be cheaper and more reliable.

## Output of This Step

- A short list of approved first uses
- An owner for each use
- A completed [use case request](../templates/use-case-request.md) for anything marked "Review first"

**Next:** [Step 2: Risk Assessment](02-risk-assessment.md)
