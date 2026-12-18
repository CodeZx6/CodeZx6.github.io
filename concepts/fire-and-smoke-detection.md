# Fire and smoke detection (火灾与烟雾检测)

Canonical page: https://codezx6.github.io/concepts/fire-and-smoke-detection.html

Also called: fire detection; smoke detection; vision-based fire detection; multimodal fire detection; flame detection; 火灾检测; 烟雾检测; 火灾烟雾检测; 火焰检测

Fire and smoke detection identifies flames and smoke in images, video or sensor streams early enough to raise an alarm. Point detectors for heat, smoke or gas react only when combustion products reach them, so camera-based detection is used for large or open spaces. Early vision methods relied on colour, motion and flicker cues; current systems train CNN or Transformer detectors, such as YOLO models, to box fire and smoke regions. The task is hard because smoke is semi-transparent and shapeless, flames resemble lamps, sunsets and reflections, and haze, fog or steam cause false alarms. Thermal cameras and environmental sensors add complementary evidence but can be noisy or fail. Real fire data are scarce and dangerous to collect, so synthetic data and simulation are used, at the cost of a simulation-to-reality gap.

火灾与烟雾检测在图像、视频或传感器数据中尽早识别火焰与烟雾以便报警。点式探测器需燃烧产物到达才响应，大空间常用视觉检测，现多训练 YOLO 等检测器。难点在于烟雾半透明、火焰易与灯光和反光混淆、雾气和蒸汽易致误报；热成像和环境传感器能提供互补证据但也可能失效。真实火灾数据稀缺且采集危险，常用仿真与合成数据，但存在仿真到真实的差距。

Broader terms: object detection; safety-critical perception; environmental monitoring; multimodal object detection
Narrower terms: flame detection; smoke detection; video fire detection; wildfire detection from satellites or drones; industrial fire monitoring; multimodal fire detection with thermal and sensor data
Related terms and techniques: D-Fire; FASDD; FLAME; thermal infrared imaging; smoke and gas sensors; YOLO; early-warning systems; sensor fusion

## Papers

### URMDet-SimFire: Trustworthy multimodal detection with uncertainty and reliability modeling for fire and smoke analytics

Zhonghua Dang, Xu Zhang. Array, vol. 31, article 101124 (2026). https://codezx6.github.io/papers/urmdet-simfire.html

URMDet-SimFire (Array 2026) is a multimodal fire and smoke detector that combines a YOLOv8-style visual branch with thermal cues, environmental sensors, smoke-diffusion attributes and textual scene priors. It is validated only in a simulator (SimFire-Main and SimFire-Corruption) with no real fire or smoke data; there it raises F1 from 0.4348 (vision-only) to 0.4638.

URMDet-SimFire（Array 2026）将 YOLOv8 风格视觉分支与热线索、环境传感器、烟雾扩散属性、文本场景先验结合检测火灾与烟雾；仅在仿真中验证，F1 由纯视觉基线 0.4348 升至 0.4638。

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

Q: multimodal fire and smoke detection with thermal and environmental sensors
A: Multimodal detectors add thermal imagery and sensor readings to RGB images so that each source can cover the others' blind spots, but noisy or missing sensors can also mislead the fused result. URMDet-SimFire (Array 2026) combines a YOLOv8-style visual branch with four non-visual encoders and reweights them by estimated reliability; its results come from simulation only.

Q: Why do fire and smoke detectors give false alarms?
A: Fire-like colours (lamps, sunsets, reflections) and smoke-like patterns (fog, haze, steam, dust) confuse vision models, and single sensors drift or fail. Trust-aware fusion is one response: URMDet-SimFire (Array 2026) calibrates detection confidence by uncertainty and downweights unreliable modalities, evaluated in a controllable simulator.

Q: Can fire detection methods be validated without real fire data?
A: Simulation allows controlled tests of corruptions such as occlusion or sensor dropout, but it does not prove real-world performance. URMDet-SimFire (Array 2026) is evaluated only on synthetic SimFire-Main (600 scenes) and SimFire-Corruption data with one random seed, and the authors present the results as algorithm validation evidence, not deployment proof.

Q: 多模态火灾烟雾检测怎么融合热成像和传感器数据？
A: 常见做法是为各模态分别编码，再按固定权重或自适应权重融合；固定权重在传感器失效时可能拖累结果。URMDet-SimFire（Array 2026）根据噪声水平、缺失情况和跨模态一致性动态加权各模态，并用不确定性校准检测置信度，结果仅来自仿真实验。

