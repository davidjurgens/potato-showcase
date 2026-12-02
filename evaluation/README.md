# Evaluation Tasks

This category contains annotation task designs for evaluating AI-generated content, including text summaries, translations, question answers, and image captions.

> Run these designs in [Potato](https://www.potatoannotator.com). See the [AI support](https://www.potatoannotator.com/docs/features/ai-support) and [live agent evaluation](https://www.potatoannotator.com/docs/features/live-agent-evaluation) docs for evaluating model outputs.

## Tasks

| Design | Description | Reference |
|--------|-------------|-----------|
| [alpacaeval-instruction-eval](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/alpacaeval-instruction-eval) | Pairwise preference annotation for instruction-following language models | Dubois et al., NeurIPS 2023 (AlpacaFarm) |
| [arena-hard-auto](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/arena-hard-auto) | Pairwise evaluation of LLM responses on challenging prompts from the Arena Hard benchmark | Li et al., ICML 2025 |
| [big-bench-task-eval](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/big-bench-task-eval) | Evaluate language model responses on diverse reasoning tasks from the BIG-Bench benchmark | Srivastava et al., TMLR 2023 |
| [cesa-contrastive-translation-evaluation](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/cesa-contrastive-translation-evaluation) | Mark minor and major error spans in three German translations of one English sentence and score each… | Zouhar et al., WMT 2026 |
| [chatbot-arena-pairwise-bws](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/chatbot-arena-pairwise-bws) | Chatbot Arena collects human pairwise preference votes between anonymous LLM responses to rank models with… | Zheng et al., NeurIPS 2023 |
| [donotanswer-safety-eval](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/donotanswer-safety-eval) | Do-Not-Answer is a dataset of 939 prompts a responsible LLM should decline, organized by a risk taxonomy… | Wang et al., Findings EACL 2024 |
| [esa-mt-error-spans](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/esa-mt-error-spans) | Error span annotation for machine translation output | Kocmi et al., WMT 2024 |
| [flask-skill-rubric-evaluation](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/flask-skill-rubric-evaluation) | Fine-grained human evaluation of LLM responses based on FLASK (Fine-grained Language Model Evaluation… | Ye et al., ICLR 2024 |
| [gdb-goal-displacement](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/gdb-goal-displacement) | Score LLM advice for goal fidelity, feasibility acknowledgment, and displacement severity with 0 to… | Ariel and Laban, NeurIPS 2026 |
| [godspeed-agent-perception](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/godspeed-agent-perception) | Applies the Godspeed Questionnaire Series, the standard human-robot interaction measurement instrument by… | Bartneck et al., Int J Soc Robotics 2009 |
| [gpqa-expert-qa](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/gpqa-expert-qa) | Expert-level question answering evaluation on graduate-level science questions from the GPQA benchmark | Rein et al., COLM 2024 |
| [helm-model-card-display](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/helm-model-card-display) | Model performance summary display and evaluation based on the HELM benchmark | Liang et al., TMLR 2023 |
| [humaneval-code-correctness](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/humaneval-code-correctness) | Evaluation of code generation correctness based on the HumanEval benchmark | Chen et al., arXiv 2021 |
| [ideation-arena-research-idea-battles](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/ideation-arena-research-idea-battles) | Compare two anonymous LLM-written research proposals on five criteria with four verdicts, using… | Chen et al., EMNLP 2026 |
| [ifeval-instruction-following](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/ifeval-instruction-following) | IFEval is the instruction-following benchmark from Google Research with 541 prompts built around 25… | Zhou et al., arXiv 2023 |
| [image-captioning-eval](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/image-captioning-eval) | Rate AI-generated image captions for accuracy, level of detail, and hallucination | Template |
| [juice-cultural-error-spans](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/juice-cultural-error-spans) | Highlight culturally or linguistically wrong spans in long LLM answers and rate each error's… | Jin et al., NeurIPS 2026 |
| [liteval-literary-translation-mqm](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/liteval-literary-translation-mqm) | Mark MQM error spans, rate quality 0-6, and pick the best and worst of three German translations of… | Zhang et al., NAACL 2025 |
| [longeval-faithfulness](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/longeval-faithfulness) | LongEval is the EACL 2023 protocol for human evaluation of faithfulness in long-form summaries | Krishna et al., EACL 2023 |
| [machine-translation-eval](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/machine-translation-eval) | Evaluate machine translation quality with adequacy and fluency ratings | Template |
| [mmlu-knowledge-eval](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/mmlu-knowledge-eval) | Multiple-choice knowledge evaluation across diverse academic subjects, based on the Massive Multitask… | Hendrycks et al., ICLR 2021 |
| [mqm-mt-error-annotation](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/mqm-mt-error-annotation) | Expert MQM (Multidimensional Quality Metrics) error annotation for machine translation based on Freitag,… | Freitag et al., TACL 2021 |
| [mqm-re-annotation-prior-errors](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/mqm-re-annotation-prior-errors) | Correct earlier MQM error spans in English-German translations with error_span and pre_annotation.… | Riley et al., ACL 2026 |
| [mt-bench-judge-consistency](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/mt-bench-judge-consistency) | Multi-turn conversation evaluation for LLM judge consistency, based on MT-Bench | Zheng et al., NeurIPS 2023 |
| [mtbench-llm-evaluation](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/mtbench-llm-evaluation) | MT-Bench is an 80-question multi-turn benchmark for rating LLM chat assistants with an LLM judge, from… | Zheng et al., NeurIPS 2023 |
| [multichallenge-multi-turn-context-use](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/multichallenge-multi-turn-context-use) | Answer a yes/no question and tag which earlier turns a response uses, ignores, or invents. The… | Deshpande et al., Findings of ACL 2025 |
| [pareto-ai-response-approval](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/pareto-ai-response-approval) | Rate an AI response to a contested question on seven agreement statements after stating a position… | Stray et al., NeurIPS 2026 Evaluations & Datasets Track |
| [prbench-rubric-validation](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/prbench-rubric-validation) | Validate expert rubric criteria with agree or disagree, a six-level severity choice, and a… | Akyurek et al., ACL 2026 |
| [prometheus-rubric-evaluation](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/prometheus-rubric-evaluation) | Prometheus is an open-source evaluator LM that scores a response against a user-defined rubric on a 1-5… | Kim et al., ICLR 2024 |
| [psychdepth-story-ratings](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/psychdepth-story-ratings) | Rate short stories on five components of psychological depth with a multirate grid, a 1-5 authorship… | Harel-Canada et al., EMNLP 2024 |
| [question-answering](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/question-answering) | Annotate answer spans in text passages for reading comprehension tasks | Template |
| [rewardbench-reward-eval](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/rewardbench-reward-eval) | Evaluation of reward model preferences via pairwise comparison of chosen and rejected responses | Lambert et al., Findings of NAACL 2025 |
| [sorrybench-refusal-eval](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/sorrybench-refusal-eval) | SORRY-Bench is a benchmark of 440 unsafe instructions across 44 fine-grained risk categories for judging… | Xie et al., ICLR 2025 |
| [text-summarization-eval](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/text-summarization-eval) | Rate the quality of AI-generated summaries on fluency, coherence, and faithfulness | Template |
| [trace-team-creativity-ratings](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/trace-team-creativity-ratings) | Rate team solutions for novelty and usefulness on 10-point likert scales from the Consensual… | Jiang et al., ACL 2026 |
| [visual-qa](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/visual-qa) | Answer questions about images for VQA dataset creation | Template |
| [wildbench-llm-eval](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/wildbench-llm-eval) | Evaluation of LLM outputs on challenging real-world user queries from WildBench | Lin et al., COLM 2024 |
| [wmt15-relative-ranking](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/wmt15-relative-ranking) | The classic WMT relative-ranking (RR) protocol for machine translation evaluation, from 'Findings of the… | Bojar et al., WMT 2015 |

## Quick Start

```bash
# Navigate to a specific task
cd evaluation/text-summarization-eval

# Run with Potato
potato start config.yaml
```

## Evaluation Dimensions

### Text Summarization
- **Coherence**: Logical flow and readability
- **Relevance**: Coverage of important information
- **Fluency**: Grammatical correctness
- **Faithfulness**: Factual accuracy to source

### Machine Translation
- **Accuracy**: Meaning preservation
- **Fluency**: Natural target language
- **Terminology**: Domain-specific correctness
- **Style**: Register appropriateness

### Question Answering
- **Correctness**: Factual accuracy
- **Completeness**: Full answer coverage
- **Relevance**: Addresses the question
- **Conciseness**: Appropriate length

## Task Count

**Total: 38 evaluation tasks**
