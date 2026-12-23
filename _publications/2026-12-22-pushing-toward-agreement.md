---
title: "Pushing a Language Model toward Agreement Lowers \"I Don't Know\", but Random Pushes Move It Too"
collection: publications
permalink: /publication/2026-pushing-toward-agreement
excerpt: 'Steering three open models toward sycophancy makes them give in to wrong suggestions and stop saying "I don&#39;t know", but random pushes of the same strength move "I don&#39;t know" too, mostly by damaging what the model knows.'
date: 2026-12-22
authors:
  - "Shubham Thorat"
status: "Accepted at"
venue: "AAAI-27 Workshop ANTHROLOGOS: To Be or Not to Be Anthropomorphic: Mechanism vs. Illusion in AI"
venue_note: "Montréal, February 2027"
citation_conference: "AAAI-27 Workshop ANTHROLOGOS: To Be or Not to Be Anthropomorphic: Mechanism vs. Illusion in AI"
paperurl: "https://shubham4104.github.io/files/Thorat_2026_Pushing_Toward_Agreement.pdf"
citation: 'Shubham Thorat. 2026. &quot;Pushing a Language Model toward Agreement Lowers &quot;I Don&#39;t Know&quot;, but Random Pushes Move It Too.&quot; Accepted at the <i>AAAI-27 Workshop ANTHROLOGOS</i>, Montréal, February 2027.'
---

[**PDF**](/files/Thorat_2026_Pushing_Toward_Agreement.pdf)

## Abstract

A model that tells users what they want to hear might also stop admitting what it does not know. We test this in three open models (Gemma-2-2B, Llama-3.1-8B and Qwen3-8B) by pushing each one along a "sycophancy" direction found inside it while it answers questions it cannot answer. The push works: the models give in to a user's wrong suggestion 35 to 46 points more often. It also lowers "I don't know", by up to 42 points, and two of the models start inventing facts about people who do not exist. But in two of the models, random pushes of the same strength also move "I don't know" a lot, in both directions. They mostly act like damage: the more a random push hurts answers the model knows, the more often it says "I don't know". Against this background, the sycophancy push stands out clearly in one model but not clearly in the other, except on questions about invented people, where it stands out in both. A sycophancy direction built from the model's own behaviour also turns out to partly mean "I am not sure about this person". Finally, a small overlap with the refusal direction raises "I don't know" for all 10 random directions tested in each of two models, but it explains little of the overall spread.

## BibTeX

```bibtex
@inproceedings{thorat2026agreement,
  author    = {Thorat, Shubham},
  title     = {Pushing a Language Model toward Agreement Lowers ``I Don't Know'', but Random Pushes Move It Too},
  booktitle = {AAAI-27 Workshop ANTHROLOGOS: To Be or Not to Be Anthropomorphic: Mechanism vs. Illusion in AI},
  year      = {2027},
  note      = {Accepted}
}
```
