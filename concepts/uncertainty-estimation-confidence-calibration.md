# Uncertainty estimation and confidence calibration (不确定性估计与置信度校准)

Canonical page: https://codezx6.github.io/concepts/uncertainty-estimation-confidence-calibration.html

Also called: uncertainty quantification (UQ); model calibration; expected calibration error (ECE); calibrated object detection; trustworthy AI; 不确定性量化; 置信度校准; 可信人工智能; 模型校准

A model is calibrated when its confidence matches its empirical accuracy: of all predictions made with 80% confidence, about 80% should be correct. Modern deep networks are often over-confident. Calibration is commonly measured with the expected calibration error (ECE), which bins predictions by confidence and averages the gap between confidence and accuracy, and it can be improved after training with methods such as temperature scaling. Uncertainty estimation goes further by quantifying how far a prediction should be trusted, often separating aleatoric uncertainty, caused by noise in the data, from epistemic uncertainty, caused by limited knowledge, with tools such as Monte Carlo dropout, deep ensembles and evidential learning. In object detection, uncertainty can cover both the class score and the box location. These tools are central to trustworthy AI in safety-critical settings.

模型校准指置信度与实际准确率一致，而深度网络常过度自信。校准常用期望校准误差 ECE 衡量，并可用温度缩放等方法事后改进。不确定性估计进一步量化预测的可信程度，常区分数据噪声带来的偶然不确定性和知识不足带来的认知不确定性，方法有蒙特卡洛 Dropout、深度集成和证据学习；在目标检测中可涉及类别分数与边框位置，是安全关键场景可信 AI 的核心工具。

Broader terms: trustworthy AI; probabilistic machine learning; safety-critical AI; reliable perception
Narrower terms: aleatoric uncertainty; epistemic uncertainty; temperature scaling; Monte Carlo dropout; deep ensembles; evidential deep learning; localization uncertainty in object detection; expected calibration error (ECE)
Related terms and techniques: out-of-distribution detection; selective prediction; conformal prediction; Bayesian neural networks; reliability diagrams; robustness to corruptions

## Papers

### URMDet-SimFire: Trustworthy multimodal detection with uncertainty and reliability modeling for fire and smoke analytics

Zhonghua Dang, Xu Zhang. Array, vol. 31, article 101124 (2026). https://codezx6.github.io/papers/urmdet-simfire.html

URMDet-SimFire (Array 2026) includes an uncertainty calibration module that adjusts detection confidence using classification evidence and localization variance. In its simulation-only study, uncertainty calibration alone is reported to be insufficient, and the full model's ECE (0.2445) is not the lowest: the vision-only (0.2210) and late-fusion (0.2290) baselines score lower, which the authors describe as a calibration trade-off.

URMDet-SimFire（Array 2026）的不确定性校准模块利用分类证据和定位方差调整检测置信度；仿真中完整模型 ECE 为 0.2445，并非最低，作者称之为校准权衡。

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

Q: What is expected calibration error (ECE)?
A: ECE groups predictions into confidence bins and averages, weighted by bin size, the absolute gap between mean confidence and accuracy in each bin; lower is better. URMDet-SimFire (Array 2026) reports ECE alongside detection metrics, and its ECE of 0.2445 is higher than the vision-only baseline's 0.2210.

Q: uncertainty-aware object detection using localization variance
A: Detectors can predict a variance for box coordinates in addition to the class score, and use it to lower confidence for boxes whose position is uncertain. URMDet-SimFire (Array 2026) adjusts detection confidence using classification evidence and localization variance, evaluated in simulation.

Q: Does higher detection accuracy mean better calibration?
A: Not necessarily; a model can rank detections better while its confidence values are less well matched to accuracy. In the simulated URMDet-SimFire study (Array 2026), the full model had the best F1 (0.4638) but not the lowest ECE.

Q: 什么是置信度校准？为什么可信 AI 需要它？
A: 置信度校准让模型输出的置信度与实际正确率一致，使下游决策能据此判断何时信任预测，这在消防等安全关键场景尤为重要。URMDet-SimFire（Array 2026）用不确定性校准调整火灾烟雾检测置信度，但其仿真实验中的 ECE 并非最低。

