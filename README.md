<div align="center">

# Awesome Super-Resolution in the Dark

### A research map for low-light image and video super-resolution

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Works](https://img.shields.io/badge/curated%20works-49-8A2BE2)](#papers-by-setting)
[![Datasets](https://img.shields.io/badge/task--specific%20datasets-7-0B6E99)](#datasets-and-benchmarks)
[![Maintenance](https://img.shields.io/badge/maintenance-evidence--based-2EA44F)](MAINTENANCE.md)
[![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-blue.svg)](LICENSE)

*From dim, low-resolution observations to faithful, well-illuminated detail.*

</div>

> **Why this list exists.** Low-light super-resolution is not simply “enhancement + upsampling.” Darkness, sensor noise, blur, color distortion, and missing spatial detail are coupled at capture time. This repository maps the papers, code, and datasets that model that coupling explicitly.

<div align="center">

[Explore the field](#research-map) · [Browse papers](#papers-by-setting) · [Find data](#datasets-and-benchmarks) · [Suggest an entry](CONTRIBUTING.md) · [See maintenance policy](MAINTENANCE.md)

</div>

## At a glance

| Start here | What you will find |
|---|---|
| **New to the field** | Read [RELLISUR](#datasets-and-benchmarks), then **RELIEF**, **BrZoNet**, and **TriCo** for the single-image problem formulation. |
| **Building a method** | Compare model families in the [research map](#research-map), then use the tables to locate official code and training data. |
| **Working with RAW, events, burst, or video** | Jump directly to the modality-specific tracks; these settings should not be compared as if they had identical input information. |
| **Maintaining the list** | Follow the [evidence hierarchy](MAINTENANCE.md) and submit only verifiable metadata. |

## Scope and editorial policy

**Core scope:** methods that reconstruct a well-illuminated, high-resolution image or video from low-light low-resolution observations (LLLR → NLHR/WIHR). This includes real/synthetic single-image, RAW/sRGB, burst, event, and video settings.

**Intentionally separated:** low-light face SR and domain-specific imaging are valuable but use different priors and data protocols, so they appear in their own track. Generic LLIE, ordinary SR, and simple cascades are not listed as core methods unless they establish a benchmark or directly inform the joint task.

**Resource labels:** **Code** = author-maintained runnable release; **Repository** = author repository exists but is incomplete/minimal; **Announced** = relevant implementation is promised; **On request** = the paper directs readers to contact the authors for code; **—** = no author-maintained release located at curation time.

## Research map

```mermaid
flowchart LR
    A[Low-light low-resolution observation] --> B{Available signal}
    B --> C[Single image / sRGB]
    B --> D[RAW + sRGB]
    B --> E[Burst / video]
    B --> F[Event + video]
    C --> G[Joint reconstruction]
    D --> H[Sensor-aware fusion]
    E --> I[Temporal propagation]
    F --> J[Cross-modal fusion]
    G --> K[NLHR image]
    H --> K
    I --> L[WIHR video]
    J --> L
```

| Family | Representative ideas | Representative papers |
|---|---|---|
| **Joint direct reconstruction** | Learn one LLLR → NLHR mapping; avoid cascade error accumulation | LSR, RELIEF, JLSN |
| **Illumination / reflectance decoupling** | Treat luminance and detail as related but distinct signals | BrZoNet, UltraIS, LoLiSRFlow |
| **Prior-guided reconstruction** | Introduce semantic, codebook, frequency, or degradation priors | TriCo, MSIRNet, DTP, DARE |
| **One-step generative restoration** | Adapt a diffusion or flow-matching update to the input degradation | DARE, RASR, DeLang-SR |
| **Sensor-aware fusion** | Preserve RAW radiance information while using sRGB/ISP cues | JSLNet, SRRIIE |
| **Temporal and event-assisted recovery** | Use complementary frames or high-contrast event streams | DFEVSR, VSRELL, RetinexEVSR |
| **Face-specific restoration** | Preserve identity, structure, and texture under coupled face degradation | IC-FSRDENet, DiffLLFace |

## Papers by setting

*Last literature search: 11 December 2026 · 21 papers from 2026.*

### 1. Single-image, natural-scene LLSR

| Year | Method | Paper | Venue | Key contribution | Resources |
|---:|---|---|---|---|---|
| 2027 | Cognition–Vision Fusion | [Bridging the semantic gap in extreme degradation: A cognition-vision synergistic fusion framework for coupled low-light super-resolution](https://doi.org/10.1016/j.inffus.2026.104623) | Information Fusion 2027 (available online in 2026) | EEG-derived priors guide diffusion restoration with image-only inference | — |
| 2026 | DeLang-SR | [Decoupling Direction and Magnitude: Language-Steered Flow Matching for Super-Resolution in the Dark](https://arxiv.org/abs/2611.10485) | [NeurIPS 2026 (poster)](https://neurips.cc/virtual/2026/loc/sydney/poster/149168) | Language-conditioned one-step flow matching with spatially adaptive update strength | [Code & weights](https://github.com/moriyaya/DeLang-SR) |
| 2026 | RASR | [RASR: Retinex-Guided Adaptive One-Step Diffusion for Low-Light Image Super-Resolution](https://doi.org/10.3390/s26185811) | Sensors 2026 | Retinex decomposition and a per-image timestep for one-step restoration | On request |
| 2026 | IPCMoE | [Integrating Perceptual Cues with Mixture-of-Experts for Low-Light Image Restoration](https://doi.org/10.1016/j.neunet.2026.108915) | Neural Networks 2026 | Perceptual routing and task-specific experts, with a joint enhancement and SR variant | — |
| 2026 | SNOC | [SNOC: Subtle Nested Objective Configuration for Joint Ultra-Low-Light Enhancement and Super-Resolution](https://doi.org/10.1145/3805622.3810773) | ACM ICMR 2026 | Nested optimization with adaptive objective selection for ultra-dark inputs | — |
| 2026 | — | [Illumination-Adaptive Super-Resolution Enhancement for Low-Light Images Based on Vision Transformers and Human Visual Contrast Sensitivity Modeling](https://doi.org/10.64972/jaat.2026v4.292p26:346-356) | Journal of Applied Automation Technologies 2026 | Illumination-aware Transformer trained with a contrast-sensitivity loss | — |
| 2026 | — | [Cognition-Enhanced One-Step Diffusion Model for Degradation-Aware Super-Resolution in the Dark](https://doi.org/10.1109/ICASSP55912.2026.11463796) | ICASSP 2026 | Cognition-guided one-step diffusion for low-light SR | — |
| 2026 | DTP | [Dual-Path Learning based on Frequency Structural Decoupling and Regional-Aware Fusion for Low-Light Image Super-Resolution](https://doi.org/10.1109/ICME66108.2026.11791900) | ICME 2026 | Frequency decoupling with dedicated luminance and texture paths | [Code](https://github.com/JXVision/DTP) · [Preprint](https://arxiv.org/abs/2603.27301) |
| 2026 | — | [Low-light image super-resolution reconstruction algorithm based on enhanced feature maps](https://doi.org/10.1080/13682199.2026.2625613) | The Imaging Science Journal 2026 | Illumination correction and edge-preserving color reconstruction | — |
| 2026 | GTFMN | [GTFMN: Guided Texture and Feature Modulation Network for Low-Light Image Enhancement and Super-Resolution](https://doi.org/10.1109/ICASSP55912.2026.11464068) | ICASSP 2026 | Illumination-guided modulation of texture reconstruction | [Preprint](https://arxiv.org/abs/2601.19157) |
| 2025 | DARE | [Degradation-Aware One-Step Diffusion Model for Content-Sensitive Super-Resolution in the Dark](https://doi.org/10.1145/3746027.3755853) | ACM MM 2025 | One-step diffusion with degradation-aware LoRA and content priors | [Code](https://github.com/csmty/DARE) |
| 2025 | UltraIS | [A Dual-Stream-Modulated Learning Framework for Illuminating and Super-Resolving Ultra-Dark Images](https://doi.org/10.1109/TNNLS.2024.3409056) | IEEE TNNLS 2025 | Illumination-semantic dual modulation and resolution-sensitive merging | [Code](https://github.com/moriyaya/UltraIS) |
| 2025 | PEIE-Net | [Progressive Edge-Aware Interactive Network for Multi-Degraded Low-Light Image Enhancement](https://www.ejournal.org.cn/en/article/doi/10.12263/DZXB.20240375) | Acta Electronica Sinica 2025 | Edge-aware enhancement with joint low-light SR evaluation on RELLISUR | — |
| 2024 | LoLiSRFlow | [Joint Single Image Low-light Enhancement and Super-resolution via Cross-scale Transformer-based Conditional Flow](https://arxiv.org/abs/2402.18871) | arXiv 2024 | Conditional-flow modeling of one-to-many LLLR restoration | [Repository](https://github.com/Yueziyu/LoLiSRFlow) |
| 2024 | JSLNet | [Joint Image Super-resolution and Low-light Enhancement in the Dark](https://openaccess.thecvf.com/content/ACCV2024/html/Zhou_Joint_Image_Super-resolution_and_Low-light_Enhancement_in_the_Dark_ACCV_2024_paper.html) | ACCV 2024 | RAW/sRGB dual input and cross-frequency fusion | [Code & data](https://github.com/flyhu2/DarkSR) |
| 2024 | TriCo | [Enhancing Images with Coupled Low-Resolution and Ultra-Dark Degradations: A Tri-level Learning Framework](https://doi.org/10.1145/3664647.3681682) | ACM MM 2024 | Tri-level cooperative optimization, PGR training, and IHEM | [Code](https://github.com/moriyaya/TriCo) |
| 2024 | MSIRNet | [Learning Multi-Granularity Semantic Interactive Representation for Joint Low-Light Image Enhancement and Super-Resolution](https://doi.org/10.1016/j.inffus.2024.102467) | Information Fusion 2024 | Semantic and codebook priors for high-fidelity reconstruction | [Code](https://github.com/liushh39/MSIRNet) |
| 2024 | CollaBA | [Collaborative Brightening and Amplification of Low-Light Imagery via Bi-Level Adversarial Learning](https://www.sciencedirect.com/science/article/pii/S0031320324003091) | Pattern Recognition 2024 | Dual-path modulation with bi-level adversarial learning | [Code](https://github.com/moriyaya/CollaBA) |
| 2024 | BrZoNet | [Unveiling Details in the Dark: Simultaneous Brightening and Zooming for Low-Light Image Enhancement](https://doi.org/10.1609/aaai.v38i7.28515) | AAAI 2024 | Retinex-induced Siamese decoupling and illumination-aware interaction | [Code](https://github.com/Yueziyu/BrZoNet) |
| 2024 | SRRIIE | [Super-Resolving Real-world Image Illumination Enhancement: A New Dataset and a Conditional Diffusion Model](https://arxiv.org/abs/2410.12961) | arXiv 2024 | Real RAW benchmark and conditionally guided diffusion | [Code & data](https://github.com/Yaofang-Liu/Super-Resolving) |
| 2023 | JLSN | [Joint Low-light Enhancement and Super Resolution with Image Underexposure Level Guidance](https://proceedings.bmvc2023.org/46/) | BMVC 2023 | Underexposure estimation and multi-scale sampling for generalization | — |
| 2023 | RELIEF | [Joint Low-Light Image Enhancement and Super-Resolution with Transformers](https://vbn.aau.dk/files/751780650/relief_scia2023_camera_ready.pdf) | SCIA 2023 | Hierarchical Transformer with efficient cross-shaped attention | — |
| 2023 | — | [基于流模型的低照度超分辨率重建 (Flow-Based Low-Light Super-Resolution Reconstruction)](https://cjournal.hep.com.cn/1000-5846/CN/10.16197/j.cnki.lnunse.2023.03.009) | Journal of Liaoning University (Natural Sciences Edition) 2023 | Conditional normalizing flow for low-light LR to normally exposed HR reconstruction | — |
| 2022 | LSR | [LSR: Lightening Super-Resolution Deep Network for Low-Light Image Enhancement](https://doi.org/10.1016/j.neucom.2022.08.025) | Neurocomputing 2022 | Iterative back-projection for lightening and SR | — |

### 2. Burst, video, and event-assisted LLSR

| Year | Method | Paper | Venue | Input / output | Resources |
|---:|---|---|---|---|---|
| 2026 | RetinexEVSR | [Seeing the Unseen: Zooming in the Dark with Event Cameras](https://doi.org/10.1609/aaai.v40i7.37478) | AAAI 2026 | Low-light RGB video + events → HR video | [Code](https://github.com/DachunKai/RetinexEVSR) |
| 2026 | VSRELL | [VSRELL: A Simple Baseline for Video Super-Resolution and Enhancement in Low-Light Environment](https://openaccess.thecvf.com/content/CVPR2026/html/Hui_VSRELL_A_Simple_Baseline_for_Video_Super-Resolution_and_Enhancement_in_CVPR_2026_paper.html) | CVPR 2026 | LLLR video → well-illuminated HR video | [Announced](https://github.com/373hdj/VSRELL) |
| 2025 | BIRE / BIPNet | [Burst Image Restoration and Enhancement](https://doi.org/10.1109/TPAMI.2024.3356188) | IEEE TPAMI 2025 | Includes low-light burst SR protocol on SID-SR | [Code](https://github.com/akshaydudhane16/BIPNet) |
| 2023 | DP3DF | [Deep Parametric 3D Filters for Joint Video Denoising and Illumination Enhancement in Video Super Resolution](https://doi.org/10.1609/aaai.v37i3.25409) | AAAI 2023 | Noisy LLLR video → denoised, well-illuminated HR video | [Code](https://github.com/xiaogang00/DP3DF) |
| 2023 | DFEVSR | [Dual Feature Enhanced Video Super-Resolution Network Based on Low-Light Scenarios](https://doi.org/10.1016/j.image.2023.116984) | Signal Processing: Image Communication 2023 | Low-light industrial video → HR video | — |
| 2020 | RGB/NIR multi-frame SR | [Multi-Frame RGB/NIR Imaging for Low-Light Color Image Super-Resolution](https://doi.org/10.1109/TCI.2019.2948779) | IEEE TCI 2020 | NIR-flash-assisted RAW bursts → denoised, deblurred HR color image | — |

### 3. Low-light face super-resolution

| Year | Method | Paper | Venue | Key contribution | Resources |
|---:|---|---|---|---|---|
| 2026 | PASDiff | [PASDiff: Physics-Aware Semantic Guidance for Joint Real-World Low-Light Face Enhancement and Restoration](https://doi.org/10.1007/978-3-032-36987-1_7) | ECCV 2026 | Blind face restoration with low light and variable downsampling among the evaluated degradations | [Code & data](https://github.com/YlNi26/PASDiff) |
| 2026 | — | [Decoupled Feature Learning with Residual Spatial–Channel Attention for Low-Light Robust Face Super-Resolution](https://doi.org/10.1007/s40009-026-02380-8) | National Academy Science Letters 2026 | GAN with spatial and channel attention for low-light face SR | — |
| 2026 | DiffLLFace | [Learning Alternate Illumination-Diffusion Adaptation for Low-Light Face Super-Resolution and Beyond](https://doi.org/10.1109/TIP.2026.3671638) | IEEE TIP 2026 | Alternate illumination-diffusion adaptation with Fourier enhancement | [Code](https://github.com/KaishengPang/DiffLLFace) |
| 2025 | LFSRNet | [A deep learning network for joint low-light enhancement and face super-resolution](https://doi.org/10.11992/tis.202406029) | CAAI Transactions on Intelligent Systems 2025 | Feature-filtered upsampling and a masked loss for facial details | — |
| 2024 | IC-FSRDENet | [Low-Light Face Super-resolution via Illumination, Structure, and Texture Associated Representation](https://doi.org/10.1609/aaai.v38i6.28339) | AAAI 2024 | Mutual illumination/structure learning and diffusion detail enhancement | [Code](https://github.com/wcy-cs/IC-FSRDENet) |
| 2024 | Bi-factor DD | [Watch You Under Low-Resolution and Low-Illumination: Face Enhancement via Bi-Factor Degradation Decoupling](https://doi.org/10.1109/TCSVT.2023.3325357) | IEEE TCSVT 2024 | Separates illumination and resolution degradation factors | — |
| 2024 | LFRNet | [Low-Light Face Super-Resolution With Light Frequency Representation](https://doi.org/10.1109/AIPMV62663.2024.10692293) | AIPMV 2024 | Light-frequency representation for face detail recovery | — |

### 4. Specialized and adjacent work

| Year | Paper | Venue | Why it is separate | Resources |
|---:|---|---|---|---|
| 2026 | [Content Adaptive Hierarchical Parallel Feature Extraction Network for guided thermal image super resolution](https://doi.org/10.1016/j.infrared.2026.106913) | Infrared Physics & Technology 2026 | RGB-guided thermal SR evaluated on MFNet Night at ×8 | [Repository](https://github.com/hvxxeo927/CAHPFNet-ThermalSR) (README only) |
| 2026 | [Deep Learning for Low-Light Vision: An Efficient Infrared–Visible Fusion Approach](https://doi.org/10.3390/app16104737) | Applied Sciences 2026 | RGB-guided infrared SR evaluated on HDRT-Night at ×8; infrared–visible fusion uses a separate output head | — |
| 2026 | [Dual-Camera Multi-Reference Smartphone Super-Resolution](https://doi.org/10.1145/3829340.3842303) | SIGGRAPH Asia 2026 | Smartphone reference SR includes real low-light examples and retains the anchor exposure | [Project](https://dual-camera-multi-ref-sr.github.io/) |
| 2026 | [Lightweight Super-Resolution Network for UAV Oblique Photography with Integrated Low-Light Enhancement](https://doi.org/10.1109/ICIA69307.2026.11780102) | IEEE ICIA 2026 | Application-specific super-resolution for UAV oblique photography | — |
| 2026 | [Unfolding Degradation-Aware Transformer for Low-Light Hyperspectral Image Super-Resolution](https://doi.org/10.1109/TCI.2026.3677782) | IEEE TCI 2026 | Hyperspectral–multispectral fusion under low illumination | — |
| 2026 | [GenMFSR: Generative Multi-Frame Image Restoration and Super-Resolution](https://openaccess.thecvf.com/content/CVPR2026W/NTIRE/html/Weligampola_GenMFSR_Generative_Multi-Frame_Image_Restoration_and_Super-Resolution_CVPRW_2026_paper.html) | CVPRW 2026 (NTIRE) | Joint RAW burst denoising, demosaicing, and SR on data that include low-light scenes | [Preprint](https://arxiv.org/abs/2603.19187) |
| 2026 | [Physics-driven cascaded low-light full-color imaging under extreme light conditions](https://doi.org/10.1016/j.optlaseng.2025.109556) | Optics and Lasers in Engineering 2026 | Custom low-light camera with point-spread-function-guided SR | — |
| 2025 | [ESR-LEFuse: Hybrid Infrared and Visible Image Fusion and Super Resolution for Low-Light Imaging](https://doi.org/10.1109/ICSPS66615.2025.11347923) | IEEE ICSPS 2025 | Joint infrared–visible fusion and ×4 SR for nighttime imaging | — |
| 2024 | [Scene recovery: Combining visual enhancement and resolution improvement](https://doi.org/10.1016/j.patcog.2024.110529) | Pattern Recognition 2024 | Variational visibility enhancement and SR evaluated across several degradations, including low illumination | — |
| 2022 | [High Dynamic Range and Super-Resolution from Raw Image Bursts](https://doi.org/10.1145/3528223.3530180) | ACM TOG / SIGGRAPH 2022 | Joint HDR and ×4 SR from exposure-bracketed RAW bursts, including handheld night captures | [Project](https://teboli.github.io/hdr_sr_raw_burst/) |
| 2022 | [JSENet: A Deep Convolutional Neural Network for Joint Image Super-Resolution and Enhancement](https://doi.org/10.1016/j.neucom.2021.12.071) | Neurocomputing 2022 | General color/contrast enhancement plus SR; not exclusively low-light | — |
| 2021 | [Low-Light-Level Image Super-Resolution Reconstruction Based on a Multi-Scale Features Extraction Network](https://doi.org/10.3390/photonics8080321) | Photonics 2021 | Low-light-level detector and grayscale/colorization setting | — |

## Datasets and benchmarks

| Dataset | Year | Modality | Ground truth / protocol | Best starting point |
|---|---:|---|---|---|
| **RELLISUR** | 2021 | Real-captured sRGB | LLLR images paired with normal-light HR; multiple resolutions and darkness levels | [Paper](https://neurips.cc/virtual/2021/29875) · [Homepage](https://vap.aau.dk/rellisur/) · [Download](https://doi.org/10.5281/zenodo.5234969) |
| **LOL-SR** | 2022 | Synthetic sRGB | LOL images downsampled for joint LLSR | Introduced with [LSR](https://doi.org/10.1016/j.neucom.2022.08.025) |
| **DFSR-LLE** | 2024 | Synthetic sRGB | 7,100 LLLR/NLHR pairs modeling coupled degradation | [LoLiSRFlow](https://arxiv.org/abs/2402.18871) |
| **DarkSR** | 2024 | RAW + sRGB | LR low-light RAW/sRGB with normal-light HR sRGB | [Paper](https://openaccess.thecvf.com/content/ACCV2024/html/Zhou_Joint_Image_Super-resolution_and_Low-light_Enhancement_in_the_Dark_ACCV_2024_paper.html) · [Code & data](https://github.com/flyhu2/DarkSR) |
| **SRRIIE** | 2024 | Real RAW | 4,800 paired images across −6 to 0 EV and ISO 50–12,800 | [Paper](https://arxiv.org/abs/2410.12961) · [Repository](https://github.com/Yaofang-Liu/Super-Resolving) |
| **SID-SR** | 2025 | RAW burst | Burst ×4 low-light SR protocol derived from SID | Described in [BIRE](https://doi.org/10.1109/TPAMI.2024.3356188) |
| **SDSD / SDE / RELED** | 2026 | RGB + events | Low-light video/event protocols used by RetinexEVSR | [RetinexEVSR resources](https://github.com/DachunKai/RetinexEVSR) |

### Evaluation notes

- Report whether degradation is **real-captured** or **synthetically composed**; these settings should not be mixed without explanation.
- State the scale factor, color space (RAW/sRGB), darkness/exposure protocol, crop/alignment policy, and test split.
- Report fidelity and perceptual metrics together where possible. PSNR/SSIM alone do not fully describe illumination naturalness or hallucinated texture.
- Reproducibility depends on external checkpoints, exact ISP/preprocessing, and data licenses; a public repository does not automatically imply a fully reproducible release.

## Reviews and companion collections

- [Low-Light Image Super-Resolution Using GANs: A Comprehensive Comparative Review](https://doi.org/10.52783/jisem.v10i49s.10024) — focused review (2025).
- [Awesome Super-Resolution](https://github.com/ChaofWang/Awesome-Super-Resolution) — broader SR literature.
- [Awesome Low-Light Image Enhancement](https://github.com/zhihongz/awesome-low-light-image-enhancement) — LLIE methods, datasets, and metrics.
- [Awesome Burst Image Restoration](https://github.com/qulishen/Awesome-Burst-Image-Restoration) — multi-frame restoration.
- [Awesome Diffusion Models in Low-Level Vision](https://github.com/ChunmingHe/awesome-diffusion-models-in-low-level-vision) — diffusion-based restoration.

## Contribute and maintain

This is a deliberately maintained list—not a claims leaderboard. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before proposing an entry. The repository uses an [evidence-based maintenance protocol](MAINTENANCE.md), a weekly external-link check, and a public [changelog](CHANGELOG.md).

If this map is useful, a star and a carefully sourced correction are both meaningful contributions.

## License

The bibliography and original repository text are released under [CC0 1.0](LICENSE). Linked papers, code, datasets, and images retain their own licenses and copyrights.
