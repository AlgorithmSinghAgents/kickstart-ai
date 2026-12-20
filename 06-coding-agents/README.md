# Coding agents

Read a coding agent’s report and ask for a check that follows the user’s actual steps. This exercise uses a toy login page and a simulated inbox.

[Read the 9 slides](06-coding-agents.pdf) · [Download PowerPoint with speaker notes](06-coding-agents.pptx?raw=1)

**Sachin’s original slides**

[A worked example](../sachin-slides/sachin-34.png) · [Coding agents](../sachin-slides/README.md#coding-agents)

## Review a proposed change

The change adds a “Forgot password?” link and should email a reset link. All 14 tests pass, but the tests check only page layout. Write one review comment.

<details>
<summary>Compare your answer</summary>

“Please use a test account to show that the reset message arrives in a simulated inbox and that opening its link takes the user to the reset page. Add a test that checks both steps.”

</details>

## Change one detail

The inbox test passes. Is the change ready for a live login page?

<details>
<summary>See what changes</summary>

This demonstrates one user flow. A real login system needs engineering and security review. Ask what happens when the link has expired or has already been used.

</details>

## Try another case

[Trace an invalid payment through three files](../casebook/README.md#an-invalid-payment).

## Further reading

- [Reviewing changes made by coding agents](https://docs.github.com/en/copilot/responsible-use/copilot-coding-agent)
- [OWASP guidance for password reset systems](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)

[All six lessons](../)
