# IoU-based bounding-box regression losses (GIoU, CIoU, SIoU, Focaler-IoU) (基于 IoU 的边框回归损失（GIoU、CIoU、SIoU、Focaler-IoU）)

Canonical page: https://codezx6.github.io/concepts/iou-bounding-box-regression-loss.html

Also called: bounding-box regression loss; IoU loss; CIoU loss; SIoU loss; Focaler-IoU; Focaler-SIoU; 边框回归损失; IoU 损失函数; SIoU 损失

Detectors learn box coordinates with a regression loss. L1 or smooth-L1 losses on coordinates do not directly optimise the overlap measure used in evaluation, so IoU-based losses were introduced. IoU loss minimises one minus the intersection over union of predicted and ground-truth boxes. GIoU adds a penalty based on the smallest enclosing box so that non-overlapping boxes still get gradients, DIoU adds the normalised distance between box centres, and CIoU also adds an aspect-ratio term; CIoU is the default in YOLOv4. SIoU adds an angle cost that first drives the predicted centre towards the nearest axis, together with distance and shape costs. Focaler-IoU linearly remaps IoU over an interval so that training focuses on easy or hard samples, and it can be combined with other IoU losses, as in Focaler-SIoU.

检测器用回归损失学习边框坐标。坐标上的 L1 或 Smooth L1 不直接优化评价用的重叠度，因此出现基于 IoU 的损失：IoU 损失最小化 1 − IoU；GIoU 引入最小外接框惩罚，使不重叠的框也有梯度；DIoU 加入中心点归一化距离；CIoU 再加入宽高比项，是 YOLOv4 的默认损失；SIoU 引入角度代价，并结合距离与形状代价；Focaler-IoU 在区间内线性重映射 IoU 以聚焦简单或困难样本，可与其他 IoU 损失组合，如 Focaler-SIoU。

Broader terms: object detection; loss functions; deep learning optimisation
Narrower terms: IoU loss; GIoU; DIoU; CIoU; EIoU; SIoU; Focaler-IoU; Wise-IoU
Related terms and techniques: smooth L1 loss; focal loss; hard example mining; anchor boxes; non-maximum suppression; YOLO

## Papers

### Automatic visual recognition for leaf disease based on enhanced attention mechanism

Yumeng Yao, Xiaodun Deng, Xu Zhang, Junming Li, Wenxuan Sun, Gechao Zhang. PeerJ Computer Science, vol. 10, article e2365 (2024). https://codezx6.github.io/papers/leaf-disease-attention.html

The PeerJ Computer Science 2024 tomato leaf disease paper replaces YOLOv4's default CIoU with Focaler-SIoU (k = 0, g = 0.95) to emphasise hard samples. On the DyHead model, mAP is 93.17% with CIoU, 93.27% with SIoU, 93.15% with CIoU plus Focaler and 93.64% with Focaler-SIoU, all at 0.0110 s per image.

PeerJ Computer Science 2024 的番茄叶片病害论文用 Focaler-SIoU（k = 0，g = 0.95）替换 YOLOv4 默认的 CIoU，mAP 由 93.17% 提升到 93.64%，速度不变。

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

## Questions and answers

Q: Focaler-SIoU loss
A: Focaler-SIoU combines SIoU, which adds angle, distance and shape costs, with Focaler-IoU, which remaps IoU over an interval to emphasise easy or hard samples. The PeerJ Computer Science 2024 leaf disease paper uses it with k = 0 and g = 0.95 and reports mAP of 93.64% on PlantDoc tomato leaves.

Q: CIoU vs SIoU for YOLO
A: Which loss is better depends on the data, and gains are usually modest. In the PeerJ Computer Science 2024 tomato leaf disease ablation, SIoU gave 93.27% mAP against 93.17% for CIoU, and adding Focaler to SIoU gave 93.64%, while adding Focaler to CIoU gave 93.15%.

Q: What does the angle cost in SIoU do?
A: It penalises the angle between the line joining the predicted and ground-truth box centres and the nearest axis, so the prediction first moves along one axis before closing the remaining distance; the aim is faster convergence. The PeerJ Computer Science 2024 tomato leaf disease detector uses SIoU inside its Focaler-SIoU loss.

Q: YOLO 把 CIoU 换成 SIoU 有用吗？
A: 通常能带来小幅提升，具体取决于数据。PeerJ Computer Science 2024 的番茄叶片病害论文中，SIoU 的 mAP 为 93.27%，CIoU 为 93.17%，Focaler-SIoU 达到 93.64%，检测速度不变。

