# Multimodal Annotation Tasks

This category contains annotation task designs that combine text with images, charts, memes, or robotic action spaces. In each one the judgment depends on more than one modality at a time.

> Run these designs in [Potato](https://www.potatoannotator.com). See the [documentation](https://www.potatoannotator.com/docs) for multimodal display layouts.

## Tasks

| Design | Description | Reference |
|--------|-------------|-----------|
| [chartinfo-chart-analysis](https://github.com/davidjurgens/potato-showcase/tree/main/multimodal/chartinfo-chart-analysis) | Chart and infographic analysis with structured extraction | Template |
| [clamp-haptic-object-material-labels](https://github.com/davidjurgens/potato-showcase/tree/main/multimodal/robotics/clamp-haptic-object-material-labels) | Re-check released material, surface, and compliance labels for household objects with radio and text… | Thakkar et al., CoRL 2025 |
| [hatred-hateful-memes](https://github.com/davidjurgens/potato-showcase/tree/main/multimodal/hatred-hateful-memes) | Hateful meme detection requiring understanding of both image and text | Hee et al., IJCAI 2023 |
| [lerobot-episode-annotation](https://github.com/davidjurgens/potato-showcase/tree/main/multimodal/lerobot-episode-annotation) | Annotate teleoperated robot demonstrations: synchronized camera streams and per-frame arm signals… | Cadene et al., 2026 |
| [mmbench-multimodal-eval](https://github.com/davidjurgens/potato-showcase/tree/main/multimodal/mmbench-multimodal-eval) | MMBench is a multiple-choice benchmark of about 2,974 questions testing vision-language models across 20… | Liu et al., ECCV 2024 |
| [mmmu-multimodal-understanding](https://github.com/davidjurgens/potato-showcase/tree/main/multimodal/mmmu-multimodal-understanding) | Multi-discipline multimodal QA requiring college-level understanding | Yue et al., CVPR 2024 |
| [mocheg-multimodal-factcheck](https://github.com/davidjurgens/potato-showcase/tree/main/multimodal/mocheg-multimodal-factcheck) | Multimodal fact-checking requiring reasoning over both text and images | Yao et al., SIGIR 2023 |
| [robomind-episode-failure-review](https://github.com/davidjurgens/potato-showcase/tree/main/multimodal/robotics/robomind-episode-failure-review) | Mark phases, judge success or failure, and name the cause from nine failure categories on robot… | Wu et al., RSS 2025 |
| [rt2-robotic-action-annotation](https://github.com/davidjurgens/potato-showcase/tree/main/multimodal/rt2-robotic-action-annotation) | Robotic manipulation task evaluation and action segmentation based on RT-2 | Brohan et al., CoRL 2023 |
| [saycan-robot-planning](https://github.com/davidjurgens/potato-showcase/tree/main/multimodal/saycan-robot-planning) | SayCan grounds a large language model in learned robot skills so a robot can carry out long-horizon… | Ahn et al., CoRL 2022 |
| [scienceqa-multimodal-reasoning](https://github.com/davidjurgens/potato-showcase/tree/main/multimodal/scienceqa-multimodal-reasoning) | Multimodal science question answering with chain-of-thought reasoning, based on ScienceQA. Annotators… | Lu et al., NeurIPS 2022 |
| [socialnav-sub-robot-scene-qa](https://github.com/davidjurgens/potato-showcase/tree/main/multimodal/robotics/socialnav-sub-robot-scene-qa) | Answer 12 multiple-choice scene questions about a person near a navigating robot, with radio and… | Munje et al., CoRL 2025 |
| [soda-eval-social-dialogue](https://github.com/davidjurgens/potato-showcase/tree/main/multimodal/soda-eval-social-dialogue) | Evaluate the quality of socially-grounded dialogues generated through social commonsense contextualization | Mendonca et al., Findings of EMNLP 2024 |
| [videophy2-rollout-evaluation](https://github.com/davidjurgens/potato-showcase/tree/main/multimodal/robotics/videophy2-rollout-evaluation) | Rate generated videos for semantic adherence and physical commonsense, label physical rules, and… | Bansal et al., arXiv 2025 |

## Quick Start

```bash
# Navigate to a specific task
cd multimodal/<task-name>

# Run with Potato
potato start config.yaml
```

## Task Count

**Total: 14 multimodal annotation tasks**
