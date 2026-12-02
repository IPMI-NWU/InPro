# Seeing More with Less: Introspective Prototype-guided Learning for Gaze-Supervised Cardiac Segmentation

![](./fig/fig-intro.png)

> Cardiac segmentation is essential for cardiovascular disease diagnosis, but obtaining pixel-level annotations remains labor-intensive and costly, underscoring the need for annotation-efficient strategies. Gaze provides a cost-effective source of weak supervision that can be seamlessly integrated into clinical workflows. However, in multi-class settings, gaze sparsity and ambiguity compromise the reliability and spatial coverage of supervision, while visual similarities between adjacent anatomical structures further exacerbate class confusion. To address these challenges, we propose Introspective Prototype-guided Learning (InPro), which aims to learn discriminative anatomical representations from sparse gaze cues for cardiac segmentation. Specifically, the introspective prototype construction builds reliable prototypes through inter-view similarity queries and an introspective matching strategy. Building upon these prototypes, consensus category propagation selectively infers class assignments for unlabeled regions through cross-view prototype consensus, enabling propagation of sparse supervision. Finally, prototype-centric discrimination employs prototypes as anchors to enhance intra-class consistency and inter-class separability, improving discrimination between adjacent anatomical structures.


![](./fig/fig-method.png)

# Model Weights
The download links and extraction codes for our model weights are as follows：[Checkpoint](https://pan.baidu.com/s/1cRE9u6sSXicBgcr9r1AgjA?pwd=7777)

The cardiac segmentation experiments use ACDC and MSCMRseg. The repository also includes a separate implementation for NCI-ISBI 2013 prostate MRI segmentation and Kvasir-SEG endoscopic polyp segmentation.

| Dataset | Modality | Segmentation target | Source |
| --- | --- | --- | --- |
| **ACDC** | Cardiac MRI | RV, MYO, and LV | [Dataset website](https://www.creatis.insa-lyon.fr/Challenge/acdc/) |
| **MSCMRseg** | Multi-sequence cardiac MRI | RV, MYO, and LV | [Dataset website](https://zmiclab.github.io/zxh/0/mscmrseg19/data.html) |
| **NCI-ISBI 2013** | T2-weighted prostate MRI | Prostate; binary masks in the current loader | [TCIA dataset page](https://www.cancerimagingarchive.net/analysis-result/isbi-mr-prostate-2013/) |
| **Kvasir-SEG** | RGB gastrointestinal endoscopy | Polyp | [Dataset website](https://datasets.simula.no/kvasir-seg/) |

The gaze annotations for both the ACDC and MSCMRseg datasets, along with our self-developed gaze acquisition software (CardioGaze), will be publicly released upon acceptance of the paper.

Obtain the images and reference masks from the original dataset providers and follow their access and usage terms. Use the same patient-level splits and preprocessing as the corresponding experiment when reproducing results; slices from the same patient should not be distributed across training, validation, and test sets.

## Requirements
The reference dependency versions provided for this project are:

| Dependency | Version |
| --- | --- |
| Python | `3.8` |
| PyTorch | `1.12.0` |
| NumPy | `1.24.4` |
| MedPy | `0.5.1` |
| NiBabel | `5.2.1` |
| pandas | `2.0.3` |
| scikit-image | `0.21.0` |

## Training

### Configure the experiment

Before launching training:

1. Prepare the dataset and verify the weak-label source in `data/mscmr.py`.
2. Check the initialization checkpoint in `main.py`. The current implementation unconditionally loads the checkpoint specified by its local `model_path` before entering training, including when `--resume` is provided. The example commands below therefore require that initialization checkpoint to be configured and available; they do not describe training from random initialization.
3. Select a separate output directory for each dataset and experiment.

### ACDC

```bash
python main.py \
    --dataset ACDC_dataset \
    --model Unet_p \
    --output_dir output/ACDC/ \
    --GPU_ids 0
```

### MSCMRseg

```bash
python main.py \
    --dataset MSCMR_dataset \
    --model Unet_p \
    --output_dir output/MSCMR/ \
    --GPU_ids 0
```

The active model builder currently returns `Unet_prototype`; the `--model` argument alone does not switch architectures.

## Inference and Evaluation

The evaluation entry point is `main_test.py`, which calls `infer()` in `inference.py`.

### Exported results

```text
<output_folder>/
├── masks/          # Reference masks copied for evaluation
├── predictions/    # Predicted segmentation volumes
└── stats.csv       # Per-volume, per-structure Dice and summary statistics
```

The current exporter writes uncompressed `.nii` files for the standard `.nii.gz` input filenames. Predictions are mapped back to the reference-mask grid before export.

Dice is evaluated separately for RV, MYO, and LV. When both prediction and reference are empty for a structure, the implementation assigns Dice `1`; when only one is empty, it assigns Dice `0`.

In `stats.csv`, `Dice mean` averages the volume–structure records, whereas `Dice std` is the sample standard deviation of those pooled records. It is **not** the standard deviation of the per-volume three-class averages. Keep this aggregation distinction explicit when preparing comparison tables.

## Qualitative Results
![1.0](./fig/fig-exp.png)

## Acknowledgements

This repository builds in part on [CycleMix](https://github.com/BWGZK/CycleMIx). We thank its authors for sharing their implementation, and the ACDC, MSCMRseg, NCI-ISBI, and Kvasir-SEG data providers for making their datasets available to the research community.
