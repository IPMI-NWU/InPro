# Seeing More with Less: Introspective Prototype-guided Learning for Gaze-Supervised Cardiac Segmentation

![](./fig/fig-intro.png)

> Cardiac segmentation is essential for cardiovascular disease diagnosis, but obtaining pixel-level annotations remains labor-intensive and costly, underscoring the need for annotation-efficient strategies. Gaze provides a cost-effective source of weak supervision that can be seamlessly integrated into clinical workflows. However, in multi-class settings, gaze sparsity and ambiguity compromise the reliability and spatial coverage of supervision, while visual similarities between adjacent anatomical structures further exacerbate class confusion. To address these challenges, we propose Introspective Prototype-guided Learning (InPro), which aims to learn discriminative anatomical representations from sparse gaze cues for cardiac segmentation. Specifically, the introspective prototype construction builds reliable prototypes through inter-view similarity queries and an introspective matching strategy. Building upon these prototypes, consensus category propagation selectively infers class assignments for unlabeled regions through cross-view prototype consensus, enabling propagation of sparse supervision. Finally, prototype-centric discrimination employs prototypes as anchors to enhance intra-class consistency and inter-class separability, improving discrimination between adjacent anatomical structures.


![](./fig/fig-method.png)

# Model Weights
The download links and extraction codes for our model weights are as follows：[Checkpoint](https://pan.baidu.com/s/1cRE9u6sSXicBgcr9r1AgjA?pwd=7777)

# Datasets
1. The MSCMR dataset with mask annotations can be downloaded from [MSCMRseg](https://zmiclab.github.io/zxh/0/mscmrseg19/data.html).
2. The ACDC dataset with mask annotations can be downloaded from [ACDC](https://www.creatis.insa-lyon.fr/Challenge/acdc/).

The gaze annotations for both the ACDC and MSCMRseg datasets, along with our self-developed gaze acquisition software (CardioGaze), will be publicly released upon acceptance of the paper.

## Qualitative Results
![1.0](./fig/fig-exp.png)

## Requirements
* python 3.8 <br>
* torch 1.12.0<br>
* numpy 1.24.4<br>
* medpy 0.5.1<br>
* nibabel 5.2.1<br>
* pandas 2.0.3<br>
* scikit-image 0.21.0<br>

## Acknowledgement
This repo partially uses code from [CycleMix](https://github.com/BWGZK/CycleMIx).
