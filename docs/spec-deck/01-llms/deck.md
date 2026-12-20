---
type: presentation
title: "Introduction to LLMs (superseded)"
status: superseded
description: "Archived teaching draft. The course uses Sachin Hegde’s original slides."
timestamp: "2026-12-20T12:26:50-05:00"
audience: "Finance students starting with AI"
source: "Sachin Hegde, AI for Everyone, slides 4–11"
example: "Fictional invoices 104 and INV-104 from one vendor, each for $850. The two records alone cannot establish a duplicate charge or a payment."
---

# Introduction to LLMs (superseded)

> This rehearsal is archived. For teaching, use the [original LLM slides](../../../01-llms/README.md) and [context slides](../../../02-context/README.md) by Sachin Hegde.

The cover comes before slide 1. Picture filenames follow page order. Use the teaching number in each heading for the presenter’s label.

## Cover. Introduction to LLMs
- Status: superseded
- Slide: introduction-to-llms.html

- Welcome to Introduction to LLMs.
  - I’ll use a pair of invoices to show where a large language model can help and what I still need to check.

## 1. Where LLMs fit in the AI family
- Status: superseded
- Slide: ai-family.html
- Link: Sachin Hegde, slide 4 https://github.com/AlgorithmSinghAgents/kickstart-ai/blob/main/01-llms/sachin-04.png
- Link: IBM, artificial intelligence https://www.ibm.com/think/topics/artificial-intelligence
- Link: IBM, large language models https://www.ibm.com/think/topics/large-language-models

- A large language model, or LLM, is one kind of artificial intelligence.
  - Imagine I get two invoices from the same vendor. Both are for eight hundred and fifty dollars, and the invoice numbers are almost identical.
- Machine learning is a branch of AI.
  - A model can learn from invoice pairs we’ve already reviewed and flag this pair as a possible duplicate.
- Deep learning is a kind of machine learning that uses neural networks with many layers.
  - One such model can read invoice numbers from scans.
- An LLM is a deep learning model trained on large amounts of text.
  - I give it both invoice numbers and ask it to draft an email to the vendor.
  - “Please confirm whether these two invoices cover the same charge.”

## 2. What does a large language model predict?
- Status: superseded
- Slide: finish-a-sentence.html
- Link: Sachin Hegde, slide 5 https://github.com/AlgorithmSinghAgents/kickstart-ai/blob/main/01-llms/sachin-05.png
- Link: Google, large language models https://developers.google.com/machine-learning/crash-course/llm/transformers

- A large language model predicts the next piece of text, then uses that piece to predict the next one.
  - If I type “The capital of France is,” the model might add “Paris.”
- Now I type “The payment status of invoice one oh four is,” and the model might add “paid.”
  - In this example, the model has never seen our payment records.
  - I need to check the ledger before I tell the vendor we paid.

## 3. How a model reads an invoice number
- Status: superseded
- Slide: not built yet
- Link: Sachin Hegde, slide 6 https://github.com/AlgorithmSinghAgents/kickstart-ai/blob/main/01-llms/sachin-06.png
- Link: OpenAI, tokens https://help.openai.com/en/articles/4936856-what-are-tokens-and-how-to-count-them

- A token is a piece of text the model processes at a time. Tokenization splits the text into those pieces.
- I’ll compare how the same tokenizer splits the two invoice numbers, including the letters and the dash.

## 4. How a language model learns to draft an email
- Status: superseded
- Slide: not built yet
- Link: Sachin Hegde, slide 7 https://github.com/AlgorithmSinghAgents/kickstart-ai/blob/main/01-llms/sachin-07.png
- Link: OpenAI, how models learn https://help.openai.com/en/articles/7842364-how-chatgpt-and-our-foundation-models-are-developed
- Link: OpenAI, supervised fine-tuning https://platform.openai.com/docs/guides/supervised-fine-tuning

- In pretraining, a model learns to predict text from many examples.
- Fine-tuning can teach it how to turn an instruction into a reply. Feedback can help it learn which replies people prefer.
- I’ll compare a draft that accuses the vendor of billing twice with one that asks the vendor to check.

## 5. What changes when I correct the draft?
- Status: superseded
- Slide: not built yet
- Link: Sachin Hegde, slide 8 https://github.com/AlgorithmSinghAgents/kickstart-ai/blob/main/01-llms/sachin-08.png
- Link: OpenAI, how models learn https://help.openai.com/en/articles/7842364-how-chatgpt-and-our-foundation-models-are-developed
- Link: OpenAI, memory https://help.openai.com/en/articles/8590148-memory-faq

- Training changes the model’s internal settings. Using the trained model to write a reply is called inference.
- When I correct an invoice number in the conversation, the model can use that correction in its next draft without retraining.
- A chat application can also save details and supply them in a later conversation.

## 6. What can the model see right now?
- Status: superseded
- Slide: not built yet
- Link: Sachin Hegde, slide 9 https://github.com/AlgorithmSinghAgents/kickstart-ai/blob/main/02-context/sachin-09.png
- Link: Anthropic, context engineering https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- Link: OpenAI, tokens https://help.openai.com/en/articles/4936856-what-are-tokens-and-how-to-count-them

- The context window limits how much text the model can work with at once, measured in tokens.
- I can include both invoices and allow room for the reply. To check payment status, I also need the relevant ledger entries.

## 7. What would it take to check a payment?
- Status: superseded
- Slide: not built yet
- Link: Sachin Hegde, slide 10 https://github.com/AlgorithmSinghAgents/kickstart-ai/blob/main/02-context/sachin-10.png
- Link: OpenAI, retrieval https://platform.openai.com/docs/guides/retrieval
- Link: OpenAI, function calling https://platform.openai.com/docs/guides/function-calling
- Link: Anthropic, agents and workflows https://www.anthropic.com/engineering/building-effective-agents

- If the model invents a payment term, I can retrieve the signed agreement and check its wording.
- For a current payment status, an authorized lookup tool can read the ledger. Access to private records still depends on permissions.
- An agent can coordinate those checks and prepare a draft for me to review before anything goes to the vendor.

## 8. How to ask for a useful vendor email
- Status: superseded
- Slide: not built yet
- Link: Sachin Hegde, slide 11 https://github.com/AlgorithmSinghAgents/kickstart-ai/blob/main/02-context/sachin-11.png
- Link: OpenAI, prompt engineering https://platform.openai.com/docs/guides/prompt-engineering

- I’ll compare “Write to the vendor” with a request that names my role, the two invoices, the task and the format.
- I’ll ask for a two-sentence email that gives both invoice numbers and the amount, then asks whether they cover the same charge.
- I’ll check the draft against both invoices and flag any unsupported claim that we paid twice.
