# AI agents

Follow the decisions an agent makes after an unsuccessful search. Decide when it should try again and when it should report a gap.

[Read the 7 slides](05-agents.pdf) · [Download PowerPoint with speaker notes](05-agents.pptx?raw=1)

**Sachin’s original slides**

[The agent loop](../sachin-slides/sachin-26.png) · [AI agents](../sachin-slides/README.md#ai-agents)

## Write a conclusion you can defend

An agent has reached its search limit. Comparable monthly plans cost $20 at A and $25 at B. The page for C never loaded. The agent says A is the cheapest of all three. What can you report?

<details>
<summary>Compare your answer</summary>

“Plan A costs $5 less per month than Plan B. We could not verify the monthly price of Plan C.” Both a $10 and a $40 price for C are consistent with the evidence.

</details>

## Change one detail

The agent eventually finds an annual price for C. Is that enough to rank the plans?

<details>
<summary>See what changes</summary>

First check the features, currency and billing commitment. An annual fee divided by 12 gives a monthly equivalent, but the buyer may still have to commit for a year. State that difference.

</details>

## Try another case

[Handle a flight that costs more than the traveler allows](../casebook/README.md#the-flight-to-portland).

## Further reading

- [How workflows and agents choose their next steps](https://www.anthropic.com/engineering/building-effective-agents)
- [Evaluating agent decisions](https://platform.openai.com/docs/guides/evaluation-best-practices)

[All six lessons](../) · [Next lesson · Coding agents](../06-coding-agents/)
