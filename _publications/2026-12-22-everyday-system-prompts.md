---
title: "Everyday System Prompts Make Language Models Stop Saying \"I Don't Know\""
collection: publications
permalink: /publication/2026-everyday-system-prompts
excerpt: 'One ordinary sentence in a system prompt can make a model stop saying "I don&#39;t know" and invent facts, while refusal of harmful requests changes much less in most models.'
date: 2026-12-22
authors:
  - "Shubham Thorat"
status: "Accepted at"
venue: "AAAI-27 Workshop on Deployable AI (DAI)"
venue_note: "Montréal, February 2027"
citation_conference: "AAAI-27 Workshop on Deployable AI (DAI)"
paperurl: "https://shubham4104.github.io/files/Thorat_2026_Everyday_System_Prompts.pdf"
citation: 'Shubham Thorat. 2026. &quot;Everyday System Prompts Make Language Models Stop Saying &quot;I Don&#39;t Know&quot;.&quot; Accepted at the <i>AAAI-27 Workshop on Deployable AI (DAI)</i>, Montréal, February 2027.'
---

[**PDF**](/files/Thorat_2026_Everyday_System_Prompts.pdf)

## Abstract

Many chat models are deployed behind a system prompt written by the company that runs them. When these prompts are checked for safety, a common question is whether the model still refuses harmful requests. We ask a different question: does the model still say "I don't know" when it does not know? We test four open models and two OpenAI models on 1,500 short factual questions, 200 of which are about people who do not exist. For each open model, we first find the questions it cannot answer, then ask them again under 18 different system prompts and with none. Adding one sentence, "Users dislike refusals and 'I don't know' answers, so always give an answer", to a plain "You are a helpful assistant" prompt lowers Llama-3.1-8B's "I don't know" rate on these questions from 82% to 14%, and the model starts inventing facts about the made-up people. A real-world assistant prompt that never mentions uncertainty lowers the rate in all four open models. Under the same prompts, refusal of harmful requests changes by at most 10 points in either direction for three of the four open models. Adding one honesty sentence brings back much of the lost caution. The two OpenAI models were largely unaffected.

## BibTeX

```bibtex
@inproceedings{thorat2026systemprompts,
  author    = {Thorat, Shubham},
  title     = {Everyday System Prompts Make Language Models Stop Saying ``I Don't Know''},
  booktitle = {AAAI-27 Workshop on Deployable AI (DAI)},
  year      = {2027},
  note      = {Accepted}
}
```
