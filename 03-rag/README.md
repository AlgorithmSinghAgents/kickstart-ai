# Retrieval-augmented generation (RAG)

Find the passage that supports each part of an answer. See why a missing condition or page can change the advice.

[Read the 9 slides](03-rag.pdf) · [Download PowerPoint with speaker notes](03-rag.pptx?raw=1)

**Sachin’s original slides**

[The open-book exam](../sachin-slides/sachin-13.png) · [Retrieval and context](../sachin-slides/README.md#retrieval-and-context)

## Answer with one page missing

An employee asks how much leave they can take and whether they can split it. You have just one sentence from a fictional handbook.

> Eligible employees receive 26 weeks of paid parental leave.

<details>
<summary>Compare your answer</summary>

“If you qualify, page 12 says you receive 26 weeks of paid parental leave. I need the scheduling rule to tell you whether you can split it.”

</details>

## Change one detail

Page 13 says leave may be taken in up to two blocks within 12 months. What changes?

<details>
<summary>See what changes</summary>

You can now explain the split. Cite page 12 for the amount and page 13 for the schedule. You still need the eligibility rules to determine whether this person qualifies.

</details>

## Try another case

[Use a fishing net to explain precision and recall](../casebook/README.md#a-fishing-net). You can also [replay four returns in the offline lab](../casebook/README.md#offline-lab).

## Further reading

- [How retrieval works](https://platform.openai.com/docs/guides/retrieval)
- [Combining keyword and similarity search](https://learn.microsoft.com/en-us/azure/search/hybrid-search-overview)

[All six lessons](../) · [Next lesson · Tools and MCP](../04-tools-and-mcp/)
