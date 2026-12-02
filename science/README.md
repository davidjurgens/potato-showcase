# Science Annotation Tasks

This category contains annotation task designs for scientific data, including microscopy and pathology images, medical volumes, physiological signals, agriculture, chemistry and spectra, astronomy, and genomics. Each design follows a published dataset or protocol and states where it adapts it.

> Run these designs in [Potato](https://www.potatoannotator.com). See the [documentation](https://www.potatoannotator.com/docs) for the annotation types these designs use.

## Subcategories

### [Agriculture](https://github.com/davidjurgens/potato-showcase/tree/main/science/agriculture)

| Design | Description | Reference |
|--------|-------------|-----------|
| [tpc268-plant-counting](https://github.com/davidjurgens/potato-showcase/tree/main/science/agriculture/tpc268-plant-counting) | Count plants with landmark points and three exemplar boxes per image using image_annotation. Images… | Xu et al., CVPR 2026 |

### [Astronomy](https://github.com/davidjurgens/potato-showcase/tree/main/science/astronomy)

| Design | Description | Reference |
|--------|-------------|-----------|
| [galaxy-zoo-2-morphology-tree](https://github.com/davidjurgens/potato-showcase/tree/main/science/astronomy/galaxy-zoo-2-morphology-tree) | Classify ten real Galaxy Zoo 2 galaxy images with an 11-question decision tree chained with… | Willett et al., MNRAS 2013 |
| [gravity-spy-ligo-glitch-classification](https://github.com/davidjurgens/potato-showcase/tree/main/science/astronomy/gravity-spy-ligo-glitch-classification) | Classify eight real Gravity Spy spectrograms of LIGO detector glitches into 22 classes with a radio… | Zevin et al., Classical and Quantum Gravity 2017 |

### [Chemistry](https://github.com/davidjurgens/potato-showcase/tree/main/science/chemistry)

| Design | Description | Reference |
|--------|-------------|-----------|
| [odor-perception-rating-keller-vosshall](https://github.com/davidjurgens/potato-showcase/tree/main/science/chemistry/odor-perception-rating-keller-vosshall) | Rate how a molecule smells from its drawn structure, using sliders for intensity, pleasantness… | Keller and Vosshall, BMC Neuroscience 2016 |

### [Genomics](https://github.com/davidjurgens/potato-showcase/tree/main/science/genomics)

| Design | Description | Reference |
|--------|-------------|-----------|
| [biolip2-ligand-binding-site-review](https://github.com/davidjurgens/potato-showcase/tree/main/science/genomics/biolip2-ligand-binding-site-review) | View a ligand-bound PDB structure in 3D, mark the residues that touch a named ligand, and judge… | Zhang et al., Nucleic Acids Research 2023 |
| [clinvar-variant-classification-acmg](https://github.com/davidjurgens/potato-showcase/tree/main/science/genomics/clinvar-variant-classification-acmg) | Classify variants in igv.js with five ACMG/AMP terms and tick evidence criteria. The ten cases are… | Richards et al., Genetics in Medicine 2015 |

### [Medical Volumes](https://github.com/davidjurgens/potato-showcase/tree/main/science/medical-volumes)

| Design | Description | Reference |
|--------|-------------|-----------|
| [lidc-idri-lung-nodules](https://github.com/davidjurgens/potato-showcase/tree/main/science/medical-volumes/lidc-idri-lung-nodules) | Outline lung nodules on chest CT volumes in three linked views and rate nine characteristics, with… | Armato et al., Medical Physics 2011 |
| [msd-spleen-ct-segmentation](https://github.com/davidjurgens/potato-showcase/tree/main/science/medical-volumes/msd-spleen-ct-segmentation) | Paint the spleen on CT volumes in three linked views with window presets, with a 3D U-Net… | Antonelli et al., Nature Communications 2022 |

### [Microscopy](https://github.com/davidjurgens/potato-showcase/tree/main/science/microscopy)

| Design | Description | Reference |
|--------|-------------|-----------|
| [coral-neuron-tracing-fmost](https://github.com/davidjurgens/potato-showcase/tree/main/science/microscopy/coral-neuron-tracing-fmost) | Trace neuron fibers as labeled skeleton nodes in a 3D volume, with SWC export, in the CORAL… | Yang et al., NeurIPS 2026 poster |
| [dsb2018-nucleus-outlines](https://github.com/davidjurgens/potato-showcase/tree/main/science/microscopy/dsb2018-nucleus-outlines) | Draw one polygon per nucleus on ten real images from the CC0 2018 Data Science Bowl set, with… | Caicedo et al., Nature Methods 2019 |
| [hpa-protein-localization](https://github.com/davidjurgens/potato-showcase/tree/main/science/microscopy/hpa-protein-localization) | Select every compartment a protein localizes to on four-channel microscopy images, using 28 HPA… | Ouyang et al., Nature Methods 2019 |
| [nuinsseg-nuclei-ambiguous-areas](https://github.com/davidjurgens/potato-showcase/tree/main/science/microscopy/nuinsseg-nuclei-ambiguous-areas) | Outline nuclei and mark ambiguous areas with polygons on ten real H&E patches, with Cellpose… | Mahbod et al., Scientific Data 2024 |

### [Pathology](https://github.com/davidjurgens/potato-showcase/tree/main/science/pathology)

| Design | Description | Reference |
|--------|-------------|-----------|
| [bracs-breast-roi-subtyping](https://github.com/davidjurgens/potato-showcase/tree/main/science/pathology/bracs-breast-roi-subtyping) | Outline and label breast lesion regions with seven BRACS categories in the deep-zoom viewer, then… | Brancati et al., Database 2022 |
| [panda-prostate-gleason](https://github.com/davidjurgens/potato-showcase/tree/main/science/pathology/panda-prostate-gleason) | Outline benign tissue and Gleason patterns 3, 4 and 5 on a prostate biopsy in the deep-zoom viewer… | Bulten et al., Nature Medicine 2022 |

### [Physiology](https://github.com/davidjurgens/potato-showcase/tree/main/science/physiology)

| Design | Description | Reference |
|--------|-------------|-----------|
| [chb-mit-seizure-onset-offset](https://github.com/davidjurgens/potato-showcase/tree/main/science/physiology/chb-mit-seizure-onset-offset) | Mark the onset and end of seizures in ten real multichannel scalp EEG excerpts from one pediatric… | Shoeb and Guttag, ICML 2010 |
| [mit-bih-arrhythmia-rhythm-episodes](https://github.com/davidjurgens/potato-showcase/tree/main/science/physiology/mit-bih-arrhythmia-rhythm-episodes) | Review rhythm episodes and beat labels on ten real two-channel ECG excerpts, using the time_series… | Moody and Mark, IEEE Engineering in Medicine and Biology Magazine 2001 |
| [pamap2-activity-intervals](https://github.com/davidjurgens/potato-showcase/tree/main/science/physiology/pamap2-activity-intervals) | Review and correct activity intervals on ten real wrist IMU and heart-rate excerpts, with… | Reiss and Stricker, ISWC 2012 |
| [physionet-2018-sleep-arousals](https://github.com/davidjurgens/potato-showcase/tree/main/science/physiology/physionet-2018-sleep-arousals) | Score two-minute polysomnogram excerpts with AASM sleep stages in 30-second epochs, then mark typed… | Ghassemi et al., CinC 2018 |
| [sleep-edf-hypnogram-epochs](https://github.com/davidjurgens/potato-showcase/tree/main/science/physiology/sleep-edf-hypnogram-epochs) | Score ten real overnight polysomnogram excerpts one 30-second epoch at a time with Rechtschaffen… | Kemp et al., IEEE Transactions on Biomedical Engineering 2000 |

### [Spectroscopy](https://github.com/davidjurgens/potato-showcase/tree/main/science/spectroscopy)

| Design | Description | Reference |
|--------|-------------|-----------|
| [massbank-ms2-peak-annotation](https://github.com/davidjurgens/potato-showcase/tree/main/science/spectroscopy/massbank-ms2-peak-annotation) | Pick the fragment peaks of an MS/MS spectrum and assign each a formula and a status, using ten real… | Neumann et al., Nucleic Acids Research 2025 |

## Quick Start

```bash
# Navigate to a specific task
cd science/microscopy/hpa-protein-localization

# Run with Potato
potato start config.yaml
```

## Task Count

**Total: 20 science annotation tasks** across 9 subcategories
