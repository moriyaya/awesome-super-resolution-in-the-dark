<div align="center">

<a name="awesome-super-resolution-in-the-dark"></a>

# Awesome Low-Light Image Super-Resolution

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Papers](https://img.shields.io/badge/Papers-70-287D83?style=flat-square&labelColor=243B53)](#papers-by-setting)
[![Datasets and protocols](https://img.shields.io/badge/Datasets-8-287D83?style=flat-square&labelColor=243B53)](#datasets-and-benchmarks)

Papers, code and datasets for recovering fine detail from dark, low-resolution images and video.

<p><img src="assets/low-light-sr.svg" width="100%" alt="Shanghai at night: an enlarged 120 × 80 thumbnail on the left and a 960 × 640 reference of the same photograph on the right."></p>

**[Single&nbsp;image](#single-image)** &ensp; **[Burst,&nbsp;video&nbsp;&amp;&nbsp;events](#burst-video-and-events)** &ensp; **[Faces](#faces)** &ensp; **[Specialized](#specialized-imaging)** &ensp; **[Datasets](#datasets-and-benchmarks)** &ensp; **[Methods](#research-map)**

</div>

<a name="at-a-glance"></a>

## Papers by setting

Last search: [1 Jan 2027](CHANGELOG.md) · **2 papers in 2027 issues** · **26 papers from 2026**

<details>
<summary>How to read the tables</summary>

Papers are sorted by publication year, newest first. An online-first article may already have a later issue year.

- **Code** links to an implementation released by the authors. **Repository** means an author repository exists but the implementation is incomplete.
- **Announced** means the authors plan to release code. **On request** means they ask readers to contact them.
- **Preprint** and **Project** link to papers and project pages, not necessarily code. **—** means no official resource was found beyond the paper.

</details>

<a name="1-single-image-natural-scene-llsr"></a>

### Single image

For a first look, compare [DeLang-SR](https://arxiv.org/abs/2611.10485), [UltraIS](https://doi.org/10.1109/TNNLS.2024.3409056), [BrZoNet](https://doi.org/10.1609/aaai.v38i7.28515) and [TriCo](https://doi.org/10.1145/3664647.3681682).

| Year | Paper and approach | Links |
|:---:|:---|:---|
| 2027 | [Bridging the semantic gap in extreme degradation: A cognition-vision synergistic fusion framework for coupled low-light super-resolution](https://doi.org/10.1016/j.inffus.2026.104623)<br>**Information Fusion** (online 2026) · `Cognition–Vision Fusion` · EEG-guided diffusion with image-only inference | — |
| 2026 | [Decoupling Direction and Magnitude: Language-Steered Flow Matching for Super-Resolution in the Dark](https://arxiv.org/abs/2611.10485)<br>**[NeurIPS (poster)](https://neurips.cc/virtual/2026/loc/sydney/poster/149168)** · `DeLang-SR` · Language-guided one-step flow matching | [Code & weights](https://github.com/moriyaya/DeLang-SR) |
| 2026 | [RASR: Retinex-Guided Adaptive One-Step Diffusion for Low-Light Image Super-Resolution](https://doi.org/10.3390/s26185811)<br>**Sensors** · `RASR` · Retinex decomposition and a per-image diffusion timestep | On request |
| 2026 | [Integrating Perceptual Cues with Mixture-of-Experts for Low-Light Image Restoration](https://doi.org/10.1016/j.neunet.2026.108915)<br>**Neural Networks** · `IPCMoE` · Perceptual routing for joint enhancement and SR | — |
| 2026 | [SNOC: Subtle Nested Objective Configuration for Joint Ultra-Low-Light Enhancement and Super-Resolution](https://doi.org/10.1145/3805622.3810773)<br>**ACM ICMR** · `SNOC` · Nested optimization selects objectives for ultra-dark inputs | — |
| 2026 | [Illumination-Adaptive Super-Resolution Enhancement for Low-Light Images Based on Vision Transformers and Human Visual Contrast Sensitivity Modeling](https://doi.org/10.64972/jaat.2026v4.292p26:346-356)<br>**Journal of Applied Automation Technologies** · Vision Transformer with a contrast-sensitivity loss | — |
| 2026 | [Cognition-Enhanced One-Step Diffusion Model for Degradation-Aware Super-Resolution in the Dark](https://doi.org/10.1109/ICASSP55912.2026.11463796)<br>**ICASSP** · Cognition-guided one-step diffusion for dark scenes | — |
| 2026 | [Dual-Path Learning based on Frequency Structural Decoupling and Regional-Aware Fusion for Low-Light Image Super-Resolution](https://doi.org/10.1109/ICME66108.2026.11791900)<br>**ICME** · `DTP` · Separate luminance and texture paths with frequency decoupling | [Code](https://github.com/Ji-XuanHe/DTP-ICME2026)<br>[Preprint](https://arxiv.org/abs/2603.27301) |
| 2026 | [Low-light image super-resolution reconstruction algorithm based on enhanced feature maps](https://doi.org/10.1080/13682199.2026.2625613)<br>**The Imaging Science Journal** · Illumination correction and edge-preserving color reconstruction | — |
| 2026 | [GTFMN: Guided Texture and Feature Modulation Network for Low-Light Image Enhancement and Super-Resolution](https://doi.org/10.1109/ICASSP55912.2026.11464068)<br>**ICASSP** · `GTFMN` · Illumination cues guide texture reconstruction | [Preprint](https://arxiv.org/abs/2601.19157) |
| 2025 | [Degradation-Aware One-Step Diffusion Model for Content-Sensitive Super-Resolution in the Dark](https://doi.org/10.1145/3746027.3755853)<br>**ACM MM** · `DARE` · One-step diffusion with degradation-aware LoRA and content priors | [Code](https://github.com/csmty/DARE) |
| 2025 | [A Dual-Stream-Modulated Learning Framework for Illuminating and Super-Resolving Ultra-Dark Images](https://doi.org/10.1109/TNNLS.2024.3409056)<br>**IEEE TNNLS** · `UltraIS` · Dual streams for illumination, semantics and spatial detail | [Code](https://github.com/moriyaya/UltraIS) |
| 2025 | [Progressive Edge-Aware Interactive Network for Multi-Degraded Low-Light Image Enhancement](https://www.ejournal.org.cn/en/article/doi/10.12263/DZXB.20240375)<br>**Acta Electronica Sinica** · `PEIE-Net` · Edge-aware restoration evaluated on RELLISUR | — |
| 2025 | [Super-Resolution Enhancement of Low-Light Photography Using Generative Adversarial Networks](https://doi.org/10.1109/ETNCC66224.2025.11299780)<br>**IEEE ETNCC** · Adversarial training on low-light photographs paired with high-resolution references | — |
| 2025 | [Exploring Scalable Unified Modeling for General Low-Level Vision](https://arxiv.org/abs/2507.14801)<br>**arXiv** · `GenLV` · Visual prompting for real low-light SR on RELLISUR (Table VI, task 45) | [Code](https://github.com/chxy95/GenLV/tree/main/extended_version)<br>[Weights](https://huggingface.co/Kaiwen-Zhu/GenLV/tree/main/GenLV-101/ckpt) |
| 2024 | [LoLiSRFlow: Joint Single Image Low-light Enhancement and Super-resolution via Cross-scale Transformer-based Conditional Flow](https://arxiv.org/abs/2402.18871)<br>**arXiv** · `LoLiSRFlow` · Conditional flow models multiple plausible reconstructions | [Repository](https://github.com/Yueziyu/LoLiSRFlow) |
| 2024 | [Joint Image Super-resolution and Low-light Enhancement in the Dark](https://openaccess.thecvf.com/content/ACCV2024/html/Zhou_Joint_Image_Super-resolution_and_Low-light_Enhancement_in_the_Dark_ACCV_2024_paper.html)<br>**ACCV** · `JSLNet` · Cross-frequency fusion of paired RAW and sRGB inputs | [Code & data](https://github.com/flyhu2/DarkSR) |
| 2024 | [Enhancing Images with Coupled Low-Resolution and Ultra-Dark Degradations: A Tri-level Learning Framework](https://doi.org/10.1145/3664647.3681682)<br>**ACM MM** · `TriCo` · Tri-level cooperative optimization, PGR training and IHEM | [Code](https://github.com/moriyaya/TriCo) |
| 2024 | [Learning Multi-Granularity Semantic Interactive Representation for Joint Low-Light Image Enhancement and Super-Resolution](https://doi.org/10.1016/j.inffus.2024.102467)<br>**Information Fusion** · `MSIRNet` · Semantic features and codebook priors for fine detail | [Code](https://github.com/liushh39/MSIRNet) |
| 2024 | [Semantic-Aware Guided Low-Light Image Super-Resolution](https://doi.org/10.1109/ACCESS.2024.3403096)<br>**IEEE Access** · `SAGSR` · Semantic guidance with self-calibrated illumination adjustment | — |
| 2024 | [Collaborative Brightening and Amplification of Low-Light Imagery via Bi-Level Adversarial Learning](https://www.sciencedirect.com/science/article/pii/S0031320324003091)<br>**Pattern Recognition** · `CollaBA` · Parallel paths for brightening and upscaling | [Code](https://github.com/moriyaya/CollaBA) |
| 2024 | [Unveiling Details in the Dark: Simultaneous Brightening and Zooming for Low-Light Image Enhancement](https://doi.org/10.1609/aaai.v38i7.28515)<br>**AAAI** · `BrZoNet` · Retinex decomposition with interacting Siamese branches | [Code](https://github.com/Yueziyu/BrZoNet) |
| 2024 | [Super-Resolving Real-world Image Illumination Enhancement: A New Dataset and a Conditional Diffusion Model](https://arxiv.org/abs/2410.12961)<br>**arXiv** · `SRRIIE` · Real RAW benchmark and conditional diffusion | [Announced](https://github.com/Yaofang-Liu/Super-Resolving) |
| 2024 | [Multiscale network combined with multiloss optimization for low-light image super-resolution reconstruction](https://doi.org/10.1117/12.3048271)<br>**ICCVDM** · Multiscale feature fusion with perceptual and edge losses | — |
| 2023 | [Bridge the Vision Gap From Field to Command: A Deep Learning Network Enhancing Illumination and Details](https://doi.org/10.1109/BMSB58369.2023.10211304)<br>**IEEE BMSB** · `NEID` · Two branches combine light enhancement and detail recovery for ×2 SR | [Preprint](https://arxiv.org/abs/2101.08039) |
| 2023 | [Joint Low-light Enhancement and Super Resolution with Image Underexposure Level Guidance](https://proceedings.bmvc2023.org/46/)<br>**BMVC** · `JLSN` · Underexposure estimates guide multi-scale sampling | — |
| 2023 | [Joint Low-Light Image Enhancement and Super-Resolution with Transformers](https://vbn.aau.dk/files/751780650/relief_scia2023_camera_ready.pdf)<br>**SCIA** · `RELIEF` · Hierarchical Transformer with cross-shaped attention | — |
| 2023 | [基于流模型的低照度超分辨率重建 (Flow-Based Low-Light Super-Resolution Reconstruction)](https://cjournal.hep.com.cn/1000-5846/CN/10.16197/j.cnki.lnunse.2023.03.009)<br>**Journal of Liaoning University (Natural Sciences Edition)** · Conditional normalizing flow from low-light LR to normal-light HR | — |
| 2022 | [LSR: Lightening Super-Resolution Deep Network for Low-Light Image Enhancement](https://doi.org/10.1016/j.neucom.2022.07.058)<br>**Neurocomputing** · `LSR` · Iterative back-projection for brightening and SR | — |
| 2022 | [颜色恢复和边缘保持的低照度图像超分辨率重建方法 (Super resolution of low illumination image based on color restoration and edge preserving)](https://www.arocmag.cn/abs/2021.08.0336)<br>**Application Research of Computers** · Anchored neighborhood regression with color restoration and edge-preserving illumination correction | — |

[↑ Back to top](#awesome-low-light-image-super-resolution)

<a name="2-burst-video-and-event-assisted-llsr"></a>

### Burst, video and events

Burst methods combine multiple frames into one image. Video methods restore a sequence, sometimes with a synchronized event stream.

| Year | Paper and approach | Links |
|:---:|:---|:---|
| 2026 | [Unified Progressive Framework for Low-Light Video Restoration and Super-Resolution](https://doi.org/10.1109/GCCE70022.2026.11819878)<br>**IEEE GCCE** · Progressive restoration and super-resolution of low-light video | — |
| 2026 | [Seeing the Unseen: Zooming in the Dark with Event Cameras](https://doi.org/10.1609/aaai.v40i7.37478)<br>**AAAI** · `RetinexEVSR` · Low-light RGB video and events → high-resolution video | [Code](https://github.com/DachunKai/RetinexEVSR) |
| 2026 | [VSRELL: A Simple Baseline for Video Super-Resolution and Enhancement in Low-Light Environment](https://openaccess.thecvf.com/content/CVPR2026/html/Hui_VSRELL_A_Simple_Baseline_for_Video_Super-Resolution_and_Enhancement_in_CVPR_2026_paper.html)<br>**[CVPR](https://doi.org/10.1109/CVPR54509.2026.01526)** · `VSRELL` · Dark, low-resolution video → well-lit, high-resolution video | [Announced](https://github.com/373hdj/VSRELL) |
| 2025 | [Burst Image Restoration and Enhancement](https://doi.org/10.1109/TPAMI.2024.3356188)<br>**IEEE TPAMI** · `BIRE / BIPNet` · Low-light RAW burst SR evaluated on SID-SR | [Code](https://github.com/akshaydudhane16/BIPNet) |
| 2023 | [Deep Parametric 3D Filters for Joint Video Denoising and Illumination Enhancement in Video Super Resolution](https://doi.org/10.1609/aaai.v37i3.25409)<br>**AAAI** · `DP3DF` · Joint video denoising, illumination enhancement and upscaling | [Code](https://github.com/xiaogang00/DP3DF) |
| 2023 | [Dual Feature Enhanced Video Super-Resolution Network Based on Low-Light Scenarios](https://doi.org/10.1016/j.image.2023.116984)<br>**Signal Processing: Image Communication** · `DFEVSR` · Super-resolution for low-light industrial video | — |
| 2020 | [Multi-Frame RGB/NIR Imaging for Low-Light Color Image Super-Resolution](https://doi.org/10.1109/TCI.2019.2948779)<br>**IEEE TCI** · `RGB/NIR multi-frame SR` · NIR-assisted RAW bursts → denoised, deblurred color image | — |
| 2018 | [Low-Light Color Image Super-Resolution Using RGB/NIR Sensor](https://doi.org/10.1109/ICIP.2018.8451274)<br>**IEEE ICIP** · NIR flash guides multi-frame color SR from a single RGB/NIR sensor | — |

[↑ Back to top](#awesome-low-light-image-super-resolution)

<a name="3-low-light-face-super-resolution"></a>

### Faces

These methods use facial structure, texture or identity cues to recover detail under poor lighting.

| Year | Paper and approach | Links |
|:---:|:---|:---|
| 2026 | [PASDiff: Physics-Aware Semantic Guidance for Joint Real-World Low-Light Face Enhancement and Restoration](https://doi.org/10.1007/978-3-032-36987-1_7)<br>**ECCV** · `PASDiff` · Blind restoration under low light and variable downsampling | [Code & data](https://github.com/YlNi26/PASDiff) |
| 2026 | [Decoupled Feature Learning with Residual Spatial–Channel Attention for Low-Light Robust Face Super-Resolution](https://doi.org/10.1007/s40009-026-02380-8)<br>**National Academy Science Letters** · GAN with spatial and channel attention for face SR | — |
| 2026 | [DiffLLFace: Learning Alternate Illumination-Diffusion Adaptation for Low-Light Face Super-Resolution and Beyond](https://doi.org/10.1109/TIP.2026.3671638)<br>**IEEE TIP** · `DiffLLFace` · Fourier enhancement with alternating illumination and diffusion steps | [Code](https://github.com/KaishengPang/DiffLLFace) |
| 2025 | [A deep learning network for joint low-light enhancement and face super-resolution](https://doi.org/10.11992/tis.202406029)<br>**CAAI Transactions on Intelligent Systems** · `LFSRNet` · Feature-filtered upsampling and a masked loss for facial detail | — |
| 2024 | [Low-Light Face Super-resolution via Illumination, Structure, and Texture Associated Representation](https://doi.org/10.1609/aaai.v38i6.28339)<br>**AAAI** · `IC-FSRDENet` · Joint illumination and structure learning with diffusion-based detail recovery | [Code](https://github.com/wcy-cs/IC-FSRDENet) |
| 2024 | [Watch You Under Low-Resolution and Low-Illumination: Face Enhancement via Bi-Factor Degradation Decoupling](https://doi.org/10.1109/TCSVT.2023.3325357)<br>**IEEE TCSVT** · `Bi-factor DD` · Separates the effects of low light and low resolution | — |
| 2024 | [LFRNet: Low-Light Face Super-Resolution With Light Frequency Representation](https://doi.org/10.1109/AIPMV62663.2024.10692293)<br>**AIPMV** · `LFRNet` · Light-frequency features for facial detail | — |
| 2023 | [Low-Light Robust Face Image Super-Resolution via Neuro-Fuzzy Inferencing-Based Locality Constrained Representation](https://doi.org/10.1109/TIM.2023.3280537)<br>**IEEE TIM** · `NFILcR` · A neuro-fuzzy lighting estimate guides local face reconstruction | — |
| 2023 | [Low-light robust face super resolution via morphological transformation based locality-constrained representation](https://doi.org/10.1016/j.compeleceng.2023.108612)<br>**Computers and Electrical Engineering** · `MTLcR` · Morphological transforms guide patch-based face SR | — |
| 2022 | [Deep Illumination-Enhanced Face Super-Resolution Network for Low-Light Images](https://doi.org/10.1145/3495258)<br>**ACM TOMM** · `IEFSR` · Progressive ×8 reconstruction of low-light 32 × 32 faces | [Code](https://github.com/mhu1515/IEFSR)<br>Missing `gen.pth` |

[↑ Back to top](#awesome-low-light-image-super-resolution)

<a name="4-specialized-and-adjacent-work"></a>

### Specialized imaging

These papers use different sensors, outputs or evaluation protocols. Their results are not directly comparable with single-image low-light SR.

| Year | Paper and approach | Links |
|:---:|:---|:---|
| 2027 | [Dual-sparse joint restoration transformer for nighttime tugboat imagery](https://doi.org/10.1016/j.oceaneng.2026.129881)<br>**Ocean Engineering** (online 2026) · `DSJRFormer` · Joint brightening and ×2/×4 SR on RELLISUR and nighttime tugboat imagery | — |
| 2026 | [Beyond the Cover: Motion Alignment Meets Reference-Guided Refinement for Live Photo Enhancement](https://arxiv.org/abs/2612.35101)<br>**arXiv** · `LiveMoRe` · Reference-guided ×2 SR of the center frame in a nine-frame clip, including nighttime scenes | [Code & data](https://github.com/huzit123/LiveMoRe) |
| 2026 | [Enhancement of Measurement Distance in Vision Sensor-Based System Using Super-Resolution for Dynamic Response Measurement Under Low-Illumination Conditions](https://doi.org/10.3390/s26216944)<br>**Sensors** · ×4 RealSR for structural displacement tracking at 120 lux | — |
| 2026 | [Enhancing object detection accuracy in visually challenging scenarios using super-resolution](https://doi.org/10.1016/j.jocs.2026.102848)<br>**Journal of Computational Science** · SR before object detection on ExDark images downsampled by a factor of four | — |
| 2026 | [Content Adaptive Hierarchical Parallel Feature Extraction Network for guided thermal image super resolution](https://doi.org/10.1016/j.infrared.2026.106913)<br>**Infrared Physics & Technology** · RGB-guided ×8 thermal SR on MFNet Night | [Repository](https://github.com/hvxxeo927/CAHPFNet-ThermalSR)<br>README only |
| 2026 | [Deep Learning for Low-Light Vision: An Efficient Infrared–Visible Fusion Approach](https://doi.org/10.3390/app16104737)<br>**Applied Sciences** · RGB-guided ×8 infrared SR on HDRT-Night, with a separate fusion head | — |
| 2026 | [Dual-Camera Multi-Reference Smartphone Super-Resolution](https://doi.org/10.1145/3829340.3842303)<br>**SIGGRAPH Asia** · Real low-light examples with the anchor camera’s exposure preserved | [Project](https://dual-camera-multi-ref-sr.github.io/) |
| 2026 | [Lightweight Super-Resolution Network for UAV Oblique Photography with Integrated Low-Light Enhancement](https://doi.org/10.1109/ICIA69307.2026.11780102)<br>**IEEE ICIA** · Joint enhancement and SR for oblique UAV photography | — |
| 2026 | [Unfolding Degradation-Aware Transformer for Low-Light Hyperspectral Image Super-Resolution](https://doi.org/10.1109/TCI.2026.3677782)<br>**IEEE TCI** · Hyperspectral and multispectral fusion under low illumination | — |
| 2026 | [GenMFSR: Generative Multi-Frame Image Restoration and Super-Resolution](https://openaccess.thecvf.com/content/CVPR2026W/NTIRE/html/Weligampola_GenMFSR_Generative_Multi-Frame_Image_Restoration_and_Super-Resolution_CVPRW_2026_paper.html)<br>**CVPRW (NTIRE)** · Joint RAW burst denoising, demosaicing and SR, including low-light scenes | [Preprint](https://arxiv.org/abs/2603.19187) |
| 2026 | [Physics-driven cascaded low-light full-color imaging under extreme light conditions](https://doi.org/10.1016/j.optlaseng.2025.109556)<br>**Optics and Lasers in Engineering** · Custom camera with point-spread-function-guided SR | — |
| 2026 | [Learning a joint mutual-guidance enhancement network for degraded low-light color image and low-resolution depth map](https://doi.org/10.1016/j.engappai.2025.113212)<br>**Engineering Applications of Artificial Intelligence** · `JMENet` · Joint low-light RGB enhancement and depth map SR (×4, ×8, ×16) | [Code](https://github.com/mdcnn/JMENet) |
| 2025 | [ESR-LEFuse: Hybrid Infrared and Visible Image Fusion and Super Resolution for Low-Light Imaging](https://doi.org/10.1109/ICSPS66615.2025.11347923)<br>**IEEE ICSPS** · Joint infrared–visible fusion and ×4 SR for nighttime imaging | — |
| 2024 | [Scene recovery: Combining visual enhancement and resolution improvement](https://doi.org/10.1016/j.patcog.2024.110529)<br>**Pattern Recognition** · Variational restoration across degradations including low illumination | — |
| 2024 | [Super-resolution reconstruction for low-light imaging using intensified CMOS camera: SNR analysis and algorithm improvement](https://doi.org/10.1117/12.3037336)<br>**SPIE Optoelectronic Imaging and Multimedia Technology XI** · Spectral SNR analysis and iterative back-projection for intensified CMOS images | — |
| 2023 | [Super-resolution reconstruction for extremely low-light imaging by using intensified CCD or CMOS camera](https://doi.org/10.1117/12.2641587)<br>**SPIE Optoelectronic Imaging and Multimedia Technology IX** · Subpixel fusion of moonlit frames from intensified CCD or CMOS cameras | — |
| 2022 | [High Dynamic Range and Super-Resolution from Raw Image Bursts](https://doi.org/10.1145/3528223.3530180)<br>**ACM TOG / SIGGRAPH** · Joint HDR and ×4 SR on bracketed RAW bursts, including night scenes | [Project](https://teboli.github.io/hdr_sr_raw_burst/) |
| 2022 | [JSENet: A Deep Convolutional Neural Network for Joint Image Super-Resolution and Enhancement](https://doi.org/10.1016/j.neucom.2021.12.071)<br>**Neurocomputing** · General contrast and color enhancement with SR, not specific to low light | — |
| 2021 | [Low-Light-Level Image Super-Resolution Reconstruction Based on a Multi-Scale Features Extraction Network](https://doi.org/10.3390/photonics8080321)<br>**Photonics** · Low-light detector with grayscale reconstruction and colorization | — |
| 2021 | [Super resolution reconstruction of low light level image based on the feature extraction convolution neural network](https://doi.org/10.1117/12.2586449)<br>**SPIE Computational Imaging VI** · Visible-light features guide SR of nighttime low-light detector images | — |
| 2021 | [Super-resolution of wide-field infrared and low light level images using convolutional networks](https://doi.org/10.1117/12.2606565)<br>**AOPC** · SRCNN training data comparison on wide-field infrared and low-light images | — |
| 2018 | [Low-light-level image super-resolution reconstruction based on iterative projection photon localization algorithm](https://doi.org/10.1117/1.JEI.27.1.013026)<br>**Journal of Electronic Imaging** · Iterative photon localization for intensified CCD images | — |

[↑ Back to top](#awesome-low-light-image-super-resolution)

## Datasets and benchmarks

| Dataset | Capture and protocol | Links |
|:---|:---|:---|
| **RELLISUR**<br>2021 | Real sRGB pairs at several scales and darkness levels | [Paper](https://neurips.cc/virtual/2021/29875)<br>[Site](https://vap.aau.dk/rellisur/)<br>[Download](https://doi.org/10.5281/zenodo.5234969) |
| **LOL-SR**<br>2022 | Synthetic low-resolution inputs from resized LOL images | [LSR](https://doi.org/10.1016/j.neucom.2022.07.058) |
| **DFSR-LLE**<br>2024 | 7,100 synthetic sRGB pairs with low light and reduced resolution | [LoLiSRFlow](https://arxiv.org/abs/2402.18871) |
| **DarkSR**<br>2024 | Low-light RAW and sRGB paired with normal-light HR sRGB | [Paper](https://openaccess.thecvf.com/content/ACCV2024/html/Zhou_Joint_Image_Super-resolution_and_Low-light_Enhancement_in_the_Dark_ACCV_2024_paper.html)<br>[Code & data](https://github.com/flyhu2/DarkSR) |
| **SRRIIE**<br>2024 | 4,800 real RAW pairs, −6 to 0 EV and ISO 50–12,800 | [Paper](https://arxiv.org/abs/2410.12961)<br>[Announced](https://github.com/Yaofang-Liu/Super-Resolving) |
| **SID-SR**<br>2025 | ×4 low-light RAW burst protocol derived from SID | [BIRE](https://doi.org/10.1109/TPAMI.2024.3356188) |
| **SDSD / SDE / RELED**<br>2026 | Low-light RGB video and event protocols | [RetinexEVSR](https://github.com/DachunKai/RetinexEVSR) |
| **LiveSpectrum-1.6K**<br>2026 | 1,605 smartphone Live Photos across day and night scenes; 1,284 training and 321 test samples | [Paper](https://arxiv.org/abs/2612.35101)<br>[Dataset](https://github.com/huzit123/LiveMoRe#dataset) |

<a name="evaluation-notes"></a>

<details>
<summary>Comparing results across datasets</summary>

- Separate real captures from synthetic degradations. Match the scale, exposure, color space, alignment, crop and test split.
- Report perceptual quality alongside PSNR and SSIM. Look for unnatural lighting and invented textures.
- Check the preprocessing and image signal processor (ISP), model weights and data license before attempting to reproduce a result.

</details>

[↑ Back to top](#awesome-low-light-image-super-resolution)

## Research map

Which cues help recover detail when both light and resolution are limited?

| Approach | Guiding information and examples |
|:---|:---|
| **Joint reconstruction** | A single model learns to brighten and upscale<br>`LSR` `RELIEF` `JLSN` |
| **Illumination and reflectance** | Separate estimates of lighting and scene detail<br>`BrZoNet` `UltraIS` |
| **Learned priors** | Semantic features, codebooks or frequency structure<br>`TriCo` `MSIRNet` `DTP` |
| **Generative models** | Conditional flows, diffusion or flow matching<br>`LoLiSRFlow` `DARE` `RASR` `DeLang-SR` |
| **Sensor-aware fusion** | RAW measurements and processed color information<br>`JSLNet` |
| **Temporal and event cues** | Nearby frames or asynchronous brightness changes<br>`DFEVSR` `VSRELL` `RetinexEVSR` |
| **Facial priors** | Facial structure, identity and texture<br>`IC-FSRDENet` `DiffLLFace` |

<a name="scope-and-editorial-policy"></a>

<details>
<summary>Scope and inclusion criteria</summary>

The core task is to recover a well-lit, high-resolution image or video from a dark, low-resolution observation (LLLR → NLHR or WIHR). The collection covers real and synthetic data, sRGB and RAW inputs, bursts, videos and event cameras.

Face restoration and specialized imaging have separate sections because they rely on different priors and evaluation protocols. We include general enhancement, ordinary SR or cascaded methods only when they directly inform the joint task or provide a relevant benchmark.

</details>

## Reviews and companion collections

[Low-Light Image Super-Resolution Using GANs: A Comprehensive Comparative Review](https://doi.org/10.52783/jisem.v10i49s.10024) (2025)

[Super-resolution](https://github.com/ChaofWang/Awesome-Super-Resolution) · [Low-light enhancement](https://github.com/zhihongz/awesome-low-light-image-enhancement) · [Burst restoration](https://github.com/qulishen/Awesome-Burst-Image-Restoration) · [Diffusion for low-level vision](https://github.com/ChunmingHe/awesome-diffusion-models-in-low-level-vision)

## Contribute and maintain

To suggest a paper or correct an entry, include a publication link and any official resources. See the [contribution guide](CONTRIBUTING.md) and [verification policy](MAINTENANCE.md).

[Changelog](CHANGELOG.md) · [Original layout: Awesome Super-Resolution in the Dark](https://github.com/moriyaya/awesome-super-resolution-in-the-dark/blob/cd44ed28e702405c14193d8839bf4dfd3c2a91fd/README.md) · [↑ Back to top](#awesome-low-light-image-super-resolution)

## License

The bibliography and original text are released under [CC0 1.0](LICENSE). Linked papers, code, datasets and images retain their own licenses and copyrights.

The header shows [Shanghai at night](https://images.unsplash.com/photo-1790026988620-47dab6c4ef64?w=960&fm=jpg&q=88) by Jakub Tomasik (Unsplash License, photo `i0ikEhrUgh0`). Both panels show the same photograph at different resolutions, not model outputs.
