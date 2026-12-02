# Annotation Type Reference

A guide to the 72 annotation types used in this showcase, with example configurations for each. [Potato](https://www.potatoannotator.com) supports more scheme types than these; the [annotation types documentation](https://www.potatoannotator.com/docs/annotation-types/radio-multiselect) has the full list.

---

## radio

**Description:** Single-choice selection from a list of mutually exclusive labels, for classification tasks where exactly one option applies.

**Required fields:**
- `labels`: Non-empty list of label strings

**Example tasks:**
- [GoEmotions](https://github.com/davidjurgens/potato-showcase/tree/main/text/emotion-sentiment/goemotions) -- Fine-grained emotion classification
- [ToxiGen Implicit Hate Speech](https://github.com/davidjurgens/potato-showcase/tree/main/text/bias-toxicity/toxigen-implicit-hate) -- Implicit hate speech detection and classification
- [Stance Detection (VAST)](https://github.com/davidjurgens/potato-showcase/tree/main/text/argumentation-stance/stance-detection) -- Zero-shot stance detection toward topics

---

## multiselect

**Description:** Multi-label selection where annotators can choose one or more labels from a list. Used when multiple categories can apply simultaneously to a single item.

**Required fields:**
- `labels`: Non-empty list of label strings

**Example tasks:**
- [GoEmotions](https://github.com/davidjurgens/potato-showcase/tree/main/text/emotion-sentiment/goemotions) -- Multi-label emotion tagging with 27+ categories
- [PASCAL VOC](https://github.com/davidjurgens/potato-showcase/tree/main/image/classification/pascal-voc) -- Multi-label object category annotation
- [SemEval Emotion Detection](https://github.com/davidjurgens/potato-showcase/tree/main/text/emotion-sentiment/semeval-emotion-detection) -- Multi-label tweet emotion classification

---

## text

**Description:** Free-text input field for open-ended responses. Used for tasks requiring written explanations, translations, captions, or any unstructured textual annotation.

**Required fields:**
- No extra required fields beyond standard scheme fields

**Example tasks:**
- [TriviaQA](https://github.com/davidjurgens/potato-showcase/tree/main/text/question-answering/triviaqa-reading-comprehension) -- Reading comprehension with free-text answers
- [Politeness Annotation](https://github.com/davidjurgens/potato-showcase/tree/main/text/computational-social-science/politeness-annotation) -- Text rewrite suggestions for politeness transfer
- [WavCaps Audio Captioning](https://github.com/davidjurgens/potato-showcase/tree/main/audio/wavcaps-audio-captioning) -- Free-text audio descriptions

---

## likert

**Description:** Ordinal rating scale for measuring degree or intensity. Produces a fixed set of ordered response levels (e.g., 1-5 stars, Strongly Disagree to Strongly Agree).

**Required fields (one of):**
- `labels`: List of ordered label strings, OR
- `min_label`, `max_label`, `size`: Endpoint labels and scale size (integer >= 2)

**Example tasks:**
- [HelpSteer Multi-Attribute Rating](https://github.com/davidjurgens/potato-showcase/tree/main/preference-learning/helpsteer-multiattribute-rating) -- Multi-dimensional quality rating on 0-4 scales
- [Stance Detection (VAST)](https://github.com/davidjurgens/potato-showcase/tree/main/text/argumentation-stance/stance-detection) -- Confidence rating for stance judgments
- [VoiceMOS Quality Assessment](https://github.com/davidjurgens/potato-showcase/tree/main/audio/voicemos-quality-assessment) -- Speech synthesis quality ratings
- See also [SingMOS-Pro Singing Quality Rating](https://github.com/davidjurgens/potato-showcase/tree/main/audio/listening-tests/singmos-pro-singing-quality) -- Rate the overall quality, lyrics, and melody of singing clips with listening_test and likert schemes. Items are illustrative, with synthetic audio.
- See also [GeneVA Artifact Tracks in AI-Generated Video](https://github.com/davidjurgens/potato-showcase/tree/main/video/geneva-ai-video-artifacts) -- Video tracking and Likert ratings for artifacts in AI-generated video from the GeneVA protocol. Sample clips and prompts are illustrative.

---

## slider

**Description:** Continuous or semi-continuous numeric scale with a draggable handle. Used when fine-grained numeric ratings are needed rather than discrete categories.

**Required fields (one of):**
- `labels`: List of label strings for discrete positions, OR
- `min_value`, `max_value`, `starting_value`: Numeric range and initial position

**Example tasks:**
- [STS Benchmark](https://github.com/davidjurgens/potato-showcase/tree/main/text/semantic-similarity/stsb-sentence-similarity) -- Continuous 0-5 semantic similarity scoring
- [Automated Essay Scoring](https://github.com/davidjurgens/potato-showcase/tree/main/text/education/automated-essay-scoring) -- Holistic essay quality rating
- [Semantic Similarity Template](https://github.com/davidjurgens/potato-showcase/tree/main/templates/text/semantic-similarity) -- Reusable slider-based similarity template

---

## span

**Description:** Text span annotation where annotators highlight words or character ranges and assign labels. Used for NER, keyphrase extraction, and other in-text markup.

**Required fields:**
- `labels`: Non-empty list of span label strings

**Example tasks:**
- [WNUT-2017 Emerging Entities](https://github.com/davidjurgens/potato-showcase/tree/main/text/named-entity-recognition/wnut2017-emerging-entities) -- Named entity recognition in social media text
- [FAVA Hallucination Spans](https://github.com/davidjurgens/potato-showcase/tree/main/text/fact-verification/fava-hallucination-spans) -- Fine-grained hallucination span detection
- [Toxic Spans](https://github.com/davidjurgens/potato-showcase/tree/main/text/hate-speech-moderation/toxic-spans) -- Character-level toxicity span identification

---

## span_link

**Description:** Relation annotation between two text spans. Annotators first mark entity or event spans, then draw typed links between them to represent relationships such as causation, part-of, or semantic roles.

**Required fields:**
- No extra required fields beyond standard scheme fields

**Example tasks:**
- [MultiTACRED](https://github.com/davidjurgens/potato-showcase/tree/main/text/relation-extraction/multitacred-multilingual-relations) -- Multilingual relation extraction with 41 relation types
- [CrossRE](https://github.com/davidjurgens/potato-showcase/tree/main/text/relation-extraction/crossre-cross-domain-relations) -- Cross-domain relation extraction across 6 domains
- [RadGraph-XL](https://github.com/davidjurgens/potato-showcase/tree/main/text/relation-extraction/radgraph-radiology-relations) -- Radiology entity and relation extraction
- See also [CEDAR Argument Mining in Chinese Debates](https://github.com/davidjurgens/potato-showcase/tree/main/text/argumentation-stance/cedar-chinese-debate-argument-mining) -- Mark claims with a stance attribute, evidence, and rhetorical figures in Chinese debate speeches…
- See also [DocRED Document-Level Relation Extraction](https://github.com/davidjurgens/potato-showcase/tree/main/text/information-extraction/docred-document-relation-extraction) -- Mark entities and link them with relations using span and span_link, plus an hf-relation model_training block. Sample documents are original and illustrative.
- See also [LitVISTA Narrative Orchestration in Literary Text](https://github.com/davidjurgens/potato-showcase/tree/main/text/discourse/litvista-narrative-orchestration) -- Mark event anchors as Impulse, Resonance, or Pause and link them with span and span_link schemes.…
- See also [BeLAS Repetitions in Autistic Children's Speech](https://github.com/davidjurgens/potato-showcase/tree/main/text/linguistics/belas-autistic-child-repetitions) -- Mark utterances in French and Dutch transcripts and link each repetition to its source, using span…

---

## select

**Description:** Dropdown selection from a list of options. Similar to radio but rendered as a dropdown menu, useful when the number of options is large and would be unwieldy as radio buttons.

**Required fields:**
- `labels`: Non-empty list of label strings

**Example tasks:**
- [WSD SemEval-2007](https://github.com/davidjurgens/potato-showcase/tree/main/text/word-sense/wsd-semeval2007) -- Word sense disambiguation from sense inventories
- [MS MARCO Passage Ranking](https://github.com/davidjurgens/potato-showcase/tree/main/text/information-retrieval/msmarco-passage-ranking) -- Graded passage relevance selection
- [Financial PhraseBank](https://github.com/davidjurgens/potato-showcase/tree/main/text/financial/financial-phrasebank-sentiment) -- Financial sentiment classification via dropdown

---

## number

**Description:** Numeric input field for entering integer or decimal values. Used for counting, scoring, or any task requiring a precise numeric response.

**Required fields:**
- No extra required fields beyond standard scheme fields

**Example tasks:**
- [SemEval-2018 Event Counting](https://github.com/davidjurgens/potato-showcase/tree/main/semeval/2018/task05-event-counting) -- Counting events and participants in news
- [GPQA Expert QA](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/gpqa-expert-qa) -- Graduate-level science question evaluation
- [BIG-Bench Task Evaluation](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/big-bench-task-eval) -- Confidence scoring for model outputs
- See also [OpenClawBench Agent Process Anomalies](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/openclawbench-agent-anomaly-onset) -- Label an agent trajectory as normal or one of five process anomalies, with an onset step and rationale, using agent_trace, radio, and text. Items are real.
- See also [TraceElephant Failure Attribution on an Agent Graph](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/traceelephant-failure-graph) -- Mark the responsible agent and the decisive step in a failed multi-agent run with agent_interaction_graph and number. Sample traces are illustrative.

---

## multirate

**Description:** Rate multiple items on the same scale simultaneously. Displays a matrix where rows are items (e.g., model responses, attributes) and columns are rating levels.

**Required fields:**
- `labels`: List of rating level strings
- `options` or `options_from_data`: List of items to rate, or a data field name to pull items from

**Example tasks:**
- [UltraFeedback Multi-Aspect](https://github.com/davidjurgens/potato-showcase/tree/main/preference-learning/ultrafeedback-multiaspect) -- Rate AI responses on helpfulness, honesty, instruction-following, and truthfulness
- [SemEval Sentiment Multi-Rating](https://github.com/davidjurgens/potato-showcase/tree/main/text/emotion-sentiment/semeval-sentiment-multirate) -- Multi-dimensional sentiment rating of tweets
- [RewardBench Reward Evaluation](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/rewardbench-reward-eval) -- Multi-aspect reward model evaluation
- See also [PARETO Approval of AI Responses to Contested Issues](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/pareto-ai-response-approval) -- Rate an AI response to a contested question on seven agreement statements after stating a position, using radio, multirate, and text. Items are illustrative.
- See also [MTG-AD Inline Audio Description Rating](https://github.com/davidjurgens/potato-showcase/tree/main/video/mtg-ad-inline-audio-description-rating) -- Draft audio descriptions in the gaps between speech with video_annotation, then rate a timestamped…

---

## pure_display

**Description:** Display-only element that shows information to the annotator without collecting any input. Used for presenting context, instructions, model cards, or reference material alongside active annotation fields.

**Required fields:**
- No extra required fields beyond standard scheme fields

**Example tasks:**
- [HELM Model Card Display](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/helm-model-card-display) -- Display model performance summaries for review

---

## pairwise

**Description:** Side-by-side comparison of two items where annotators judge which is better, or rate relative quality. Used for preference learning and RLHF data collection.

**Required fields:**
- Optional `labels` (list of >= 2 labels for named choices)
- Optional `mode`: `"binary"` (win/lose/tie) or `"scale"` (graded preference)

**Example tasks:**
- [DPO Preference Data](https://github.com/davidjurgens/potato-showcase/tree/main/preference-learning/dpo-preference-data) -- Pairwise preference collection for Direct Preference Optimization
- [WildBench LLM Evaluation](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/wildbench-llm-eval) -- Pairwise LLM output comparison on real-world tasks
- [MT-Bench](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/mtbench-llm-evaluation) -- Multi-turn LLM response quality comparison
- See also [JudgmentBench Legal Pairwise Preference Judgments](https://github.com/davidjurgens/potato-showcase/tree/main/preference-learning/judgmentbench-legal-pairwise) -- Choose the better of two responses to a legal task and explain the choice, using the pairwise and…

---

## bws (Best-Worst Scaling)

**Description:** Best-Worst Scaling (MaxDiff) annotation where annotators select the best and worst items from a set. Produces more reliable rankings than direct rating by reducing scale bias.

**Required fields:**
- Optional `tuple_size`: Number of items shown per comparison (integer >= 2)

**Example tasks:**
- [Chatbot Arena BWS](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/chatbot-arena-pairwise-bws) -- Best-worst scaling of chatbot responses
- [Ruddit Offensiveness BWS](https://github.com/davidjurgens/potato-showcase/tree/main/text/computational-social-science/ruddit-offensiveness-bws) -- Best-worst scaling of Reddit comment offensiveness (tuple size 4)
- See also [AbsVis Abstract Concept Attributions for Images](https://github.com/davidjurgens/potato-showcase/tree/main/image/specialized/absvis-abstract-concept-attributions) -- Write abstract concepts for a photo, rate a candidate concept, and pick the best and worst of four…
- See also [LitEval Literary Translation MQM Error Spans](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/liteval-literary-translation-mqm) -- Mark MQM error spans, rate quality 0-6, and pick the best and worst of three German translations of…

---

## image_annotation

**Description:** Spatial annotation on images using drawing tools such as bounding boxes, polygons, freeform regions, landmarks, and brushes. Used for object detection, segmentation, keypoint annotation, and region labeling.

**Required fields:**
- `tools`: List of drawing tools (e.g., `bbox`, `polygon`, `freeform`, `landmark`, `fill`, `eraser`, `brush`)
- `labels`: Non-empty list of label strings for annotated regions

**Example tasks:**
- [RefCOCO Expression Grounding](https://github.com/davidjurgens/potato-showcase/tree/main/image/visual-grounding/refcoco-expression) -- Bounding box grounding of referring expressions
- [ViTPose Keypoint Annotation](https://github.com/davidjurgens/potato-showcase/tree/main/image/human-pose/vitpose-keypoint-annotation) -- Human body keypoint and pose annotation
- [CHART-Infographics Analysis](https://github.com/davidjurgens/potato-showcase/tree/main/multimodal/chartinfo-chart-analysis) -- Chart element detection with bounding boxes
- See also [MIST Multilingual Scene Text Regions](https://github.com/davidjurgens/potato-showcase/tree/main/image/specialized/mist-multilingual-scene-text) -- Image polygon annotation with script, legibility, and transcription attributes for scene text in 11 scripts. Sample photos are CC BY street scenes.
- See also [RichHF-18K Rich Feedback on Text-to-Image Output](https://github.com/davidjurgens/potato-showcase/tree/main/image/generation-eval/richhf-18k-text-to-image-feedback) -- Mark implausible regions, misaligned prompt words, and four quality scores for an image using…
- See also [EgoSurgHands Hand Skeleton Review](https://github.com/davidjurgens/potato-showcase/tree/main/image/medical/egosurghands-hand-pose-review) -- Judge whether a projected hand skeleton matches the real hand and mark the true wrist with radio…
- See also [Latin in Historical Books Page Annotation](https://github.com/davidjurgens/potato-showcase/tree/main/image/historical-documents/latin-in-historical-books) -- Box every Latin fragment on a printed page and pick its categories with image_annotation. Pages are…
- See also [Spot The Ball Social Inference Guesses](https://github.com/davidjurgens/potato-showcase/tree/main/image/visual-grounding/spot-the-ball-social-inference) -- Three landmark guesses for where a removed ball sat, after Spot The Ball. Sample images are…
- See also [TPC-268 Plant Counting by Points and Exemplar Boxes](https://github.com/davidjurgens/potato-showcase/tree/main/science/agriculture/tpc268-plant-counting) -- Count plants with landmark points and three exemplar boxes per image using image_annotation. Images…
- See also [CoordiMap Verbal Elicitation Paths on a Stimulus](https://github.com/davidjurgens/potato-showcase/tree/main/image/visual-grounding/coordimap-verbal-elicitation-paths) -- Anchor each unit of a spoken description on a picture with image_annotation points, polygons, and…
- See also [DentalDS Pediatric Dental Staging](https://github.com/davidjurgens/potato-showcase/tree/main/image/medical/dentalds-pediatric-dental-staging) -- Box each left mandibular tooth and set the Demirjian stage with image_annotation attributes, after…
- See also [IndicDLP Multilingual Document Layout Regions](https://github.com/davidjurgens/potato-showcase/tree/main/image/indicdlp-document-layout) -- Box each region of a document page and pick one of 42 classes with image_annotation. The three…
- See also [Sahidic Coptic Manuscript Line Transcription](https://github.com/davidjurgens/potato-showcase/tree/main/image/historical-documents/sahidic-coptic-line-transcription) -- Outline each Coptic manuscript line as a polygon and type its diplomatic transcription with…

---

## audio_annotation

**Description:** Temporal segment annotation on audio waveforms. Annotators mark time-aligned regions in audio and assign labels, useful for transcription alignment, speaker diarization, and phonetic annotation.

**Required fields:**
- Optional `mode`: `"label"`, `"questions"`, or `"both"`
- If mode is `"label"` or `"both"`: requires `labels`
- If mode is `"questions"` or `"both"`: requires `segment_schemes`

**Example tasks:**
- [CoVoST Speech Translation](https://github.com/davidjurgens/potato-showcase/tree/main/audio/covost-speech-translation) -- Audio segment labeling for speech translation
- [LibriSpeech Transcription](https://github.com/davidjurgens/potato-showcase/tree/main/audio/librispeech-transcription) -- Audio segment classification by content type
- [Speech Commands Recognition](https://github.com/davidjurgens/potato-showcase/tree/main/audio/speech-commands-recognition) -- Keyword boundary annotation in audio clips
- [AnuraSet Frog Calls](https://github.com/davidjurgens/potato-showcase/tree/main/audio/bioacoustics/anuraset-frog-calls) -- Species-labeled call segments in tropical soundscapes
- [DCASE Few-Shot Bioacoustic Events](https://github.com/davidjurgens/potato-showcase/tree/main/audio/bioacoustics/dcase-few-shot-bioacoustic-events) -- Event boundaries for one target call class
- See also [BeatlesFC Harmonic Function Labeling](https://github.com/davidjurgens/potato-showcase/tree/main/audio/beatlesfc-harmonic-function) -- Label chord segments of a song as tonic, predominant, or dominant with an audio_annotation scheme. Items are illustrative, with synthetic audio.
- See also [CASTELLA Audio Moment Captioning](https://github.com/davidjurgens/potato-showcase/tree/main/audio/castella-audio-moment-retrieval) -- Mark up to five moments in a long recording and caption each one, with audio_annotation and text schemes. Items are illustrative, with synthetic audio.
- See also [VocalCoachBench Singing Coaching Feedback](https://github.com/davidjurgens/potato-showcase/tree/main/audio/vocalcoachbench-singing-coaching) -- Tag problem regions on a singing waveform, rank the top three issues, and write a coaching review…

---

## video_annotation

**Description:** Temporal segment annotation on video timelines. Annotators mark start/end times of events, actions, or scenes within a video and assign labels to each segment.

**Required fields:**
- Optional `mode`: `"segment"`, `"frame"`, `"keyframe"`, `"tracking"`, or `"combined"`
- Most modes require `labels`

**Example tasks:**
- [Charades-STA Temporal Grounding](https://github.com/davidjurgens/potato-showcase/tree/main/video/temporal-grounding/charades-sta-grounding) -- Ground language descriptions to video segments
- [AVA Atomic Visual Actions](https://github.com/davidjurgens/potato-showcase/tree/main/video/action-recognition/ava-atomic-actions) -- Spatio-temporal action annotation in movie clips
- [Ego4D Episodic Memory](https://github.com/davidjurgens/potato-showcase/tree/main/video/ego4d-episodic-memory) -- Egocentric video activity segmentation and narration
- See also [GeneVA Artifact Tracks in AI-Generated Video](https://github.com/davidjurgens/potato-showcase/tree/main/video/geneva-ai-video-artifacts) -- Video tracking and Likert ratings for artifacts in AI-generated video from the GeneVA protocol. Sample clips and prompts are illustrative.
- See also [InteractTrack Interactive Single-Object Tracking](https://github.com/davidjurgens/potato-showcase/tree/main/video/interacttrack-interactive-tracking) -- Box tracks with absent flags and timed instructions for single-object tracking, with a video-track model_training loop. Sample clips are illustrative.
- See also [ExDDV Deepfake Artifact Clicks and Explanations](https://github.com/davidjurgens/potato-showcase/tree/main/video/exddv-explainable-deepfake-detection) -- Points on video frames, text explanations, and difficulty ratings for deepfake artifacts, after…
- See also [Long-RVOS Referring Descriptions for Video Objects](https://github.com/davidjurgens/potato-showcase/tree/main/video/segmentation/long-rvos-referring-descriptions) -- Video tracking with SAM 2 mask propagation and three referring descriptions per object, from the Long-RVOS protocol. Sample clips are illustrative.
- See also [SHands Surgical Gesture and Error Segmentation](https://github.com/davidjurgens/potato-showcase/tree/main/video/action-recognition/shands-surgical-gestures-errors) -- Gesture segments with per-segment error tags on surgical video, after SHands. Sample clips are CC BY…
- See also [CAT-SG Surgical Scene Graph Relations](https://github.com/davidjurgens/potato-showcase/tree/main/video/scene-understanding/catsg-surgical-scene-graph-relations) -- Tool and tissue tracks with typed relations between them on cataract surgery video, after CAT-SG.…
- See also [TutorTrace Learner Behavioral States in Programming Sessions](https://github.com/davidjurgens/potato-showcase/tree/main/video/instructional/tutortrace-learner-states) -- Segment a screen recording into learner behavioral states with video_annotation, after TutorTrace.…

---

## video (display only)

**Description:** Embeds a video player without collecting temporal annotations. Used when annotators need to watch video content before responding with other annotation types (radio, text, etc.).

**Required fields:**
- No extra required fields beyond standard scheme fields

**Example tasks:**
- [Video-ChatGPT QA Display](https://github.com/davidjurgens/potato-showcase/tree/main/video/video-chatgpt-qa-display) -- Video display for QA evaluation of model outputs
- [TVSum Summarization](https://github.com/davidjurgens/potato-showcase/tree/main/video/summarization/tvsum-summarization) -- Video display for frame-level importance scoring

---

## coreference

**Description:** Coreference chain annotation where annotators link mentions (pronouns, noun phrases, names) that refer to the same real-world entity into clusters. Used for entity and event coreference resolution.

**Required fields:**
- No extra required fields beyond standard scheme fields

**Example tasks:**
- [OntoNotes Coreference](https://github.com/davidjurgens/potato-showcase/tree/main/text/coreference/ontonotes-coreference-resolution) -- Full coreference resolution on the OntoNotes 5.0 corpus

---

## tree_annotation

**Description:** Hierarchical tree structure annotation where annotators build parent-child relationships between nodes. Used for syntactic parsing, discourse structure, and any task requiring tree-shaped output.

**Required fields:**
- No extra required fields beyond standard scheme fields

**Example tasks:**
- [Universal Dependencies Parsing](https://github.com/davidjurgens/potato-showcase/tree/main/text/parsing/ud-dependency-parsing) -- Syntactic dependency tree construction
- [PDTB Discourse Relations](https://github.com/davidjurgens/potato-showcase/tree/main/text/discourse/pdtb-discourse-relations-tree) -- Hierarchical discourse tree annotation
- [RumourEval Verification](https://github.com/davidjurgens/potato-showcase/tree/main/text/computational-social-science/rumoureval-verification) -- Thread structure analysis for rumour verification

---

## triage

**Description:** Quick pre-annotation filtering step where annotators flag whether an item needs detailed annotation. Speeds up a pipeline by letting annotators skip irrelevant items before the more expensive schemes run.

**Required fields:**
- No extra required fields beyond standard scheme fields

**Example tasks:**
- [CoNLL-2003 NER with Triage](https://github.com/davidjurgens/potato-showcase/tree/main/text/named-entity-recognition/conll2003-ner-triage) -- Triage step before span-based NER annotation
- [Triage Quick Annotation Template](https://github.com/davidjurgens/potato-showcase/tree/main/templates/text/triage-quick-annotation) -- Reusable triage template for any workflow

---

## event_annotation

**Description:** Structured event extraction annotation where annotators identify event triggers, arguments, and roles within text. Used for tasks that mark event structures with typed participants.

**Required fields:**
- No extra required fields beyond standard scheme fields

**Example tasks:**
- [BioNLP Gene Regulation Events](https://github.com/davidjurgens/potato-showcase/tree/main/text/domain-specific/bionlp-gene-regulation-events) -- Biomedical event extraction for gene regulation
- See also [OblEx26 Obligations in Anti-Money Laundering Regulations](https://github.com/davidjurgens/potato-showcase/tree/main/text/legal/oblex26-regulatory-obligations) -- Highlight each obligation's parts in anti-money laundering rules and group them into events, using…

---

## tiered_annotation

**Description:** Multi-level hierarchical annotation where annotators assign labels at multiple tiers (e.g., topic then subtopic, coarse then fine category). Each tier can have its own label set.

**Required fields:**
- `tiers`: List of tier definitions (each a dict with at least a `name` key)
- `source_field`: The data field to annotate

**Example tasks:**
- [MMLU-Pro Tiered Evaluation](https://github.com/davidjurgens/potato-showcase/tree/main/preference-learning/mmlu-pro-tiered-eval) -- Tiered topic and subtopic categorization for multi-subject QA
- See also [Indic DiarBench Joint Diarization and Transcript Correction](https://github.com/davidjurgens/potato-showcase/tree/main/audio/indic-diarbench-joint-diarization-asr) -- Correct speaker turns and draft transcripts with tiered_annotation and speech_transcript. Items are illustrative, with synthetic audio and invented text.
- See also [GeoQuery-LSFB Gloss and HamNoSys Tiers for Belgian Sign Language](https://github.com/davidjurgens/potato-showcase/tree/main/video/sign-language/geoquery-lsfb-gloss-hamnosys-tiers) -- Transcribe signed video with ID-gloss and HamNoSys text tiers for each hand using tiered_annotation.…
- See also [ToneSwiper ToDI Transcription of Dutch Intonation](https://github.com/davidjurgens/potato-showcase/tree/main/audio/toneswiper-todi-dutch-intonation) -- Transcribe Dutch intonation with ToDI labels on a point tier using tiered_annotation. Audio is three…

---

## ranking

**Description:** Rank a set of items from best to worst. Produces a full or partial ordering rather than an absolute score.

**Required fields:**
- `labels`: Non-empty list of label strings (the ranking criterion labels)
- Optional `items_key`: Data field holding the list of items to rank
- Optional `allow_ties`: Whether annotators may assign the same rank to multiple items

**Example tasks:**
- [WMT15 Relative Ranking](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/wmt15-relative-ranking) -- Five-way relative ranking of machine translations with ties allowed

---

## semantic_differential

**Description:** Rating on bipolar adjective scales anchored by opposing terms at each end (e.g., Fake -- Natural). The standard instrument format in psychometrics and human--robot interaction research.

**Required fields:**
- `pairs`: List of bipolar adjective pairs, each with a left and right anchor
- Optional `scale_points`: Number of points on each scale (typically 5 or 7)

**Example tasks:**
- [Godspeed Agent Perception](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/godspeed-agent-perception) -- The Godspeed questionnaire's anthropomorphism, animacy, likeability, perceived intelligence, and perceived safety series
- See also [LibriTTS-VI Voice Impression Ratings](https://github.com/davidjurgens/potato-showcase/tree/main/audio/libritts-vi-voice-impression) -- Rate a voice on ten bipolar scales from 1 to 7 using a semantic differential scheme. Clips are real…

---

## conjoint

**Description:** Discrete-choice conjoint analysis: annotators choose between side-by-side profiles whose attributes are independently randomized, so that each attribute's causal effect on choice can be estimated.

**Required fields:**
- `attributes`: List of profile attributes with their possible levels
- Optional `profiles_per_set`: Number of profiles shown per choice task (default 2)
- Optional `show_none_option`: Whether to offer a "neither" choice

**Example tasks:**
- [Conjoint Candidate/Immigrant Profiles](https://github.com/davidjurgens/potato-showcase/tree/main/text/computational-social-science/conjoint-candidate-profiles) -- Forced-choice profile comparison plus per-profile rating scales

---

## soft_label

**Description:** Distribute a fixed budget of probability mass across labels instead of picking one. Useful when annotators are uncertain, or when the disagreement itself is the signal you want to keep.

**Required fields:**
- `labels`: Non-empty list of label strings
- Optional `total`: Budget to distribute (e.g., 100)
- Optional `min_per_label`, `show_distribution_chart`

**Example tasks:**
- [ChaosNLI Label Distributions](https://github.com/davidjurgens/potato-showcase/tree/main/text/natural-language-inference/chaosnli-label-distributions) -- Collective NLI label distributions over entailment/neutral/contradiction

---

## rubric_eval

**Description:** Score a response against a list of named rubric criteria, each on its own scale. Used for fine-grained, skill-decomposed evaluation of model outputs.

**Required fields:**
- `criteria`: List of rubric criteria (name plus description/anchors)
- Optional `scale_points`, `scale_labels`, `show_overall`

**Example tasks:**
- [FLASK Skill-based Rubric Evaluation](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/flask-skill-rubric-evaluation) -- Twelve fine-grained alignment skills scored on the paper's 1--5 rubrics

---

## error_span

**Description:** Mark spans of text as errors, assigning each a typed error category and a severity. The standard format for translation and generation quality error analysis.

**Required fields:**
- `error_types`: List (or nested hierarchy) of error categories
- Optional `severities`: Severity levels applied per marked span
- Optional `show_score`, `max_score`: Live quality score derived from marked errors

**Example tasks:**
- [MQM MT Error Annotation](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/mqm-mt-error-annotation) -- Full MQM error hierarchy with major/minor/neutral severities
- See also [ESA MT Error Spans](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/esa-mt-error-spans) for the lighter Error Span Annotation protocol
- See also [Contrastive ESA Error Spans for Competing Translations](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/cesa-contrastive-translation-evaluation) -- Mark minor and major error spans in three German translations of one English sentence and score each…
- See also [JuICE Cultural and Linguistic Error Spans in LLM Responses](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/juice-cultural-error-spans) -- Highlight culturally or linguistically wrong spans in long LLM answers and rate each error's…
- See also [LitEval Literary Translation MQM Error Spans](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/liteval-literary-translation-mqm) -- Mark MQM error spans with category and severity in a German translation of English literature and…
- See also [MQM Re-Annotation of Machine Translation Errors](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/mqm-re-annotation-prior-errors) -- Correct earlier MQM error spans in English-German translations with error_span and pre_annotation.…

---

## text_edit

**Description:** Inline editing of a source text with diff tracking. Annotators rewrite rather than label, and the interface records what changed.

**Required fields:**
- `source_field`: The data field holding the text to be edited
- Optional `show_diff`, `show_edit_distance`, `allow_reset`

**Example tasks:**
- [JFLEG Fluency Rewriting](https://github.com/davidjurgens/potato-showcase/tree/main/text/education/jfleg-fluency-rewriting) -- Holistic fluency rewrites of learner sentences plus a fluency rating
- See also [Aya Dataset Instruction Writing](https://github.com/davidjurgens/potato-showcase/tree/main/text/cross-lingual/aya-dataset-instruction-writing) for editing a prompt and its completion in place

---

## hierarchical_multiselect

**Description:** Multi-label selection over a nested taxonomy, with expandable parent/child nodes, search, and optional automatic propagation of selections up or down the hierarchy.

**Required fields:**
- `taxonomy`: Nested label hierarchy
- Optional `auto_select_parent`, `auto_select_children`, `expand_depth`, `show_search`, `max_selections`

**Example tasks:**
- [RCV1 Hierarchical Topic Coding](https://github.com/davidjurgens/potato-showcase/tree/main/text/topic-classification/rcv1-hierarchical-topic-coding) -- Reuters topic hierarchy with the corpus's parent-propagation coding policy
- See also [Whose Values Schwartz Values in Social Media Posts](https://github.com/davidjurgens/potato-showcase/tree/main/text/computational-social-science/whose-values-schwartz-social-posts) -- Pick which of 19 Schwartz values a social media post expresses, using a hierarchical multiselect…

---

## multi_document_event

**Description:** Annotate events that recur across multiple documents, filling structured slots per event and linking mentions to shared cross-document event instances.

**Required fields:**
- `slots`: List of event slot definitions (e.g., action, time, location, participants)
- Optional `allow_annotator_create`: Whether annotators may create new event instances

**Example tasks:**
- [ECB+ Cross-Document Event Coreference](https://github.com/davidjurgens/potato-showcase/tree/main/text/coreference/ecb-plus-cross-document-events) -- Event and entity mention slots linked across documents in the same topic
- See also [MAVEN-ERE](https://github.com/davidjurgens/potato-showcase/tree/main/text/coreference/maven-ere-event-coreference) for within-document event relation annotation

---

## speech_transcript

**Description:** Per-segment annotation over a time-aligned transcript: tag speech errors or disfluencies on each segment, optionally supplying a correction, with audio playback per segment.

**Required fields:**
- `segments_key`: Data field holding the aligned transcript segments
- `error_types`: Tag set applied per segment
- Optional `audio_key`, `allow_correction`

**Example tasks:**
- [PodcastFillers Disfluency Tagging](https://github.com/davidjurgens/potato-showcase/tree/main/audio/podcastfillers-disfluency-tagging) -- Filler-word and disfluency tagging over aligned podcast transcripts
- See also [Indic DiarBench Joint Diarization and Transcript Correction](https://github.com/davidjurgens/potato-showcase/tree/main/audio/indic-diarbench-joint-diarization-asr) -- Correct speaker turns and draft transcripts with tiered_annotation and speech_transcript. Items are illustrative, with synthetic audio and invented text.

---

## temporal_grounding

**Description:** Mark gold time intervals in a video that correspond to a natural-language query, with live IoU feedback against predicted moments.

**Required fields:**
- `video_key`: Data field holding the video source
- `events_key`: Data field holding the query/event definitions to ground

**Example tasks:**
- [QVHighlights Moment Grounding and Saliency](https://github.com/davidjurgens/potato-showcase/tree/main/video/temporal-grounding/qvhighlights-moment-saliency) -- Query-based moment boundaries plus saliency rating

---

## table_grid

**Description:** Table structure annotation over an image: define the row and column grid, then assign each cell a role such as header, data, or empty.

**Required fields:**
- `image_key`: Data field holding the table image
- `rows_key` / `cols_key`: Data fields holding the grid dimensions
- `roles`: Per-cell role label set

**Example tasks:**
- [WTW Wired Table Structure Annotation](https://github.com/davidjurgens/potato-showcase/tree/main/image/wtw-table-structure-annotation) -- Wired table structure recovery in natural scenes

---

## process_reward

**Description:** Per-step reward signals over a reasoning or action trace, used to train and evaluate process reward models. Supports full per-step rating and first-error localization modes.

**Required fields:**
- `steps_key`: Data field holding the ordered list of steps
- Optional `mode`: e.g. per-step rating or `first_error`
- Optional `inline_with_trace`: Attach the controls inline to a chain-of-thought trace display

**Example tasks:**
- [ProcessBench Earliest-Error Identification](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/processbench-math-error-steps) -- Locate the earliest erroneous step in a math solution
- [PRM800K Step Verification](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/prm800k-step-verification) -- Per-step positive/neutral/negative process supervision
- See also [PRMBench Process Reward Error Types](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/prmbench-process-reward-error-types) for per-step judgments with a named error sub-category

---

## gui_trajectory

**Description:** Step-by-step review of a computer-use or GUI agent episode: each step shows a screenshot and the action taken, and annotators judge action correctness and click grounding.

**Required fields:**
- `steps_key`: Data field holding the episode's ordered steps
- `screenshot_key` / `action_key`: Per-step screenshot and action fields
- Optional `coord_space`, `verdict_options`

**Example tasks:**
- [AITW Mobile Trajectory Review](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/aitw-mobile-trajectory-review) -- Android device-control episode review in the Android in the Wild style

---

## tool_call_review

**Description:** Per-tool-call correctness review over an agent dialogue: was the right tool selected, were the arguments right, and was the call made in the right order.

**Required fields:**
- `steps_key`: Data field holding the ordered tool calls
- Optional `verdict_options`: Per-call verdict label set

**Example tasks:**
- [API-Bank Tool Call Review](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/apibank-tool-call-review) -- Per-call review of API calls in tool-augmented assistant dialogues

---

## failure_attribution

**Description:** Attribute a multi-agent system's failure to a responsible agent and a decisive step, with a free-text reason. Localizes blame rather than scoring overall quality.

**Required fields:**
- `steps_key`: Data field holding the ordered trace steps
- `agent_key`: Per-step field naming the acting agent

**Example tasks:**
- [Who&When Multi-Agent Failure Attribution](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/whowhen-failure-attribution) -- Responsible agent, decisive step, and reason for the failure
- See also [MAST Failure Taxonomy](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/mast-failure-taxonomy) for taxonomy-based failure mode labeling

---

## agent_scorecard

**Description:** Per-agent and per-team scorecard over a multi-agent run: rate each agent and the team on named dimensions, and check off which run milestones were reached.

**Required fields:**
- `steps_key` / `agent_key`: Trace steps and the per-step agent field used to derive scorecard rows
- `agent_dimensions` / `team_dimensions`: Dimensions rated per agent and per team
- Optional `scale`, `milestones`

**Example tasks:**
- [MultiAgentBench Collaboration Scorecard](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/multiagentbench-collaboration-scorecard) -- Communication and planning ratings plus milestone checklist

---

## interval_label

**Description:** Label intervals and point events on a time-series signal such as EEG, ECG, or accelerometer traces. Runs in a free mode, where annotators mark start and end times, or in a fixed-epoch mode with one label per epoch.

**Required fields:**
- `signal_field`: Data field holding the signal
- `labels`: Non-empty list of label definitions
- Optional `mode` (`free` or `epoch`), `epoch_length`, `allow_overlap`, `preannotation_field`

**Example tasks:**
- [CHB-MIT Seizure Onset and Offset](https://github.com/davidjurgens/potato-showcase/tree/main/science/physiology/chb-mit-seizure-onset-offset) -- Seizure intervals marked on scalp EEG
- [MIT-BIH Arrhythmia Rhythm Episodes](https://github.com/davidjurgens/potato-showcase/tree/main/science/physiology/mit-bih-arrhythmia-rhythm-episodes) -- Rhythm episodes marked on ECG excerpts
- [PAMAP2 Activity Intervals](https://github.com/davidjurgens/potato-showcase/tree/main/science/physiology/pamap2-activity-intervals) -- Activity intervals on wearable sensor traces
- [PhysioNet 2018 Sleep Arousals](https://github.com/davidjurgens/potato-showcase/tree/main/science/physiology/physionet-2018-sleep-arousals) -- Arousal events on polysomnography
- [Sleep-EDF Hypnogram Epochs](https://github.com/davidjurgens/potato-showcase/tree/main/science/physiology/sleep-edf-hypnogram-epochs) -- One sleep stage per fixed-length epoch

---

## geo_annotation

**Description:** Map annotation: draw labelled points, lines, and polygons on a basemap, with optional suggested features to correct. Used for footprints, regions, and place-based tasks.

**Required fields:**
- No extra required fields beyond standard scheme fields
- Optional `task`, `tools`, `labels`, `basemap` or `basemap_field`, `preannotation_field`, `snapping`

**Example tasks:**
- [SpaceNet Building Footprints](https://github.com/davidjurgens/potato-showcase/tree/main/image/aerial/spacenet-building-footprints) -- Closed polygon outlines of buildings
- [Dublin Language Garden](https://github.com/davidjurgens/potato-showcase/tree/main/text/linguistics/dublin-language-garden-perceptual-dialectology) -- Draw-a-map tasks for perceptual dialectology

---

## viewer_selection

**Description:** Selection made inside a viewer display, such as residues in a 3D protein structure or features in a genome browser, with optional labels and selection limits.

**Required fields:**
- `viewer_field`: Data field holding the structure or locus shown in the viewer
- Optional `labels`, `min_selections`, `max_selections`

**Example tasks:**
- [BioLiP2 Ligand Binding Site Review](https://github.com/davidjurgens/potato-showcase/tree/main/science/genomics/biolip2-ligand-binding-site-review) -- Select the residues that form a ligand's binding site
- [ClinVar Variant Classification](https://github.com/davidjurgens/potato-showcase/tree/main/science/genomics/clinvar-variant-classification-acmg) -- Classify variants shown in a genome viewer using ACMG/AMP terms

---

## volume_annotation

**Description:** Annotation of 3D medical volumes (DICOM series or NIfTI) with three linked slice views, window and level presets, brush masks, and polygons.

**Required fields:**
- `labels`: Non-empty list of label definitions
- Optional `source_field`, `tools`, `default_window`, `window_presets`, `views`

**Example tasks:**
- [LIDC-IDRI Lung Nodules](https://github.com/davidjurgens/potato-showcase/tree/main/science/medical-volumes/lidc-idri-lung-nodules) -- Outline nodules slice by slice on chest CT
- [MSD Spleen CT Segmentation](https://github.com/davidjurgens/potato-showcase/tree/main/science/medical-volumes/msd-spleen-ct-segmentation) -- Segment the spleen on abdominal CT
- See also [CORAL Neuron Tracing in Light-Microscopy Volumes](https://github.com/davidjurgens/potato-showcase/tree/main/science/microscopy/coral-neuron-tracing-fmost) -- Trace neuron fibers as labeled skeleton nodes in a 3D volume, with SWC export, in the CORAL…

---

## trajectory_eval

**Description:** Per-step evaluation of an agent trace. Each step is marked correct or incorrect, and an incorrect step gets an error category and a severity.

**Required fields:**
- No extra required fields beyond standard scheme fields
- Optional `steps_key`, `step_text_key`, `correctness_options`, `error_types`, `severities`, `show_score`

**Example tasks:**
- [TRAIL Agent Trace Issue Localization](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/trail-agent-trace-issue-localization) -- Span-level error taxonomy with severity weights
- See also [AgentHallu Agent Hallucination Attribution](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/agenthallu-agent-hallucination-attribution) -- Judge whether a tool-using agent hallucinated, mark the responsible step, and pick a sub-category with radio, trajectory_eval, and text. Items are illustrative.

---

## peak_picking

**Description:** Peak picking on a spectrum display. Annotators keep or discard suggested peaks, add peaks by hand, and fill per-peak fields such as a molecular formula.

**Required fields:**
- `viewer_field`: Data field holding the spectrum
- Optional `peak_fields`, `min_peaks`, `max_peaks`, `require_review`, `allow_manual`

**Example tasks:**
- [MassBank MS2 Peak Annotation](https://github.com/davidjurgens/potato-showcase/tree/main/science/spectroscopy/massbank-ms2-peak-annotation) -- Assign molecular formulas to fragment peaks

---

## microscopy

**Description:** Multichannel microscopy viewer (OME-TIFF or OME-Zarr) with per-channel contrast, optional regions of interest, and per-cell classes. With no drawing tools it works as a viewer beside other schemes.

**Required fields:**
- `labels`: Non-empty list of region labels
- Optional `image_key`, `channels`, `tools`, `height`, `min_rois`

**Example tasks:**
- [HPA Protein Localization](https://github.com/davidjurgens/potato-showcase/tree/main/science/microscopy/hpa-protein-localization) -- Inspect four channels and select compartments in a multiselect scheme

---

## region_caption

**Description:** Free-text description for each region drawn on an image, with caption agreement computed over matched regions.

**Required fields:**
- No extra required fields beyond standard scheme fields
- Optional `placeholder`, `require_all`, `agreement_distance`, `min_length`, `max_length`

**Example tasks:**
- [Visual Genome Region Descriptions](https://github.com/davidjurgens/potato-showcase/tree/main/image/visual-grounding/visual-genome-region-descriptions) -- Box a region and describe it

---

## rollout_evaluation

**Description:** Evaluation of a generated video or world-model rollout. Annotators mark the frames where the video stops obeying physics, and the scheme can add severities and plausibility ratings.

**Required fields:**
- No extra required fields beyond standard scheme fields
- Optional `streams`, `fps`, `prompt_field`, `layers`, `violation_types`, `severities`, `blind`, `require_clean`

**Example tasks:**
- [VideoPhy-2 Rollout Evaluation](https://github.com/davidjurgens/potato-showcase/tree/main/multimodal/robotics/videophy2-rollout-evaluation) -- Frame-level physical violations in generated video

---

## listening_test

**Description:** Listening test for audio quality with blinded stimuli. Supports MUSHRA, BS.1116, ACR, DCR, CCR, ABX, and P.835 methods.

**Required fields:**
- No extra required fields beyond standard scheme fields
- Optional `method`, `reference_field`, `stimuli_field`, `anchors`, `hidden_reference`, `loop`, `require_full_playback`

**Example tasks:**
- [ODAQ MUSHRA Audio Quality](https://github.com/davidjurgens/potato-showcase/tree/main/audio/listening-tests/odaq-mushra-audio-quality) -- MUSHRA rating of processed music against a reference
- See also [SingMOS-Pro Singing Quality Rating](https://github.com/davidjurgens/potato-showcase/tree/main/audio/listening-tests/singmos-pro-singing-quality) -- Rate the overall quality, lyrics, and melody of singing clips with listening_test and likert schemes. Items are illustrative, with synthetic audio.

---

## spectrogram_annotation

**Description:** Time-frequency boxes drawn on a spectrogram of the item's audio. Used for bioacoustics, where one call covers a time span and a frequency band.

**Required fields:**
- `labels`: Non-empty list of label definitions
- Optional `source_field`, `fft_size`, `colormap`, `min_freq`, `max_freq`, `min_boxes`, `max_boxes`

**Example tasks:**
- [Powdermill Bird Soundscape Boxes](https://github.com/davidjurgens/potato-showcase/tree/main/audio/bioacoustics/powdermill-bird-soundscape-boxes) -- Correct species-labeled boxes on dawn-chorus excerpts

---

## context_attribution

**Description:** Tag how each turn of a conversation uses earlier context (used correctly, hallucinated, or ignored) and link a tagged turn to the source turn it relies on.

**Required fields:**
- No extra required fields beyond standard scheme fields
- Optional `turns_key`, `acts`, `linked_acts`, `hint`

**Example tasks:**
- [MultiChallenge Multi-Turn Context Use](https://github.com/davidjurgens/potato-showcase/tree/main/evaluation/multichallenge-multi-turn-context-use) -- Tag context use per turn and click the source turn

---

## free_list

**Description:** Free list: items typed one at a time in the order they come to mind, with timings. Used in cultural domain analysis.

**Required fields:**
- No extra required fields beyond standard scheme fields
- Optional `min_items`, `max_items`, `normalize`, `allow_duplicates`, `time_limit_s`, `placeholder`

**Example tasks:**
- [Cavity-Nesting Birds Free List](https://github.com/davidjurgens/potato-showcase/tree/main/text/computational-social-science/freelist-cavity-nesting-birds) -- Ordered list of native birds a respondent knows

---

## list_experiment

**Description:** List experiment (item count technique) for a sensitive question. Respondents report how many items on a list apply, and the treatment group sees one extra sensitive item.

**Required fields:**
- `items`: The control list items
- `sensitive_item`: The extra item shown to the treatment group
- `treatment`: Item field and level that assign the treatment condition
- Optional `count_prompt`, `sensitive_position`

**Example tasks:**
- [List Experiment on Sensitive Questions](https://github.com/davidjurgens/potato-showcase/tree/main/text/computational-social-science/list-experiment-sensitive-questions) -- Count of campaign experiences with a vote-buying item

---

## belief_elicitation

**Description:** Probability report from 0 to 100, or a distribution over bins that sums to 100. Used for belief elicitation and scoring-rule experiments.

**Required fields:**
- No extra required fields beyond standard scheme fields
- Optional `mode`, `step`, `bins`, `left_label`, `right_label`

**Example tasks:**
- [Binarized Scoring Rule Belief Elicitation](https://github.com/davidjurgens/potato-showcase/tree/main/text/computational-social-science/binarized-scoring-rule-belief-elicitation) -- Probability that a selected urn is the Red urn

---

## interlinear_gloss

**Description:** Interlinear glossed text: segment each word into morphemes and write a gloss for every morpheme, following the Leipzig glossing rules.

**Required fields:**
- No extra required fields beyond standard scheme fields
- Optional `source_field`, `morphemes_field`, `gloss_field`, `translation_field`, `abbreviations`, `metalanguage`

**Example tasks:**
- [SIGMORPHON Lezgi Interlinear Glossing](https://github.com/davidjurgens/potato-showcase/tree/main/text/linguistics/sigmorphon-lezgi-interlinear-glossing) -- Morpheme segmentation and glosses per word

---

## extractive_qa

**Description:** SQuAD-style extractive question answering: highlight the span of a passage that answers a question, or mark the question as unanswerable.

**Required fields:**
- No extra required fields beyond standard scheme fields
- Optional `question_field`, `passage_field`, `allow_unanswerable`, `highlight_color`

**Example tasks:**
- [CUAD Contract Clause Extraction](https://github.com/davidjurgens/potato-showcase/tree/main/text/legal/cuad-contract-clause-extraction) -- Highlight the contract clause that answers a review question

---

## grounding_eval

**Description:** Grounding evaluation: bind referring expressions to image regions or points, with an explicit not-present answer.

**Required fields:**
- No extra required fields beyond standard scheme fields
- Optional `region_type`, `expressions_field`, `require_all`, `verdicts`

**Example tasks:**
- [PixMo-Points Pointing](https://github.com/davidjurgens/potato-showcase/tree/main/image/visual-grounding/pixmo-points-pointing) -- Place a point on what each expression refers to
- [RefCOCO Expression Grounding](https://github.com/davidjurgens/potato-showcase/tree/main/image/visual-grounding/refcoco-expression) -- Region grounding of referring expressions

---

## spatial_annotation

**Description:** 3D point cloud annotation with oriented cuboids, points, polylines, and per-point segments.

**Required fields:**
- `labels`: Non-empty list of label definitions
- `tools`: Drawing tools such as `cuboid_3d`
- Optional `source_field`, `calibration_field`, `color_mode`, `default_box_height`

**Example tasks:**
- [KITTI 3D Object Annotation](https://github.com/davidjurgens/potato-showcase/tree/main/image/driving/kitti) -- Oriented 3D boxes around traffic participants
- [nuScenes 3D Cuboids](https://github.com/davidjurgens/potato-showcase/tree/main/image/point-clouds/nuscenes-3d-cuboids) -- Cuboids with 23 classes and attributes on lidar

---

## episode_annotation

**Description:** Embodied robot episode review: synchronized video streams and time-series lanes with phase, outcome, and dense-reward annotation.

**Required fields:**
- No extra required fields beyond standard scheme fields
- Optional `source_field`, `layers`, `phases`, `outcomes`, `failure_causes`, `reward_range`, `series_shown`

**Example tasks:**
- [LeRobot Episode Annotation](https://github.com/davidjurgens/potato-showcase/tree/main/multimodal/lerobot-episode-annotation) -- Phases, outcome, and progress curve for teleoperated demonstrations
- [RoboMIND Episode Failure Review](https://github.com/davidjurgens/potato-showcase/tree/main/multimodal/robotics/robomind-episode-failure-review) -- Phases, success or failure, and failure cause

---

## handoff_review

**Description:** Per-handoff review of a multi-agent trace. A handoff is recorded wherever the acting agent changes between consecutive steps, and the annotator flags the error types it shows and rates how well the message carried the task forward.

**Required fields:**
- No extra required fields beyond standard scheme fields
- Optional `steps_key`, `agent_key`, `flags`, `quality_scale`

**Example tasks:**
- [AgentAsk Handoff Error Types in Multi-Agent Runs](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/agentask-handoff-error-types) -- Flag error types on agent-to-agent handoffs and rate message quality with handoff_review. Based on the AgentAsk preprint, with illustrative traces.

---

## agent_interaction_graph

**Description:** Clickable graph of the agents in a multi-agent run, built from the trace turns. Annotators mark the responsible agents and flag problematic edges between them.

**Required fields:**
- No extra required fields beyond standard scheme fields
- Optional `steps_key`, `agent_key`

**Example tasks:**
- [TraceElephant Failure Attribution on an Agent Graph](https://github.com/davidjurgens/potato-showcase/tree/main/agentic/traceelephant-failure-graph) -- Mark the responsible agent and the decisive step in a failed multi-agent run with agent_interaction_graph and number. Sample traces are illustrative.

---

## voice_interaction

**Description:** Dual-track timeline of a spoken two-party conversation. Overlaps between speakers are found from the turn times, and the annotator labels each overlap and rates the turn-taking.

**Required fields:**
- No extra required fields beyond standard scheme fields
- Optional `turns_key`, `audio_key`, `speaker_key`, `user_speakers`, `overlap_labels`, `rating_scale`

**Example tasks:**
- [TurnBench Interruption and Backchannel Labels](https://github.com/davidjurgens/potato-showcase/tree/main/audio/turnbench-interruption-backchannel) -- Label overlaps between two speakers as interruptions or backchannels with voice_interaction. Timelines are illustrative and the audio is synthetic.

---

## ego_network

**Description:** Personal-network data collection in ordered stages. A respondent names people, answers questions about each one, says which of them know each other, and arranges them on a canvas.

**Required fields:**
- `stages`: Ordered list of stages, each of type `name_generator`, `name_interpreter`, `dyad_census`, or `sociogram`
- Optional `stage_layout`, and per-stage `min_alters`, `max_alters`, `roster`, `roster_field`, `questions`, `strength_labels`

**Example tasks:**
- [GSS Core Discussion Network with Ego Network Stages](https://github.com/davidjurgens/potato-showcase/tree/main/text/computational-social-science/gss-core-discussion-network) -- Collect a respondent's discussion partners, closeness, and who knows whom with the ego_network scheme and the GSS 1985 wording. No GSS data is shipped.

---

## vas

**Description:** Visual analog scale. A continuous line with no tick marks, where the annotator clicks or drags to a position and the answer is a precise number.

**Required fields:**
- No extra required fields beyond standard scheme fields
- Optional `left_label`, `right_label`, `min_value`, `max_value`, `show_value`, `precision`

**Example tasks:**
- [MLQE-PE Direct Assessment of Translation Quality](https://github.com/davidjurgens/potato-showcase/tree/main/text/cross-lingual/mlqe-pe-direct-assessment-vas) -- Rate English to German translations from 0 to 100 on a continuous vas scale with the paper's score bands. All ten sentence pairs are illustrative.
- See also [PRISM Response Ratings and Fine-Grained Feedback](https://github.com/davidjurgens/potato-showcase/tree/main/preference-learning/prism-alignment-conversation-feedback) -- Rate four LLM responses on hidden 1 to 100 sliders, score seven attributes of the best one, and…

---

## cloze

**Description:** Fill-in-the-blank passage. Each blank is a text input, and the answer key is kept out of the page and used only to score the export.

**Required fields:**
- `source_field` (with `answer_field` for scoring) or inline `text` with `[[...]]` blanks
- Optional `scoring`, `tolerance`, `input_width`

**Example tasks:**
- [Peelle Sentence Completion Norms with Cloze Blanks](https://github.com/davidjurgens/potato-showcase/tree/main/text/psycholinguistics/peelle-sentence-completion-norms) -- Collect cloze completions for sentences with the last word blanked, using the cloze scheme without an answer key. All ten sentences are illustrative.

---

## triad_test

**Description:** Triad test for cultural domains. The items of a domain are shown three at a time, and the annotator picks the one most different. The answers feed a similarity matrix.

**Required fields:**
- `items_field` or `labels`: The domain items
- Optional `design`, `max_triads`, `question`, `instructions`

**Example tasks:**
- [THINGS Odd-One-Out Triplets with the Triad Test](https://github.com/davidjurgens/potato-showcase/tree/main/text/psycholinguistics/things-odd-one-out-triplets) -- Pick the odd one out in balanced triads of object concepts with the triad_test scheme. Concept words, all illustrative, stand in for the original images.

---

## affect_grid

**Description:** A two-dimensional affect grid (valence by arousal, or any two axes), square or circular. The annotator places one point, or with `continuous` the point is traced while the audio or video plays. New in Potato 2.15.0.

**Required fields:**
- None. `x_axis` and `y_axis` default to valence and arousal from -1 to 1
- Optional `x_axis`, `y_axis`, `shape`, `quadrant_labels`, `continuous`

**Example tasks:**
- [Memo2496 Music Valence and Arousal Rating](https://github.com/davidjurgens/potato-showcase/tree/main/audio/memo2496-music-emotion-valence-arousal) -- Rate the valence and arousal of instrumental music on a circular affect grid traced during…

## click_reveal

**Description:** Click-to-reveal attention on a blurred image. Each click shows a sharp circle around the click, and the answer stores each click's position and time, up to `max_clicks`. Pair it with a `text` scheme for a caption. New in Potato 2.15.0.

**Required fields:**
- `source_field` defaults to `image`
- Optional `blur`, `radius`, `max_clicks`, `min_clicks`

**Example tasks:**
- [CapMIT1003 Click-Contingent Image Captioning](https://github.com/davidjurgens/potato-showcase/tree/main/image/specialized/capmit1003-click-contingent-captioning) -- Reveal a blurred image with up to 10 clicks, then caption it, using click_reveal and text on eight…

---

## record_audio

**Description:** Audio recording. The annotator records a short clip for each item, listens back, and can record again. The clip is stored under the output directory and the answer names the file. New in Potato 2.15.0.

**Required fields:**
- No extra required fields beyond standard scheme fields
- Optional `max_seconds`, `min_seconds`, `allow_rerecord`

**Example tasks:**
- [Actor's Challenge Prosody Audition](https://github.com/davidjurgens/potato-showcase/tree/main/audio/actors-challenge-prosody-audition) -- Record a target phrase in an assigned context with record_audio, as in a prosody game's Auditioner…
- [GazeVaLM Real or Synthetic Chest X-ray Judgments](https://github.com/davidjurgens/potato-showcase/tree/main/image/medical/gazevalm-xray-realism) -- Judge chest X-rays as real or synthetic and record the visual cues aloud with record_audio, after…
- [Medispeech Sleepiness Speech Elicitation](https://github.com/davidjurgens/potato-showcase/tree/main/audio/medispeech-sleepiness-speech-elicitation) -- Collect spoken French answers with record_audio and rate sleepiness on a 9-point scale with likert.…

---

## tap_along

**Description:** Tap along with audio. The annotator taps a key in time with the music, for example on every beat, and the answer is a list of tap times. Several tap types can have their own keys. New in Potato 2.15.0.

**Required fields:**
- No extra required fields. `tap_types` defaults to one type, `tap`, on the space bar
- Optional `source_field`, `tap_types` (a list of `name` and `key`), `min_taps`, `allow_restart`

**Example tasks:**
- [GlobalTap Beat Tapping](https://github.com/davidjurgens/potato-showcase/tree/main/audio/globaltap-beat-tapping) -- Tap the space bar to the beat of 30-second music excerpts with the tap_along scheme. Clips are…

---

## cursor_reveal

**Description:** Cursor-contingent reading. The text is blurred except for the words near the mouse pointer, and the pointer path is recorded with the word under it, which gives reading times without an eye tracker. New in Potato 2.15.0.

**Required fields:**
- No extra required fields beyond standard scheme fields
- Optional `source_field`, `radius`, `blur`, `sample_ms`

**Example tasks:**
- [MoTR Mouse Tracking for Romanian Reading](https://github.com/davidjurgens/potato-showcase/tree/main/text/psycholinguistics/motr-romanian-mouse-tracking) -- Read blurred Romanian passages by moving the pointer, with cursor_reveal storing time per word, plus…

---

## confidence

**Description:** Confidence rating that pairs with a primary scheme, as a likert scale or a slider.

**Required fields:**
- `target_schema`: Name of the scheme the rating belongs to
- Optional `scale_type` (`likert` or `slider`), `scale_points`, `labels`, `min_value`, `max_value`, `step`, `left_label`, `right_label`

**Example tasks:**
- [Papers Past Genre Soft Labels for Historical Newspapers](https://github.com/davidjurgens/potato-showcase/tree/main/text/linguistics/papers-past-genre-soft-labels) -- Give historical newspaper articles up to four genres with a confidence score each, plus topic words…

---
