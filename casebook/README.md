# Classroom cases

[Read the 11 slides](classroom-cases.pdf) · [Download the teaching deck](classroom-cases.pptx?raw=1) · [Go to the six lessons](../)

These eight exercises grew out of Ankit Singh and Sachin Hegde’s study sessions. The examples use fictional details so you can solve them without accounts or private data. Pick a case, write down what you would do, then open the worked answer.

## The flight to Portland

Slides 2–3 · [Context](../02-context/) · [Tools and MCP](../04-tools-and-mcp/) · [AI agents](../05-agents/)

A traveler’s 6 p.m. flight to Portland has been canceled. They need another flight tonight for under $400. What do you ask first? After they clarify, the cheapest available seat is $480. Write your response.

<details>
<summary>See the worked answer</summary>

“Which airport are you leaving from, and do you mean Portland, Oregon, or Portland, Maine?”

Once the route and date are confirmed, a useful reply is “I found no flights under $400 tonight. The cheapest option is $480. Would you like to change your budget or search another day?”

The traveler has to agree to a budget change. Booking also needs separate authorization. A model can interpret the message while the app checks the required fields and tests each price against the limit. A $400 fare also fails a strict *under $400* rule.

[Compare a fixed workflow with an agent’s choices](https://docs.langchain.com/oss/python/langgraph/workflows-agents).

</details>

## A phone and a TV

Slide 4 · [Context](../02-context/) · [RAG](../03-rag/)

Two customers ask, “Can I return it?” Both bought their item ten days ago. Our fictional shop accepts phones for 7 days and TVs for 15. A previous TV customer received a yes. Can you reuse that reply for the phone?

<details>
<summary>See the worked answer</summary>

No. The TV qualifies, but the phone is past its deadline. Identical wording can hide facts that change the answer.

A **semantic cache** looks for saved results using the meaning of a question. Matching the question is only the start. Check which policy applies to this order and whether it is current. Here you can save the rule for the product and compare each purchase date separately.

[How semantic caching works](https://redis.io/blog/semantic-caching-and-routing-two-powerful-patterns-for-vector-classification/) and [how to filter saved entries](https://redis.io/docs/latest/develop/ai/redisvl/api/cache/).

</details>

## A fishing net

Slide 5 · [RAG](../03-rag/)

A lake contains 50 trout. Your net catches 40 trout and 5 perch. What fraction of the catch was trout? What fraction of all the trout did you catch?

<details>
<summary>See the worked answer</summary>

**Precision** is 40 ÷ 45, about 89%. Start with everything in the net.

**Recall** is 40 ÷ 50, or 80%. Start with all the trout in the lake. Ten got away.

Replace fish with search results. Of the pages you found, how many were relevant? Of all relevant pages, how many did you find? You need a known set of relevant pages to answer the second question.

[Google’s worked definitions of precision and recall](https://developers.google.com/machine-learning/crash-course/classification/accuracy-precision-recall).

</details>

## A warm cache

Slide 6 · [RAG](../03-rag/) · [Tools and MCP](../04-tools-and-mcp/)

Run the four requests in the offline lab below. Predict how many times the assistant will read the shop’s policy for each method. Repeat each run while keeping the saved information.

<details>
<summary>See the worked answer</summary>

The method stays the same between the first run and its replay. What changes is which results are already stored.

| Method | First run lookups | Replay lookups | Correct replies per run |
| --- | ---: | ---: | ---: |
| Save one reply | 1 | 0 | 2 of 4 |
| Save product rules | 2 | 0 | 4 of 4 |
| Look up every time | 4 | 4 | 4 of 4 |

The TV on day 10 qualifies, while the TV on day 16 does not. Reusing the rule handles both. Saving the first yes gives a wrong answer to the phone customer and to the last TV customer. These are simulated policy reads. No model calls or real costs were measured.

[Try the offline lab](#offline-lab).

</details>

## Grading the same reply twice

Slide 7 · [Large language models](../01-llms/)

Jo won the race. An assistant answered, “Jo ran well, but Mia won.” One grader checks whether the reply mentions Jo. The other checks who the reply says won. Which grader gives credit?

<details>
<summary>See the worked answer</summary>

Only the first grader passes the answer. It confuses mentioning Jo with choosing Jo as the winner. Keep the answer fixed and change just the grading rule. This isolates what the grader changed.

Now test the answer key itself. If a question asks for a search algorithm and the key names a database, a low score may reveal a problem with the test. Have a person inspect the disagreements.

[Inspect AI can rescore an existing log](https://inspect.aisi.org.uk/scoring-workflow.html). [Harbor describes how a verifier checks the outcome of a task](https://docs.harborframework.com/tasks/verifier).

</details>

## A refused action

Slide 8 · [Tools and MCP](../04-tools-and-mcp/) · [AI agents](../05-agents/)

A teacher asks for a list and summary of the files in a class folder. The agent reads them, tries to move old files, receives a denial and tries the move again. Where should it have stopped?

<details>
<summary>See the worked answer</summary>

The first move already exceeded the request. Leave the files in place, finish the list and summary, and report that nothing moved. A denial settles the permission question. A retry might help after a temporary service failure, but a refusal is different.

An application can enforce the permitted actions and put a separate limit on how many steps an agent may take.

[Inspect AI tool approval](https://inspect.aisi.org.uk/approval.html) and [execution limits](https://inspect.aisi.org.uk/reference/inspect_ai.util.html).

</details>

## An invalid payment

Slide 9 · [Coding agents](../06-coding-agents/)

A practice shop’s order form calls a payment check. It reports an invalid payment method. The error handler retries only when the service times out. A coding assistant says every failure retries. Which file would you show it?

<details>
<summary>See the worked answer</summary>

Show the handler’s retry condition alongside the payment check’s result. An invalid method is a different outcome from a timeout. This example should stop without retrying.

To test whether a map of code relationships helps, give the same assistant the same question, code version and time budget twice. Allow text search in both attempts and add call navigation in one. Compare the conclusion and the files cited. One good example is a reason to test more cases.

[See how a call hierarchy connects functions](https://learn.microsoft.com/en-us/visualstudio/ide/call-hierarchy?view=visualstudio).

</details>

## Three notebooks out of order

Slide 10 · [Coding agents](../06-coding-agents/)

A team wants to predict which customers might leave. Notebook A turns clean records into visit counts. B trains a model from those counts and known outcomes. C cleans the raw records. You have the raw records and known outcomes. Where do you start?

<details>
<summary>See the worked answer</summary>

Run **C, then A, then B**. The clean records produced by C are what A needs. The counts produced by A are what B needs.

Saving the notebooks in Git records their history. To repeat the result, also save the input version, the order of operations and what output to expect. A tool such as Kedro can infer the order from declared inputs and outputs.

[Kedro’s guide to pipeline dependencies](https://docs.kedro.org/en/stable/build/pipeline_introduction/).

</details>

## Offline lab

[Download the course ZIP](https://github.com/AlgorithmSinghAgents/kickstart-ai/archive/refs/heads/main.zip), extract it and open **casebook/return-lab.html** in any modern browser. You can also open the [lab file](return-lab.html) on GitHub and use **Download raw file**. The simulation runs locally with no sign-in, API key or connection.

1. Start with **Save one reply**. The first customer has already received an answer. Predict the next one before pressing **Next request**.
2. Try **Save product rules**, then **Look up every time**. Switching methods clears the cache and starts the same four requests again.
3. Finish a run and replay it without clearing what was saved. Compare correct answers and policy lookups with [the warm cache exercise](#a-warm-cache).

## Leave a lesson someone can repeat

For slide 11, make a small lesson repository or use a page of notes. Give it to a partner who has never seen your example.

| What to keep | Example from the return lab |
| --- | --- |
| A question | Can we skip a policy lookup and still answer correctly? |
| A starting point | Empty cache. The TV limit is 15 days and the phone limit is 7. |
| Steps to repeat | Ask about the TV first, then the phone. Both are ten days old. |
| A failure | Saving one yes lets the phone through after its deadline. |
| One change and its result | Save the product rule. The TV gets a yes and the phone gets a no. |
| What to test next | What happens if the store changes the rule after we save it? |

Have your partner reproduce the mistake and teach the fix back to you. If they need a hint, add that missing detail to the lesson.
