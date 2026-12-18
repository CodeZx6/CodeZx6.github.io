# Reliability-weighted multimodal fusion (可靠性加权多模态融合)

Canonical page: https://codezx6.github.io/concepts/reliability-weighted-multimodal-fusion.html

Also called: reliability-guided fusion; reliability-aware sensor fusion; adaptive modality weighting; robust fusion with missing modalities; 多模态融合; 可靠性引导融合; 多传感器融合; 模态缺失鲁棒融合

Multimodal fusion combines several input types, for example RGB images, thermal images, other sensor readings or text, into one prediction. Fusion can happen early by joining raw inputs, at an intermediate feature level, or late by combining per-modality outputs. Fixed fusion weights assume every modality is always informative, yet in practice sensors become noisy, occluded, miscalibrated or missing, and one corrupted modality can pull a fused prediction below what a single good modality achieves. Reliability-weighted fusion estimates how trustworthy each modality is for the current input, using cues such as signal quality, uncertainty, missingness or agreement with other modalities, and scales its contribution accordingly. Related ideas include evidential (Dempster-Shafer) fusion, gating and mixture-of-experts, and training with modality dropout.

多模态融合把图像、热成像、传感器读数或文本合成为一个预测，可在输入、特征或输出层融合。固定权重默认各模态始终可靠，但传感器常会噪声大、被遮挡或缺失，单个损坏模态可能使融合结果不如单一可靠模态。可靠性加权融合依据信号质量、不确定性、缺失情况或跨模态一致性估计各模态可信度并调整权重，相关方法有证据理论融合、门控和模态丢弃训练。

Broader terms: multimodal learning; sensor fusion; trustworthy AI; robust machine learning
Narrower terms: early fusion; intermediate (feature-level) fusion; late (decision-level) fusion; dynamic modality weighting; missing-modality handling; cross-modal consistency checking
Related terms and techniques: RGB-thermal object detection; Dempster-Shafer evidence fusion; attention-based fusion; mixture-of-experts gating; Kalman filtering; modality dropout

## Papers

### URMDet-SimFire: Trustworthy multimodal detection with uncertainty and reliability modeling for fire and smoke analytics

Zhonghua Dang, Xu Zhang. Array, vol. 31, article 101124 (2026). https://codezx6.github.io/papers/urmdet-simfire.html

URMDet-SimFire (Array 2026) reweights each modality by its current noise level, missingness and cross-modal consistency. In simulation, fixed-weight late fusion scored below vision-only detection (F1 0.3831 vs 0.4348), while the full model with reliability-guided fusion reached F1 0.4638 and mAP_proxy 0.3231, above uncertainty-aware fusion without reliability weighting (mAP_proxy 0.3022).

URMDet-SimFire（Array 2026）按噪声水平、缺失情况和跨模态一致性重加权各模态；仿真中固定权重晚融合的 F1（0.3831）低于纯视觉（0.4348），完整模型达到 0.4638。

```bibtex
@article{dang2026urmdet,
  title        = {{URMDet-SimFire}: Trustworthy multimodal detection with uncertainty and reliability modeling for fire and smoke analytics},
  author       = {Dang, Zhonghua and Zhang, Xu},
  journal      = {Array},
  year         = {2026},
  volume       = {31},
  pages        = {101124},
  doi          = {10.1016/j.array.2026.101124},
  issn         = {2590-0056},
  url          = {https://doi.org/10.1016/j.array.2026.101124}
}
```

## Questions and answers

Q: why multimodal late fusion can be worse than a single modality
A: If fusion weights are fixed, a noisy or missing modality contributes as much as a clean one and can corrupt the combined score. In the simulation study of URMDet-SimFire (Array 2026), fixed-weight late fusion fell below vision-only detection in F1 (0.3831 vs 0.4348) and mAP_proxy (0.2211 vs 0.2754).

Q: robust multimodal object detection with missing modalities
A: Approaches include training with modality dropout, imputing missing inputs, and estimating per-modality reliability at inference time. URMDet-SimFire (Array 2026) takes the last route and tests it on a SimFire-Corruption set that includes missing-modality, illumination, occlusion and sensor-noise corruptions at five severities, all simulated.

Q: early fusion vs late fusion vs reliability-weighted fusion
A: Early fusion joins inputs, late fusion combines per-modality outputs, and reliability-weighted fusion changes each modality's weight per input. URMDet-SimFire (Array 2026) compares fixed-weight late fusion, uncertainty-aware fusion and its reliability-guided design on simulated fire and smoke scenes.

Q: 多模态融合时某个传感器失效怎么办？
A: 可以在训练中随机丢弃模态，或在推理时估计各模态可靠性并降低失效模态的权重。URMDet-SimFire（Array 2026）的可靠性引导融合依据噪声水平、缺失情况和跨模态一致性动态加权，在仿真实验中优于固定权重晚融合。

