<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Sayak Naskar. I measure what AI claims. One model, the same replies, and three labelling methods give refusal rates of 1.5%, 37% and 75%.">
</picture>

The chart comes from [my study of AI refusals](https://github.com/hacky1997/RefusalActNotPhrase). The model did not change. Only the way of counting did.

My work is finding problems like this before someone makes a decision on the wrong number. I build AI systems, test them against simple baselines and human judgement, and say plainly what they can and cannot do.

My background is test automation at **TCS** and **Deloitte USI**. I am now an M.Tech researcher at **IIIT Guwahati**, working on language models and how to evaluate them.

## Selected work

### [Pramana](https://github.com/hacky1997/pramana): legal answers you can check
A question-answering system for contracts and statutes that links each answer to its source passage. Searching within the named document put the right document first **93%** of the time, up from 61% with vector search alone, across 814 documents.<br>
**The limit:** its yes/no answers match human labels only 69–74% of the time, so a person still needs to review them.

### [AmbiGuard](https://github.com/hacky1997/ambiguard): can AI tell when a question is unclear?
On the AmbigNQ benchmark, **no system I tested beat chance**, including GPT-4o-mini. Along the way I found two defects in my own published evaluation and [documented them](https://github.com/hacky1997/ambiguard#6-two-silent-bugs-in-the-underlying-research).

### [Whose Emotion?](https://github.com/hacky1997/WhoseEmotionDoTextClassifiersRecover): when the "wrong" answer is human
Emotion classifiers are scored against what the writer felt. Where human readers misjudged the writer, **62–93%** of classifier errors matched the readers' choice. Based on 1,740 training runs.<br>
*Under review, IEEE Transactions on Affective Computing.*

### [Refusal Is an Act, Not a Phrase](https://github.com/hacky1997/RefusalActNotPhrase): the study behind the chart
Tests how far automatic labels can be trusted when comparing AI models, checked against 200 replies reviewed by two people.<br>
*Submitted to Computational Linguistics.*

### [snapfix](https://github.com/hacky1997/snapfix): realistic test data, fewer privacy risks
A Python package that captures a real object, removes sensitive fields by name and writes a reusable test fixture.<br>
`pip install snapfix`

## What you can expect from me

1. **The answer first.** What it means for the decision, then the method.
2. **A fair baseline.** If the simple approach wins, I say so.
3. **The limits in writing.** Known failures sit beside the results.

## Tools

**AI and research:** Python, PyTorch, Hugging Face Transformers, LangGraph<br>
**Engineering:** FastAPI, Docker, GitHub Actions, Jenkins<br>
**Testing:** Java, Selenium, pytest

## Let's talk

If you have an AI system and need to know whether it works, write to me.

[LinkedIn](https://linkedin.com/in/sayak-naskar) · [Portfolio](https://hacky1997.github.io) · [sayaknaskar@gmail.com](mailto:sayaknaskar@gmail.com)
