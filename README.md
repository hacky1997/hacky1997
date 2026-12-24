# Sayak Naskar

**I test whether AI systems actually work, and report it when they don't.**

Quality engineer turned applied AI researcher. Test automation at TCS and Deloitte USI, now M.Tech research in NLP and LLM evaluation at IIIT Guwahati.

## Selected work

| Question | What I found | Repo |
|---|---|---|
| Can a legal assistant show its evidence? | Searching within the named document put the right document first **93%** of the time, against 61% for plain vector search (814 documents). Yes/No answers are still right only 69–74% of the time, so it is not ready to use unsupervised. | [pramana](https://github.com/hacky1997/pramana) |
| Can a system tell when a question is ambiguous? | On the AmbigNQ benchmark, no system tested beat chance, GPT-4o-mini included. On a small set where the ambiguity is visible in the text, GPT-4o-mini reached 87%. The work also exposed two defects in my own published evaluation, which I documented. | [ambiguard](https://github.com/hacky1997/ambiguard) |
| When an emotion classifier is "wrong", is it? | Where readers misjudged the writer, **62–93%** of classifier errors matched the readers' choice. 1,740 training runs. Paper under review. | [WhoseEmotion](https://github.com/hacky1997/WhoseEmotionDoTextClassifiersRecover) |
| Can we trust automatic refusal counts? | On unsafe prompts, one model's refusal rate read **1.5%, 37% or 75%** depending on the labeller. Paper submitted. | [RefusalActNotPhrase](https://github.com/hacky1997/RefusalActNotPhrase) |
| How do teams get realistic test data without leaking customer data? | A Python package that captures real objects, removes sensitive fields by name and writes the test fixture. `pip install snapfix` | [snapfix](https://github.com/hacky1997/snapfix) |

## How I work

- **Start with the decision.** Each project opens with a question someone needs answered.
- **Measure against a baseline.** If a simple method wins, the README says so.
- **Publish the limits.** Known failures sit next to the results.

## Tools

Python, Java, PyTorch, Hugging Face Transformers, LangGraph, FastAPI, Docker, GitHub Actions, Jenkins, Selenium

## Contact

[LinkedIn](https://linkedin.com/in/sayak-naskar) · [Portfolio](https://hacky1997.github.io) · sayaknaskar@gmail.com
