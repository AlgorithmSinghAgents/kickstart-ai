# Tools and MCP

Trace a forecast request from the model to a working service. See how an app can discover tools through the Model Context Protocol (MCP).

[Read the 6 slides](04-tools-and-mcp.pdf) · [Download PowerPoint with speaker notes](04-tools-and-mcp.pptx?raw=1)

**Sachin’s original slides**

[Tool calls](../sachin-slides/sachin-23.png) · [MCP](../sachin-slides/sachin-24.png)

## Draw the approval boundary

A class organizer asks an assistant to check the Paris forecast and draft an email for a trip. The app has access to a weather service and an email account. Name the last action it can take under that request.

<details>
<summary>Compare your answer</summary>

The assistant can check the forecast and prepare the draft for review. Sending the email requires a separate instruction. A tool being available does not establish permission to use it.

</details>

## Change one detail

The weather service times out. What should the draft say?

<details>
<summary>See what changes</summary>

Say that the current forecast is unavailable. Leave out the example’s 90% figure. Ask whether to try again or leave a space for the organizer to fill.

</details>

## Try another case

[Decide whether a refused action should run again](../casebook/README.md#a-refused-action).

## Further reading

- [How applications run tool calls](https://platform.openai.com/docs/guides/function-calling)
- [MCP hosts, clients and servers](https://modelcontextprotocol.io/docs/learn/architecture)

[All six lessons](../) · [Next lesson · AI agents](../05-agents/)
