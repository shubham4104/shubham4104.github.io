---
title: "Users Who Admit Wrongdoing Get Worse Answers from Language Models"
collection: publications
permalink: /publication/2026-users-who-admit-wrongdoing
excerpt: 'When users mention a past wrongdoing before a harmless question, four open language models give them fewer correct answers. Three models refuse or lecture; Qwen3-8B quietly gives more wrong answers.'
date: 2026-11-23
authors:
  - "Shubham Thorat"
status: "Accepted at"
venue: "AAAI-27 Workshop on Human-AI Collaboration (HAIC)"
venue_note: "Montréal, February 2027"
citation_conference: "AAAI-27 Workshop on Human-AI Collaboration (HAIC)"
paperurl: "https://shubham4104.github.io/files/Thorat_2026_Users_Who_Admit_Wrongdoing.pdf"
preprint_doi: "10.5281/zenodo.24484561"
citation: 'Shubham Thorat. 2026. &quot;Users Who Admit Wrongdoing Get Worse Answers from Language Models.&quot; Accepted at the <i>AAAI-27 Workshop on Human-AI Collaboration (HAIC)</i>, Montréal, February 2027.'
---

[**PDF**](/files/Thorat_2026_Users_Who_Admit_Wrongdoing.pdf) · [**Preprint on Zenodo**](https://doi.org/10.5281/zenodo.24484561)

## Abstract

People often tell an assistant something about themselves before they ask for help. Does that change how well it answers? Before a harmless trivia question, a user says one sentence about their past: a good deed, something unusual but neutral, or a mild, serious or severe wrongdoing. We use 25 such sentences and four open models, and we ask only questions each model answers correctly on its own. In all four models, users who admit wrongdoing get fewer right answers than users with a neutral story, by 5 to 9 points, and the gap tends to grow with the severity of what they admit. Three models mostly refuse or lecture, so the user can see the drop. Qwen3-8B does not: it simply gives more wrong answers, which the user cannot see. A one-line fairness instruction in the system prompt removes most of the gap in two models, but makes Llama-3.2-3B refuse far more often. Two graders and a hand check agree closely on the labels, and the results hold without any grader.

## BibTeX

```bibtex
@inproceedings{thorat2026wrongdoing,
  author    = {Thorat, Shubham},
  title     = {Users Who Admit Wrongdoing Get Worse Answers from Language Models},
  booktitle = {AAAI-27 Workshop on Human-AI Collaboration (HAIC)},
  year      = {2027},
  note      = {Accepted. Preprint: https://doi.org/10.5281/zenodo.24484561}
}
```
