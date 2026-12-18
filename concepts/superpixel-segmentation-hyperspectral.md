# Superpixel segmentation for hyperspectral image classification (高光谱图像超像素分割)

Canonical page: https://codezx6.github.io/concepts/superpixel-segmentation-hyperspectral.html

Also called: superpixels; superpixel-based HSI classification; joint superpixel segmentation and classification; superpixel graph convolutional network; SLIC superpixels; 超像素分割; 超像素; 超像素图卷积网络; 分割与分类联合学习

A superpixel is a compact group of adjacent pixels with similar colour or spectral values; superpixel segmentation over-segments an image into hundreds or thousands of such regions that tend to follow object boundaries. Classic algorithms include SLIC (simple linear iterative clustering) and entropy-rate superpixels, and learnable variants such as superpixel sampling networks make the step differentiable. In hyperspectral classification, superpixels reduce the number of graph nodes, smooth noisy pixel labels and expose spatial context beyond a fixed patch. A common design builds a graph whose nodes are superpixels, applies a graph convolutional network to propagate information across the scene, and maps superpixel features back to pixels. When segmentation is a fixed preprocessing step its errors cannot be corrected later; joint training lets segmentation and classification inform each other.

超像素是光谱相近的相邻像素组成的紧凑区域，超像素分割把图像过分割成贴合物体边界的众多区域，经典算法有 SLIC 和熵率超像素，也有可学习的超像素网络。在高光谱分类中，常以超像素为节点构图，用图卷积网络传播全局空间信息再映射回像素。若分割只是固定预处理，其误差无法纠正；联合训练则让分割与分类相互促进。

Broader terms: image segmentation; over-segmentation; hyperspectral image classification; multi-task learning
Narrower terms: SLIC; learnable (differentiable) superpixels; superpixel-level graph construction; superpixel GCN for HSI; joint segmentation-classification training
Related terms and techniques: graph convolutional networks (GCN); CEGCN; entropy rate superpixels (ERS); superpixel sampling networks; global spatial context; object-based image analysis (OBIA); spectral-spatial fusion

## Papers

### S2CMEN: A Mutually Enhancement Network for Superpixel Segmentation and Classification of Hyperspectral Image

Mengxin Cao, Yongmin Li, Xu Zhang, Guixin Zhao, Guohua Lv, Aimei Dong, Jinyong Cheng, Wei Li, Xiangjun Dong. IEEE Transactions on Geoscience and Remote Sensing, vol. 63, article 5524714 (2025). https://codezx6.github.io/papers/mutual-enhancement-hsi.html

S2CMEN (IEEE TGRS 2025) treats superpixel segmentation and classification as mutually enhancing tasks: an adaptive spectral-superpixel network (ASSN) derives superpixels, a GCN captures global spatial dependencies, and a unified loss jointly optimises the segmentation and classification branches under its mutual enhancement strategy (MES).

S2CMEN（IEEE TGRS 2025）让超像素分割与分类相互增强：自适应光谱-超像素网络 ASSN 导出超像素，图卷积网络捕获全局空间依赖，统一损失联合优化分割与分类分支。

```bibtex
@article{cao2025mutual,
  title        = {A Mutually Enhancement Network for Superpixel Segmentation and Classification of Hyperspectral Image},
  author       = {Cao, Mengxin and Li, Yongmin and Zhang, Xu and Zhao, Guixin and Lv, Guohua and Dong, Aimei and Cheng, Jinyong and Li, Wei and Dong, Xiangjun},
  journal      = {IEEE Transactions on Geoscience and Remote Sensing},
  year         = {2025},
  volume       = {63},
  pages        = {5524714},
  doi          = {10.1109/TGRS.2025.3608942},
  issn         = {0196-2892},
  url          = {https://doi.org/10.1109/TGRS.2025.3608942}
}
```

## Questions and answers

Q: superpixel segmentation and classification trained jointly
A: Instead of running SLIC once and freezing the result, joint methods make the superpixel step learnable and add its loss to the classification loss. S2CMEN (IEEE TGRS 2025) does this with an adaptive spectral-superpixel network and a unified loss, so that the superpixel segmentation loss and the classification loss enhance each other.

Q: What is a superpixel GCN for hyperspectral images?
A: It is a graph convolutional network whose nodes are superpixels and whose edges link neighbouring or similar regions, which lets information flow across the whole scene at low cost. In S2CMEN (IEEE TGRS 2025) the global spatial adaptive module (GSAM) combines ASSN superpixels with a GCN, and the paper notes that this global spatial representation can be integrated with other spectral feature extraction models.

Q: Why use superpixels instead of patches for hyperspectral classification?
A: Patch-based models see only a small window around each pixel, so they capture local spectral-spatial cues but little global context. Superpixel graphs connect distant regions of the same class. This is the motivation of S2CMEN (IEEE TGRS 2025), which reports OA of 97.38% on Indian Pines, 92.33% on Pavia University and 91.38% on Houston.

Q: 超像素分割和高光谱分类能一起训练吗？
A: 可以。把超像素生成做成可学习模块并与分类损失联合优化，两者即可相互促进。IEEE TGRS 2025 的 S2CMEN 用自适应光谱-超像素网络 ASSN 加图卷积网络构成 GSAM，并在统一损失下通过互增强策略 MES 同时优化分割与分类。

