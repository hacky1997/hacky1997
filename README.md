<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Sayak Naskar. I measure what AI claims. One model, the same replies, and three labelling methods give refusal rates of 1.5%, 37% and 75%.">
</picture>

The chart comes from [my study of AI refusals](https://github.com/hacky1997/RefusalActNotPhrase). The model did not change. Only the way of counting did.

## Who is Sayak?

I'm a quality engineer who became an AI researcher. I have tested websites, banking software, government systems and now language models. The job has stayed the same: **find what breaks before people depend on it.**

| Where | What I tested | What came of it |
|---|---|---|
| Security research | Web applications | Reported [CVE-2020-8825](https://github.com/hacky1997/CVE-2020-8825), a flaw in Vanilla Forums that let attackers plant scripts in a page |
| TCS | Banking and financial software | Cut manual testing effort by 75% |
| Deloitte USI | U.S. government systems | Halved production incidents in six months |
| IIIT Guwahati (M.Tech, now) | Language models | Two papers with journals: one under review, one submitted |

That history shapes how I work with AI. I ask what decision a number will support, then check whether the number deserves the trust.

## Selected work

### [Pramana](https://github.com/hacky1997/pramana): legal answers you can check
A question-answering system for contracts and statutes that links each answer to its source passage. Searching within the named document put the right document first **93%** of the time, up from 61% with vector search alone, across 814 documents.<br>
**The limit:** its yes/no answers match human labels only 69–74% of the time, so a person still needs to review them.

### [Whose Emotion?](https://github.com/hacky1997/WhoseEmotionDoTextClassifiersRecover): when the "wrong" answer is human
Emotion classifiers are scored against what the writer felt. Where human readers misjudged the writer, **62–93%** of classifier errors matched the readers' choice. Based on 1,740 training runs.<br>
*Under review, IEEE Transactions on Affective Computing.*

### [Refusal Is an Act, Not a Phrase](https://github.com/hacky1997/RefusalActNotPhrase): the study behind the chart
Tests how far automatic labels can be trusted when comparing AI models, checked against 200 replies reviewed by two people.<br>
*Submitted to Computational Linguistics.*

### [snapfix](https://github.com/hacky1997/snapfix): realistic test data, fewer privacy risks
A Python package that captures a real object, removes sensitive fields by name and writes a reusable test fixture.<br>
`pip install snapfix`

## What you get when we work together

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
