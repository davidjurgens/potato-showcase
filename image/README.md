# Image Annotation Tasks

This category contains annotation task designs for computer vision research, including image classification, object detection, semantic segmentation, and medical and remote-sensing imagery.

> Run these designs in [Potato](https://www.potatoannotator.com). See the [image annotation documentation](https://www.potatoannotator.com/docs/annotation-types/image-annotation) to configure bounding boxes, keypoints, and classification.

## Subcategories

### [Aerial](https://github.com/davidjurgens/potato-showcase/tree/main/image/aerial)

| Design | Description | Reference |
|--------|-------------|-----------|
| [bigearth-net](https://github.com/davidjurgens/potato-showcase/tree/main/image/aerial/bigearth-net) | Multi-label land cover classification from Sentinel-2 imagery | Sumbul et al., IGARSS 2019 |
| [cafosat-livestock-facility-patches](https://github.com/davidjurgens/potato-showcase/tree/main/image/aerial/cafosat-livestock-facility-patches) | Label the facility type and count barns and manure ponds on aerial patches with radio and number… | Hoque et al., CVPR 2026 Workshops (EarthVision) |
| [dota-aerial](https://github.com/davidjurgens/potato-showcase/tree/main/image/aerial/dota-aerial) | Oriented bounding box detection in aerial images | Xia et al., CVPR 2018 |
| [ladi-v2-disaster-imagery](https://github.com/davidjurgens/potato-showcase/tree/main/image/aerial/ladi-v2-disaster-imagery) | Tag low-altitude disaster photographs with 15 damage and infrastructure labels in a multiselect… | Scheele et al., CVPR 2025 Workshops (EarthVision) |
| [spacenet-building-footprints](https://github.com/davidjurgens/potato-showcase/tree/main/image/aerial/spacenet-building-footprints) | Outline building footprints as closed polygons on satellite-style scenes with the geo_annotation… | Van Etten et al., arXiv 2018 |
| [xview](https://github.com/davidjurgens/potato-showcase/tree/main/image/aerial/xview) | Large-scale overhead imagery object detection | Lam et al., arXiv 2018 |

### [Classification](https://github.com/davidjurgens/potato-showcase/tree/main/image/classification)

| Design | Description | Reference |
|--------|-------------|-----------|
| [cub-200-birds](https://github.com/davidjurgens/potato-showcase/tree/main/image/classification/cub-200-birds) | CUB-200-2011 is a fine-grained bird image dataset of 11,788 photos across 200 species, each labeled with… | Wah et al., 2011 |
| [imagenet](https://github.com/davidjurgens/potato-showcase/tree/main/image/classification/imagenet) | Large-scale image classification following the ImageNet dataset | Deng et al., CVPR 2009 |
| [ms-coco](https://github.com/davidjurgens/potato-showcase/tree/main/image/classification/ms-coco) | Object detection annotation following the MS COCO format | Lin et al., ECCV 2014 |
| [open-images](https://github.com/davidjurgens/potato-showcase/tree/main/image/classification/open-images) | Large-scale image-level labeling following the Open Images dataset | Kuznetsova et al., IJCV 2020 |
| [pascal-voc](https://github.com/davidjurgens/potato-showcase/tree/main/image/classification/pascal-voc) | Multi-label object classification following the PASCAL Visual Object Classes challenge | Everingham et al., IJCV 2010 |
| [places365](https://github.com/davidjurgens/potato-showcase/tree/main/image/classification/places365) | Scene recognition and classification following the Places365 dataset | Zhou et al., IEEE TPAMI 2017 |

### [DocLayNet Document Layout Analysis](https://github.com/davidjurgens/potato-showcase/tree/main/image/doclaynet-document-layout)

| Design | Description | Reference |
|--------|-------------|-----------|
| [doclaynet-document-layout](https://github.com/davidjurgens/potato-showcase/tree/main/image/doclaynet-document-layout) | Document layout analysis with bounding box annotations | Pfitzmann et al., KDD 2022 |

### [Driving](https://github.com/davidjurgens/potato-showcase/tree/main/image/driving)

| Design | Description | Reference |
|--------|-------------|-----------|
| [bdd100k](https://github.com/davidjurgens/potato-showcase/tree/main/image/driving/bdd100k) | BDD100K is a 100,000-video driving dataset from UC Berkeley spanning detection, segmentation, lane… | Yu et al., CVPR 2020 |
| [kitti](https://github.com/davidjurgens/potato-showcase/tree/main/image/driving/kitti) | Autonomous driving benchmark for object detection | Geiger et al., CVPR 2012 |

### [FLAIR: French Land Cover from Aerospace Imagery](https://github.com/davidjurgens/potato-showcase/tree/main/image/flair-aerial-land-use)

| Design | Description | Reference |
|--------|-------------|-----------|
| [flair-aerial-land-use](https://github.com/davidjurgens/potato-showcase/tree/main/image/flair-aerial-land-use) | Land use and land cover classification from high-resolution aerial imagery | Garioud et al., NeurIPS 2023 |

### [Generation Eval](https://github.com/davidjurgens/potato-showcase/tree/main/image/generation-eval)

| Design | Description | Reference |
|--------|-------------|-----------|
| [richhf-18k-text-to-image-feedback](https://github.com/davidjurgens/potato-showcase/tree/main/image/generation-eval/richhf-18k-text-to-image-feedback) | Mark implausible regions, misaligned prompt words, and four quality scores for an image using… | Liang et al., CVPR 2024 |
| [sr-prominence-artifact-noticeability](https://github.com/davidjurgens/potato-showcase/tree/main/image/generation-eval/sr-prominence-artifact-noticeability) | Judge whether a highlighted region of an upscaled image shows a distorted texture with… | Molodetskikh et al., NeurIPS 2026 Evaluations & Datasets Track |
| [t2i-compbench](https://github.com/davidjurgens/potato-showcase/tree/main/image/generation-eval/t2i-compbench) | T2I-CompBench is a 6,000-prompt benchmark for compositional text-to-image generation | Huang et al., NeurIPS 2023 |

### [Historical Documents](https://github.com/davidjurgens/potato-showcase/tree/main/image/historical-documents)

| Design | Description | Reference |
|--------|-------------|-----------|
| [latin-in-historical-books](https://github.com/davidjurgens/potato-showcase/tree/main/image/historical-documents/latin-in-historical-books) | Box every Latin fragment on a printed page and pick its categories with image_annotation. Pages are… | Wu et al., EACL 2026 |
| [miktub-maltese-handwriting-lines](https://github.com/davidjurgens/potato-showcase/tree/main/image/historical-documents/miktub-maltese-handwriting-lines) | Transcribe handwritten line images and rate legibility, using text and radio. The lines are… | Koppens and Borg, LT4HALA 2026 |
| [sahidic-coptic-line-transcription](https://github.com/davidjurgens/potato-showcase/tree/main/image/historical-documents/sahidic-coptic-line-transcription) | Outline each Coptic manuscript line as a polygon and type its diplomatic transcription with… | Quattrini et al., ICDAR 2026 |

### [Human Pose](https://github.com/davidjurgens/potato-showcase/tree/main/image/human-pose)

| Design | Description | Reference |
|--------|-------------|-----------|
| [vitpose-keypoint-annotation](https://github.com/davidjurgens/potato-showcase/tree/main/image/human-pose/vitpose-keypoint-annotation) | Annotate human body keypoints and classify pose categories in images | Template |

### [IndicDLP Multilingual Document Layout Regions](https://github.com/davidjurgens/potato-showcase/tree/main/image/indicdlp-document-layout)

| Design | Description | Reference |
|--------|-------------|-----------|
| [indicdlp-document-layout](https://github.com/davidjurgens/potato-showcase/tree/main/image/indicdlp-document-layout) | Box each region of a document page and pick one of 42 classes with image_annotation. The three… | Nath et al., ICDAR 2025 |

### [Medical](https://github.com/davidjurgens/potato-showcase/tree/main/image/medical)

| Design | Description | Reference |
|--------|-------------|-----------|
| [camelyon-pathology](https://github.com/davidjurgens/potato-showcase/tree/main/image/medical/camelyon-pathology) | Pathology slide annotation for breast cancer metastasis detection | Ehteshami Bejnordi et al., JAMA 2017 |
| [chexpert](https://github.com/davidjurgens/potato-showcase/tree/main/image/medical/chexpert) | Multi-label classification of chest radiographs for 14 observations | Irvin et al., AAAI 2019 |
| [dentalds-pediatric-dental-staging](https://github.com/davidjurgens/potato-showcase/tree/main/image/medical/dentalds-pediatric-dental-staging) | Box each left mandibular tooth and set the Demirjian stage with image_annotation attributes, after… | Wang et al., MICCAI 2025 |
| [egosurghands-hand-pose-review](https://github.com/davidjurgens/potato-showcase/tree/main/image/medical/egosurghands-hand-pose-review) | Judge whether a projected hand skeleton matches the real hand and mark the true wrist with radio… | Pal et al., arXiv 2026 |
| [gazevalm-xray-realism](https://github.com/davidjurgens/potato-showcase/tree/main/image/medical/gazevalm-xray-realism) | Judge chest X-rays as real or synthetic and record the visual cues aloud with record_audio, after… | Wong et al., ETRA '26 |
| [mimic-cxr](https://github.com/davidjurgens/potato-showcase/tree/main/image/medical/mimic-cxr) | Large-scale chest radiograph classification based on MIMIC-CXR. Multi-label classification with 14… | Johnson et al., Scientific Data 2019 |
| [oculo-ocular-ultrasound-abnormalities](https://github.com/davidjurgens/potato-showcase/tree/main/image/medical/oculo-ocular-ultrasound-abnormalities) | Mark every abnormality visible in an ocular B-scan with multiselect and radio schemes, after Oculo.… | Kumari et al., MICCAI 2026 |

### [OmniDocBench Comprehensive Document Parsing](https://github.com/davidjurgens/potato-showcase/tree/main/image/omnidocbench-document-parsing)

| Design | Description | Reference |
|--------|-------------|-----------|
| [omnidocbench-document-parsing](https://github.com/davidjurgens/potato-showcase/tree/main/image/omnidocbench-document-parsing) | Comprehensive document parsing annotation covering layout detection, text recognition, table structure,… | Ouyang et al., CVPR 2025 |

### [Point Clouds](https://github.com/davidjurgens/potato-showcase/tree/main/image/point-clouds)

| Design | Description | Reference |
|--------|-------------|-----------|
| [nuscenes-3d-cuboids](https://github.com/davidjurgens/potato-showcase/tree/main/image/point-clouds/nuscenes-3d-cuboids) | Draw 3D cuboids on a lidar point cloud and label each with one of 23 classes plus attributes. The… | Caesar et al., CVPR 2020 |

### [Segment Anything (SA-1B) Interactive Segmentation](https://github.com/davidjurgens/potato-showcase/tree/main/image/sa1b-segment-anything)

| Design | Description | Reference |
|--------|-------------|-----------|
| [sa1b-segment-anything](https://github.com/davidjurgens/potato-showcase/tree/main/image/sa1b-segment-anything) | Interactive image segmentation annotation | Kirillov et al., ICCV 2023 |

### [Segmentation](https://github.com/davidjurgens/potato-showcase/tree/main/image/segmentation)

| Design | Description | Reference |
|--------|-------------|-----------|
| [ade20k](https://github.com/davidjurgens/potato-showcase/tree/main/image/segmentation/ade20k) | ADE20K is a scene parsing dataset from MIT CSAIL with dense pixel labels for objects, stuff, and parts | Zhou et al., CVPR 2017 |
| [cityscapes](https://github.com/davidjurgens/potato-showcase/tree/main/image/segmentation/cityscapes) | Urban scene understanding with instance-level semantic labeling | Cordts et al., CVPR 2016 |
| [lip-human-parsing](https://github.com/davidjurgens/potato-showcase/tree/main/image/segmentation/lip-human-parsing) | Pixel-level human body part segmentation | Gong, Liang, Zhang, Shen & Lin, CVPR 2017 |

### [Specialized](https://github.com/davidjurgens/potato-showcase/tree/main/image/specialized)

| Design | Description | Reference |
|--------|-------------|-----------|
| [absvis-abstract-concept-attributions](https://github.com/davidjurgens/potato-showcase/tree/main/image/specialized/absvis-abstract-concept-attributions) | Write abstract concepts for a photo, rate a candidate concept, and pick the best and worst of four… | Tater et al., EMNLP 2025 |
| [capmit1003-click-contingent-captioning](https://github.com/davidjurgens/potato-showcase/tree/main/image/specialized/capmit1003-click-contingent-captioning) | Reveal a blurred image with up to 10 clicks, then caption it, using click_reveal and text on eight… | Zanca et al., arXiv 2024 |
| [celeba](https://github.com/davidjurgens/potato-showcase/tree/main/image/specialized/celeba) | CelebA is a face dataset of 202,599 celebrity images, each labeled with 40 binary attributes, identity,… | Liu et al., ICCV 2015 |
| [deepfashion](https://github.com/davidjurgens/potato-showcase/tree/main/image/specialized/deepfashion) | DeepFashion is a clothes recognition and retrieval dataset of 800,000+ images labeled with 50 categories,… | Liu et al., CVPR 2016 |
| [detection-reannotation-soft-labels](https://github.com/davidjurgens/potato-showcase/tree/main/image/specialized/detection-reannotation-soft-labels) | Vote on the class of a boxed object, with a can't-solve option, using image_region and radio. Stage… | Penquitt et al., NeurIPS 2026 Evaluations & Datasets Track |
| [docbank](https://github.com/davidjurgens/potato-showcase/tree/main/image/specialized/docbank) | Document layout analysis benchmark | Li et al., COLING 2020 |
| [iwildcam](https://github.com/davidjurgens/potato-showcase/tree/main/image/specialized/iwildcam) | Camera trap image classification for wildlife monitoring | Beery et al., CVPR 2019 |
| [mist-multilingual-scene-text](https://github.com/davidjurgens/potato-showcase/tree/main/image/specialized/mist-multilingual-scene-text) | Image polygon annotation with script, legibility, and transcription attributes for scene text in 11… | Mundra et al., WACV 2026 |
| [mvtec-ad](https://github.com/davidjurgens/potato-showcase/tree/main/image/specialized/mvtec-ad) | Anomaly detection and localization in industrial images | Bergmann, Fauser, Sattlegger & Steger, CVPR 2019 |
| [wikiart](https://github.com/davidjurgens/potato-showcase/tree/main/image/specialized/wikiart) | Art classification by style, genre, and artist (Saleh & Elgammal, 2015) | Saleh & Elgammal, 2015 |

### [Visual Grounding](https://github.com/davidjurgens/potato-showcase/tree/main/image/visual-grounding)

| Design | Description | Reference |
|--------|-------------|-----------|
| [coordimap-verbal-elicitation-paths](https://github.com/davidjurgens/potato-showcase/tree/main/image/visual-grounding/coordimap-verbal-elicitation-paths) | Anchor each unit of a spoken description on a picture with image_annotation points, polygons, and… | Schacht, Gaze4NLP workshop at LREC 2026 |
| [pixmo-points-pointing](https://github.com/davidjurgens/potato-showcase/tree/main/image/visual-grounding/pixmo-points-pointing) | Collect the pointing supervision behind Molmo: place a point on what each referring expression… | Deitke et al., 2024 |
| [refcoco-expression](https://github.com/davidjurgens/potato-showcase/tree/main/image/visual-grounding/refcoco-expression) | Visual grounding task where annotators draw bounding boxes around objects referred to by natural language… | Yu et al., ECCV 2016 |
| [spot-the-ball-social-inference](https://github.com/davidjurgens/potato-showcase/tree/main/image/visual-grounding/spot-the-ball-social-inference) | Three landmark guesses for where a removed ball sat, after Spot The Ball. Sample images are… | Balamurugan et al., CVPR 2026 |
| [visual-genome-region-descriptions](https://github.com/davidjurgens/potato-showcase/tree/main/image/visual-grounding/visual-genome-region-descriptions) | Draw bounding boxes on photographs and describe each boxed region, using region_caption and the… | Krishna et al., IJCV 2017 |

### [Visual QA](https://github.com/davidjurgens/potato-showcase/tree/main/image/visual-qa)

| Design | Description | Reference |
|--------|-------------|-----------|
| [drawedumath-student-math-images](https://github.com/davidjurgens/potato-showcase/tree/main/image/visual-qa/drawedumath-student-math-images) | Describe a student's hand-drawn math response and answer teacher questions on errors and strategy… | Baral et al., NAACL 2025 |
| [textvqa-reading-in-images](https://github.com/davidjurgens/potato-showcase/tree/main/image/visual-qa/textvqa-reading-in-images) | TextVQA is a visual question answering dataset where reading scene text in the image is needed to answer | Singh et al., CVPR 2019 |
| [vqav2-visual-question-answering](https://github.com/davidjurgens/potato-showcase/tree/main/image/visual-qa/vqav2-visual-question-answering) | VQA v2.0 is a balanced visual question answering benchmark of open-ended questions over COCO images, with… | Goyal et al., CVPR 2017 |

### [WTW Wired Table Structure Annotation](https://github.com/davidjurgens/potato-showcase/tree/main/image/wtw-table-structure-annotation)

| Design | Description | Reference |
|--------|-------------|-----------|
| [wtw-table-structure-annotation](https://github.com/davidjurgens/potato-showcase/tree/main/image/wtw-table-structure-annotation) | Cell-grid structure annotation for photographed and scanned wired tables, based on the WTW (Wired Table in… | Long et al., ICCV 2021 |

### [xBD: Building Damage Assessment from Satellite Imagery](https://github.com/davidjurgens/potato-showcase/tree/main/image/xbd-building-damage)

| Design | Description | Reference |
|--------|-------------|-----------|
| [xbd-building-damage](https://github.com/davidjurgens/potato-showcase/tree/main/image/xbd-building-damage) | Building damage assessment from pre- and post-disaster satellite imagery | Gupta et al., CVPR Workshops 2019 |

## Quick Start

```bash
# Navigate to a specific task
cd image/classification/ms-coco

# Run with Potato
potato start config.yaml
```

## Task Count

**Total: 57 image annotation tasks** across 19 subcategories
