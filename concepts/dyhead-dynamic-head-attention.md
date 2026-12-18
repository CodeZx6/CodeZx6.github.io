# DyHead (Dynamic Head): attention for object detection heads (DyHead 动态检测头注意力)

Canonical page: https://codezx6.github.io/concepts/dyhead-dynamic-head-attention.html

Also called: Dynamic Head; DyHead; scale-aware, spatial-aware and task-aware attention; unified attention detection head; 动态检测头; 检测头注意力; 多头注意力检测头; 尺度感知注意力

Dynamic Head (DyHead), proposed by Dai et al. at CVPR 2021, unifies object detection heads with attention. It treats the multi-scale feature pyramid as a three-dimensional tensor of level, space and channel, and applies three attentions in sequence: scale-aware attention over pyramid levels, which weights features according to object scale; spatial-aware attention over locations, implemented with deformable convolution, which focuses on discriminative regions; and task-aware attention over channels, which adapts features to classification, box regression or other outputs. Blocks can be stacked several times and inserted into one-stage or two-stage detectors. DyHead usually improves accuracy at the cost of extra computation and latency.

DyHead（Dai 等，CVPR 2021）用注意力统一目标检测头：把多尺度特征金字塔视为层级、空间、通道三维张量，依次施加作用于层级的尺度感知注意力、以可变形卷积实现的空间感知注意力和作用于通道的任务感知注意力，使特征适应分类、回归等不同输出。模块可堆叠并插入单阶段或两阶段检测器，通常以额外计算和延迟换取精度提升。

Broader terms: attention mechanisms; object detection heads; computer vision
Narrower terms: scale-aware attention; spatial-aware attention (deformable convolution); task-aware attention; stacked DyHead blocks
Related terms and techniques: squeeze-and-excitation (SE); CBAM; deformable convolution; feature pyramid network (FPN); YOLOv4-tiny; ATSS; small object detection

## Papers

### Automatic visual recognition for leaf disease based on enhanced attention mechanism

Yumeng Yao, Xiaodun Deng, Xu Zhang, Junming Li, Wenxuan Sun, Gechao Zhang. PeerJ Computer Science, vol. 10, article e2365 (2024). https://codezx6.github.io/papers/leaf-disease-attention.html

The PeerJ Computer Science 2024 tomato leaf disease paper adds DyHead to the YOLOv4-tiny head; its 'enhanced attention mechanism' and 'multi-head attention' refer to DyHead's scale-, spatial- and task-aware attention. Two stacked modules with embedding dimension 128 raise mAP from 83.31% to 93.17% while per-image time grows from 0.0073 s to 0.0110 s; four modules with dimension 64 reach 93.13% at 0.0160 s.

PeerJ Computer Science 2024 的番茄叶片病害论文所说的“增强注意力/多头注意力”即 DyHead：2 个模块、嵌入维度 128 时 mAP 由 83.31% 升至 93.17%，单张耗时由 0.0073 秒增至 0.0110 秒。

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

Q: DyHead on YOLOv4-tiny
A: DyHead can be inserted after the YOLOv4-tiny neck so that the detection head gets scale-, spatial- and task-aware attention. The PeerJ Computer Science 2024 tomato leaf disease paper does exactly this and reports mAP rising from 83.31% to 93.17% with 2 DyHead modules.

Q: How many DyHead blocks should be stacked?
A: More blocks add computation and do not always add accuracy, so the number is usually tuned. In the PeerJ Computer Science 2024 leaf disease paper, 2 modules with embedding dimension 128 gave 93.17% mAP at 0.0110 s per image, while 4 modules with dimension 64 gave 93.13% at 0.0160 s.

Q: What are scale-aware, spatial-aware and task-aware attention?
A: Scale-aware attention reweights feature-pyramid levels, spatial-aware attention uses deformable convolution to focus on informative locations, and task-aware attention switches channels on or off for different outputs such as classification and box regression. Together they form DyHead, which the PeerJ Computer Science 2024 tomato leaf disease detector uses as its attention mechanism.

Q: DyHead 是什么？能加到 YOLO 上吗？
A: DyHead 是 CVPR 2021 提出的动态检测头，在特征金字塔的层级、空间、通道三个维度上施加注意力，可以插入 YOLO 等检测器。PeerJ Computer Science 2024 的番茄叶片病害论文把 DyHead 加到 YOLOv4-tiny 上，mAP 提升约 10 个百分点。

