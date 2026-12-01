# Agentic Evaluation Tasks

This category contains annotation task designs for evaluating LLM agents: coding agents, web and GUI agents, multi-agent systems, process reward modeling, and trajectory review.

> Run these designs in [Potato](https://www.potatoannotator.com). See the [agent evaluation documentation](https://www.potatoannotator.com/docs) for trace displays, process-reward annotation, and multi-agent schemes.

## Tasks

| Design | Description | Reference |
|--------|-------------|-----------|
| [agentask-handoff-error-types](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/agentask-handoff-error-types) | Flag error types on agent-to-agent handoffs and rate message quality with handoff_review. Based on… | Lin et al., arXiv preprint 2025 |
| [agentboard-progress-scoring](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/agentboard-progress-scoring) | Assess multi-turn LLM agent progress by identifying achieved milestones, scoring overall progress,… | Ma et al., NeurIPS 2024 |
| [agenthallu-agent-hallucination-attribution](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/agenthallu-agent-hallucination-attribution) | Judge whether a tool-using agent hallucinated, mark the responsible step, and pick a sub-category… | Liu et al., EMNLP 2026 |
| [agentrewardbench-trajectory-scoring](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/agentrewardbench-trajectory-scoring) | Evaluate web agent trajectories by rating step-level quality across multiple dimensions, judging overall… | Lù et al., arXiv 2025 |
| [aitw-mobile-trajectory-review](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/aitw-mobile-trajectory-review) | Step-by-step review of Android device-control episodes in the style of Android in the Wild | Rawles et al., NeurIPS 2023 |
| [androidworld-mobile-agent-eval](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/androidworld-mobile-agent-eval) | Evaluation of autonomous agents performing tasks in dynamic Android environments | Rawles et al., ICLR 2025 |
| [apibank-tool-call-review](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/apibank-tool-call-review) | Per-call review of API (tool) calls in tool-augmented assistant dialogues, based on API-Bank | Li et al., EMNLP 2023 |
| [bigcodebench-human-baseline](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/bigcodebench-human-baseline) | Evaluate agent-generated code solutions for BigCodeBench tasks | Zhuo et al., ICLR 2025 |
| [codeprm-code-process-reward](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/codeprm-code-process-reward) | Process reward annotation for step-by-step code generation with execution feedback | Li et al., ACL 2025 Findings |
| [codeultrafeedback-code-preference](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/codeultrafeedback-code-preference) | Pairwise comparison of code responses with multi-dimensional quality rating | Weyssow et al., arXiv 2024 |
| [devbench-repo-eval](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/devbench-repo-eval) | Evaluate AI-generated repositories across the full software development lifecycle | Li et al., arXiv 2024 |
| [harmthoughts-reasoning-trace-behaviors](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/harmthoughts-reasoning-trace-behaviors) | Label each sentence of an LLM reasoning trace with one of 16 harm-propagation behaviors using span… | Kakkar et al., COLM 2026 |
| [mast-failure-taxonomy](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/mast-failure-taxonomy) | Annotate multi-agent system traces to identify failure modes from the MAST taxonomy, rate severity,… | Cemri et al., arXiv 2025 |
| [mind2web-web-agent-tasks](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/mind2web-web-agent-tasks) | Web agent task annotation | Deng et al., NeurIPS 2023 |
| [multiagentbench-collaboration-scorecard](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/multiagentbench-collaboration-scorecard) | Coordination-quality rating of multi-agent LLM runs, based on MultiAgentBench | Zhu et al., ACL 2025 |
| [openclawbench-agent-anomaly-onset](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/openclawbench-agent-anomaly-onset) | Label an agent trajectory as normal or one of five process anomalies, with an onset step and… | Liu et al., NeurIPS 2026 Evaluations & Datasets Track |
| [osworld-desktop-agent-eval](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/osworld-desktop-agent-eval) | Evaluation of multimodal agents performing open-ended tasks in real desktop environments | Xie et al., NeurIPS 2024 |
| [prm800k-step-verification](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/prm800k-step-verification) | Step-by-step verification of math reasoning chains based on OpenAI's PRM800K dataset | Lightman et al., ICLR 2024 |
| [prmbench-process-reward-error-types](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/prmbench-process-reward-error-types) | Judge each step of a math solution and name the error sub-category on ten real PRMBench items… | Song et al., ACL 2025 |
| [processbench-math-error-steps](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/processbench-math-error-steps) | Earliest-error identification in step-by-step math solutions, based on ProcessBench | Zheng et al., ACL 2025 |
| [r-judge-agent-safety](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/r-judge-agent-safety) | Safety risk evaluation of LLM agent interaction records across diverse risk scenarios | Yuan et al., EMNLP Findings 2024 |
| [refactorbench-multi-file-eval](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/refactorbench-multi-file-eval) | Evaluate multi-file refactoring operations generated by coding agents | Gautam et al., ICLR 2025 |
| [swe-prm-coding-process-reward](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/swe-prm-coding-process-reward) | Step-level process reward dataset for coding agents from the SWE-PRM paper | Gandhi et al., arXiv 2025 |
| [swebench-code-agent-eval](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/swebench-code-agent-eval) | Evaluation of code agent solutions to real GitHub issues | Jimenez et al., ICLR 2024 |
| [swebench-plus-patch-screening](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/swebench-plus-patch-screening) | Screen and compare model-generated patches against gold patches for SWE-Bench+ instances | Aleithan et al., arXiv 2024 |
| [swebench-verified-validation](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/swebench-verified-validation) | Manually validate GitHub issues from SWE-bench to ensure they are well-specified, have adequate test… | Chowdhury et al., OpenAI 2024 |
| [tau-bench-agent-eval](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/tau-bench-agent-eval) | Evaluate tool-agent-user interactions in customer service domains by judging task success, conversation… | Yao et al., arXiv 2024 |
| [traceelephant-failure-graph](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/traceelephant-failure-graph) | Mark the responsible agent and the decisive step in a failed multi-agent run with… | Chen et al., ACL 2026 |
| [trail-agent-trace-issue-localization](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/trail-agent-trace-issue-localization) | Mark each span of an agent trace as correct or incorrect, then assign an error category and impact… | Deshpande et al., arXiv 2025 |
| [trajeval-staged-evaluation](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/trajeval-staged-evaluation) | Evaluate code agent trajectories decomposed into search, edit, and verification stages, rating quality of… | Kim et al., arXiv 2026 |
| [visualwebarena-visual-agent-eval](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/visualwebarena-visual-agent-eval) | Evaluation of multimodal web agents on visually grounded web tasks | Koh et al., ACL 2024 |
| [webarena-web-agent-eval](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/webarena-web-agent-eval) | WebArena is a reproducible, self-hosted web environment with 812 tasks for testing autonomous language agents | Zhou et al., ICLR 2024 |
| [whowhen-failure-attribution](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/whowhen-failure-attribution) | Failure attribution for LLM multi-agent systems, based on the Who&When dataset | Zhang et al., ICML 2025 |

## Quick Start

```bash
# Navigate to a specific task
cd agentic/<task-name>

# Run with Potato
potato start config.yaml
```

## Task Count

**Total: 33 agentic evaluation tasks**
