<div align="center">

<img src="assets/etaearth-icon.png" width="240" alt="EtaEarth">

<h2 align="center">Elastic-Depth Multimodal Earth Observation Foundation Model<br>with Unified Spatiotemporal Latent Prediction</h2>

Yuxiang Zhang, Pengfei Zhang, Wenyuan Li, Han Ma, Yichuan Ma, Mengmeng Zhang, Wei Li, Ran Tao, Shunlin Liang

[[Paper 📰 coming soon]]() [[Project Page ✨]](https://yuxiangzhang-bit.github.io/EtaEarth-website/) [[Datasets 🤗 coming soon]](https://huggingface.co/datasets/YuxiangZhang-BIT/)

[Overview](#overview) · [Architecture](#architecture) · [Pretraining](#pretraining) · [Results](#results) · [Contact](#contact)

</div>

## Overview

**EtaEarth** learns from aerial images, satellite time series, radar observations, and hyperspectral imagery. A single pretrained backbone can run at different computational depths by changing how many times it applies the same Transformer layers.

- **70.9 million observations** across eight modalities support pretraining.
- **54.9% fewer backbone parameters** than a layer-stacked Transformer at matched width and effective depth, with higher scores on all five tasks in the architecture comparison.
- **30 downstream datasets and 41 evaluation settings** cover six areas of Earth observation.

<p align="center">
  <!-- <img src="assets/etaearth_task_radar_transparent.png" width="560" alt="Radar chart  -->
  <img src="assets/etaearth_task_radar.png" width="560" alt="Radar chart 
  comparing EtaEarth-Base at two training depths with ten foundation models across six Earth observation task groups">
</p>

**Downstream performance across 30 datasets and 41 evaluation settings.** The two EtaEarth curves show the Base model trained with one or three loop steps per layer group. Both configurations use 46.47M backbone parameters and achieve comparable performance on most tasks.

> **Release status**  
> This repository currently contains the method overview, experimental highlights, and figures. Training code, inference scripts, and pretrained checkpoints are not included in this version.

## Architecture

![EtaEarth architecture showing the EO tokenizer, hierarchical encoders, and teacher–student latent prediction](assets/EtaEarth.png)

**Sensor-adaptive EO tokenizer.** The tokenizer uses ground sampling distance and wavelength information to project observations onto sensor-specific patch grids in a shared feature space. Polarization-specific corrections distinguish VV and VH radar channels that share a carrier wavelength.

**Hierarchical encoding.** The Unimodal Encoder learns spatial and temporal relationships within each modality. After spatial alignment, the Multi-modal Encoder lets observations from different sensors interact at each location. It returns both a fused spatial map and features indexed by modality and observation time.

**Elastic-depth layer looping.** Each encoder applies two groups of Transformer layers, repeating each group $K$ times. A loop-conditioned residual modulator adjusts the attention and feed-forward updates at each step. Increasing $K$ adds computation while keeping the backbone parameter count fixed.

| Model | Backbone parameters | Embedding dimension | Layers (K = 1) | Layers (K = 3) |
| --- | ---: | ---: | ---: | ---: |
| EtaEarth‑Base | 46.47M | 768 | 2 | 6 |
| EtaEarth‑Large | 128.36M | 1024 | 4 | 12 |

Layer counts indicate effective depth per encoder. Backbone parameters include the tokenizer and both encoders.

## Pretraining

The corpus combines FLAIR-HUB, AI2-S2-NAIP, TS-S12, SEN12MS, and the EO-1 and GF-5B subsets of HyperGlobal-450K. It spans **1,377,594 regions of interest** at spatial resolutions from 0.2 to 30 m, with up to 175 spectral bands.

![Geographic coverage, sensor composition, and examples of the pretraining observations](assets/dataset.png)

### Unified Spatiotemporal Latent Prediction (UniSTLP)

A student predicts the features of hidden observations using targets supplied by a momentum teacher. Four tasks vary which parts of a scene or time series are visible.

| Task | Prediction target |
| --- | --- |
| Block Latent Prediction | Features inside masked spatial blocks |
| Saliency-Guided Latent Prediction | Spatial structures selected by progressively varying saliency bias and mask compactness |
| Next-Region Latent Prediction | The next region in a saliency-ranked sequence, given preceding regions in a single image |
| Next-Sequence Latent Forecasting | Future features at selected locations, given historical observations |

Spectral masking withholds bands from the student. Modality masking removes selected sensor features from the multi-modal context so the model can draw on complementary observations.

## Results

The table compares **EtaEarth-Base** at two computational depths across all six task groups. Both configurations use **46.47M backbone parameters**. Each uses the same loop count during downstream training and inference.

| Task | Evaluation | Metric (%) | 1 loop | 3 loops |
| --- | --- | --- | ---: | ---: |
| Scene classification | 6 datasets | Average mF1 | 73.9 | 73.9 |
| Land-cover and agricultural mapping | 5 datasets | Average mIoU | **62.1** | 61.6 |
| Environmental and disaster monitoring | 3 datasets | Average mIoU | 80.2 | **81.7** |
| Multi-temporal and multi-modal analysis | 7 input settings | Average mIoU | 48.2 | **48.6** |
| Unseen-sensor transfer | EnMAP-CDL | mIoU | 67.1 | **68.1** |
| Cross-domain generalization | 8 transfer directions | Average mIoU | 21.8 | **23.2** |

Bold marks the higher score in each row. The encoders remain frozen while the tokenizer and task decoder are fine-tuned. The cross-domain average excludes in-domain baselines.

**When does depth help?** One loop matches three loops on average for scene classification and leads by 0.5 points on land-cover and agricultural mapping. The largest gains from deeper computation appear on individual datasets such as MADOS, where mIoU rises from 64.9% to 69.0%.

**How well does the frozen backbone transfer?** On EnMAP-CDL, the three-loop model reaches 65.0% mIoU with only the decoder trained. Fine-tuning the tokenizer alongside the decoder adds 3.1 points.

## Contact

For research questions, contact [Yuxiang Zhang](mailto:yxzhang7@hku.hk) or [Shunlin Liang](mailto:shunlin@hku.hk).
