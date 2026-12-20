# Introduction to LLMs

See how a model uses tokens to finish a sentence. Decide when you need a separate source to check an answer.

[Read the 6 slides](01-llms.pdf) · [Download PowerPoint with speaker notes](01-llms.pptx?raw=1)

**Sachin’s original slides**

[Where LLMs fit in the AI family](../sachin-slides/sachin-04.png) · [How an LLM predicts text](../sachin-slides/sachin-05.png) · [Full chapter](../sachin-slides/README.md#how-llms-work)

## Finish the sentence

Try completing both sentences. Which one would you check before you sent a message to your class?

- The capital of France is …
- Our club’s next meeting is …

<details>
<summary>Compare your answer</summary>

Paris is the capital of France. For the meeting time, check the latest club announcement or calendar. The model may produce a convincing date without ever seeing the schedule.

</details>

## Change one detail

In the example chart, does 92% describe how often the word “Paris” is correct?

<details>
<summary>See what changes</summary>

No. The invented distribution gives “Paris” a 92% chance of being the next token for that particular input. “Located” could also start a correct continuation.

</details>

## Try another case

[Grade a wrong answer that mentions the right name](../casebook/README.md#grading-the-same-reply-twice).

## Further reading

- [How text becomes tokens](https://help.openai.com/en/articles/4936856-what-are-tokens-and-how-to-count-them)
- [How a language model predicts text](https://developers.google.com/machine-learning/crash-course/llm/transformers)

[All six lessons](../) · [Next lesson · Context](../02-context/)
