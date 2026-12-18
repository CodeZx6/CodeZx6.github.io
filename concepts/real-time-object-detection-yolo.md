# Real-time object detection with YOLO-family detectors (YOLO 系列实时目标检测)

Canonical page: https://codezx6.github.io/concepts/real-time-object-detection-yolo.html

Also called: YOLO object detection; one-stage object detector; YOLOv4-tiny; YOLOv8; lightweight object detection; 目标检测; YOLO 目标检测; 轻量化目标检测; 单阶段检测器

Object detection locates instances of predefined classes in an image with bounding boxes and gives each a class and a confidence score. Two-stage detectors such as Faster R-CNN first propose candidate regions and then classify them; one-stage detectors such as SSD and the YOLO (You Only Look Once) family predict boxes and classes directly from dense feature maps in a single pass, which makes real-time inference practical. A YOLO-style model has a backbone (for example CSPDarknet), a neck that fuses multi-scale features, and a detection head; tiny variants trade some accuracy for speed on embedded hardware. Training combines classification, objectness and box-regression losses, and evaluation uses mean average precision (mAP) at one or more IoU thresholds together with latency or frames per second.

目标检测用边框定位图像中预定义类别的目标并给出类别与置信度。两阶段检测器如 Faster R-CNN 先生成候选区域再分类；单阶段检测器如 SSD 和 YOLO 系列一次前向直接预测，便于实时推理。YOLO 类模型由骨干网络、多尺度特征融合颈部和检测头组成，tiny 版本以少量精度换取速度。评价常用不同 IoU 阈值下的 mAP 以及延迟或帧率。

Broader terms: object detection; computer vision; deep learning
Narrower terms: YOLOv3 and YOLOv4; YOLOv4-tiny; YOLOv5, YOLOv7 and YOLOv8; small object detection; multimodal object detection; attention-enhanced detection heads
Related terms and techniques: Faster R-CNN; SSD; RetinaNet; DETR; mean average precision (mAP); intersection over union (IoU); non-maximum suppression (NMS); edge deployment

## Papers

### Automatic visual recognition for leaf disease based on enhanced attention mechanism

Yumeng Yao, Xiaodun Deng, Xu Zhang, Junming Li, Wenxuan Sun, Gechao Zhang. PeerJ Computer Science, vol. 10, article e2365 (2024). https://codezx6.github.io/papers/leaf-disease-attention.html

The PeerJ Computer Science 2024 tomato leaf disease paper builds on YOLOv4-tiny (CSPDarknet53-Tiny backbone, 416 × 416 inputs), adds DyHead and a Focaler-SIoU loss, and reports 93.64% mAP versus 83.31% for the baseline at 0.0110 s per image. It also compares against Faster R-CNN, SSD, YOLOv3, YOLOv5 and YOLOv7-tiny.

PeerJ Computer Science 2024 的番茄叶片病害论文在 YOLOv4-tiny 上加入 DyHead 并采用 Focaler-SIoU 损失，mAP 由 83.31% 提升到 93.64%，单张图像 0.0110 秒。

```bibtex
@article{yao2024leaf,
  title        = {Automatic visual recognition for leaf disease based on enhanced attention mechanism},
  author       = {Yao, Yumeng and Deng, Xiaodun and Zhang, Xu and Li, Junming and Sun, Wenxuan and Zhang, Gechao},
  journal      = {PeerJ Computer Science},
  year         = {2024},
  volume       = {10},
  pages        = {e2365},
  doi          = {10.7717/peerj-cs.2365},
  issn         = {2376-5992},
  url          = {https://doi.org/10.7717/peerj-cs.2365}
}
```

### URMDet-SimFire: Trustworthy multimodal detection with uncertainty and reliability modeling for fire and smoke analytics

Zhonghua Dang, Xu Zhang. Array, vol. 31, article 101124 (2026). https://codezx6.github.io/papers/urmdet-simfire.html

URMDet-SimFire (Array 2026) uses a YOLOv8-style visual branch with edge-aware attention and scale-adaptive fusion as the visual part of a multimodal fire and smoke detector; it is evaluated only in simulation.

URMDet-SimFire（Array 2026）以 YOLOv8 风格视觉分支作为多模态火灾烟雾检测器的视觉部分，仅在仿真中验证。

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

Q: YOLOv4-tiny improvement with attention
A: A common way to improve YOLOv4-tiny is to strengthen its head or neck with attention and to change the box-regression loss. The PeerJ Computer Science 2024 tomato leaf disease paper adds 2 DyHead modules and Focaler-SIoU, raising mAP on PlantDoc tomato leaves from 83.31% to 93.64% while per-image time grows from 0.0073 s to 0.0110 s.

Q: one-stage vs two-stage object detectors
A: Two-stage detectors such as Faster R-CNN refine region proposals and were traditionally more accurate; one-stage detectors such as SSD and YOLO are faster. In the PeerJ Computer Science 2024 tomato study, the attention-enhanced YOLOv4-tiny (93.64% mAP) scored above Faster R-CNN (88.26%) and SSD (88.78%) on the same PlantDoc tomato data.

Q: How is mAP computed for object detection?
A: For each class, detections are ranked by confidence, matched to ground-truth boxes at an IoU threshold such as 0.5, and the area under the precision-recall curve gives the average precision (AP); mAP averages AP over classes. The PeerJ Computer Science 2024 leaf disease paper reports mAP and per-class AP at IoU = 0.5.

Q: YOLO 改进论文有哪些常见思路？
A: 常见思路包括在检测头或颈部加入注意力模块、改进边框回归损失、多尺度特征融合、轻量化骨干和数据增强。例如 PeerJ Computer Science 2024 的番茄叶片病害检测论文在 YOLOv4-tiny 上加入 DyHead 并采用 Focaler-SIoU 损失，mAP 由 83.31% 提升到 93.64%。

