<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Sayak Naskar. I measure what AI claims. One model, the same replies, and three labelling methods give refusal rates of 1.5%, 37% and 75%.">
</picture>

The chart comes from [my study of AI refusals](https://github.com/hacky1997/RefusalActNotPhrase). The model did not change. Only the way of counting did.

## Who is Sayak?

I'm an AI researcher and engineer. I build language-model systems, train and compare models, and study whether their results can be trusted. I'm doing my M.Tech at **IIIT Guwahati**, with one paper under review and one submitted.

**What I work on**

- **LLM evaluation:** AI judges, human annotation, and what a score really measures
- **Retrieval and agents:** answers with sources, tool use, and protection against prompt attacks
- **Language model research:** fine-tuning, post-training, and how models carry over to new data

Before this I built test automation at TCS and Deloitte USI. It taught me to look for what breaks before people depend on it.

## Selected work

### [Pramana](https://github.com/hacky1997/pramana): an AI agent for legal documents
Answers questions about contracts and statutes, and links each answer to its source passage. I built the retrieval, the research agent, the guardrails and the evaluation.

- Put the right document first **93%** of the time, up from 61% with vector search alone, across 814 documents
- Blocked **95%** of 200 real prompt attacks
- **The limit:** yes/no answers match human labels 69–74% of the time, so a person still needs to review them

`LangGraph` `Chroma` `NeMo Guardrails` `FastAPI` `Langfuse`

### [Refusal Is an Act, Not a Phrase](https://github.com/hacky1997/RefusalActNotPhrase): can AI judges be trusted?
The study behind the chart. I ran **12 model checkpoints** from the Llama, Mistral and OLMo families on 2,267 prompts, then compared two AI judges with human reviewers. The judges agreed when a reply used a stock refusal phrase and often disagreed when it did not.

*Submitted to Computational Linguistics.* `vLLM` `Transformers` `PyTorch`

### [Whose Emotion?](https://github.com/hacky1997/WhoseEmotionDoTextClassifiersRecover): when the "wrong" answer is human
I trained five transformer models over **1,740 runs** and compared their mistakes with human readers. Where readers misjudged the writer, 62–93% of the models' errors matched the readers' choice.

*Under review, IEEE Transactions on Affective Computing.* `PyTorch` `Transformers` `PEFT`

**Also:** [snapfix](https://github.com/hacky1997/snapfix), a Python package that turns real objects into test data and removes sensitive fields by name. `pip install snapfix`

## How I work

1. **The answer first.** What it means for the decision, then the method.
2. **A fair baseline.** If the simple approach wins, I say so.
3. **The limits in writing.** Known failures sit beside the results.

## Let's talk

If you are building with AI and need to know whether it works, write to me.

[LinkedIn](https://linkedin.com/in/sayak-naskar) · [Portfolio](https://hacky1997.github.io) · [Hugging Face](https://huggingface.co/hacky1997) · [sayaknaskar@gmail.com](mailto:sayaknaskar@gmail.com)
