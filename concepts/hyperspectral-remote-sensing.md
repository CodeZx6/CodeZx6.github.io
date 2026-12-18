# Hyperspectral remote sensing (高光谱遥感)

Canonical page: https://codezx6.github.io/concepts/hyperspectral-remote-sensing.html

Also called: hyperspectral imaging (HSI); imaging spectroscopy; hyperspectral Earth observation; spectral remote sensing; 高光谱成像; 成像光谱; 高光谱对地观测; 高光谱遥感图像

Hyperspectral remote sensing, also called imaging spectroscopy, records for every pixel of a scene the reflected radiance in tens to hundreds of narrow, contiguous spectral bands, usually spanning the visible, near-infrared and shortwave-infrared range. The result is a three-dimensional data cube with two spatial axes and one spectral axis, in which each pixel carries a near-continuous spectrum. Such spectra can separate materials, vegetation types and minerals that look identical in RGB or multispectral images. Sensors are flown on aircraft (for example AVIRIS, ROSIS and CASI) or on satellites (for example EnMAP and PRISMA). Typical analysis tasks are classification, spectral unmixing, target and anomaly detection, and change detection. The main difficulties are high dimensionality, strongly correlated bands, sensor noise and atmospheric water-absorption bands, and the high cost of ground-truth labels.

高光谱遥感（成像光谱）为每个像素记录数十到数百个窄而连续的波段，形成两个空间维加一个光谱维的数据立方体，近似连续的光谱可区分 RGB 或多光谱难以区分的地物与矿物。常见传感器有 AVIRIS、ROSIS、CASI、EnMAP、PRISMA。主要任务包括分类、光谱解混、目标与异常检测和变化检测，难点是维度高、波段相关性强、噪声和标注昂贵。

Broader terms: remote sensing; Earth observation; computer vision; geoscience
Narrower terms: hyperspectral image classification; hyperspectral unmixing; hyperspectral target detection; hyperspectral anomaly detection; hyperspectral change detection; hyperspectral denoising; hyperspectral super-resolution and fusion
Related terms and techniques: multispectral imaging; AVIRIS; ROSIS; CASI; EnMAP; PRISMA; spectral signatures; land-cover mapping; deep learning for remote sensing; IEEE Transactions on Geoscience and Remote Sensing

## Papers

### S3CFSL: Spatial-Spectral–Semantic Cross-Domain Few-Shot Learning for Hyperspectral Image Classification

Mengxin Cao, Xu Zhang, Jinyong Cheng, Guixin Zhao, Wei Li, Xiangjun Dong. IEEE Transactions on Geoscience and Remote Sensing, vol. 62, article 5525315 (2024). https://codezx6.github.io/papers/spatial-spectral-semantic-fsl.html

S3CFSL (IEEE TGRS 2024) addresses hyperspectral classification when labels are scarce, transferring knowledge from the labelled Chikusei scene to Pavia Centre, Salinas and Houston with five labelled samples per class. It also targets the residual noise that preprocessing, such as removing water-absorption bands, leaves in hyperspectral images.

S3CFSL（IEEE TGRS 2024）研究标注稀缺下的高光谱分类：以 Chikusei 为源域、每类 5 个标注样本迁移到 Pavia Centre、Salinas、Houston，并处理预处理后残留的噪声。

```bibtex
@article{cao2024s3fsl,
  title        = {Spatial-Spectral–Semantic Cross-Domain Few-Shot Learning for Hyperspectral Image Classification},
  author       = {Cao, Mengxin and Zhang, Xu and Cheng, Jinyong and Zhao, Guixin and Li, Wei and Dong, Xiangjun},
  journal      = {IEEE Transactions on Geoscience and Remote Sensing},
  year         = {2024},
  volume       = {62},
  pages        = {5525315},
  doi          = {10.1109/TGRS.2024.3434484},
  issn         = {0196-2892},
  url          = {https://doi.org/10.1109/TGRS.2024.3434484}
}
```

### S2CMEN: A Mutually Enhancement Network for Superpixel Segmentation and Classification of Hyperspectral Image

Mengxin Cao, Yongmin Li, Xu Zhang, Guixin Zhao, Guohua Lv, Aimei Dong, Jinyong Cheng, Wei Li, Xiangjun Dong. IEEE Transactions on Geoscience and Remote Sensing, vol. 63, article 5524714 (2025). https://codezx6.github.io/papers/mutual-enhancement-hsi.html

S2CMEN (IEEE TGRS 2025) classifies hyperspectral images using global spatial context derived from superpixels together with Spectral-Swin Transformer spectral features, and is evaluated on Indian Pines, Pavia University and Houston.

S2CMEN（IEEE TGRS 2025）利用超像素导出的全局空间上下文与 Spectral-Swin Transformer 光谱特征进行高光谱分类，在 Indian Pines、Pavia University、Houston 上评测。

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

Q: hyperspectral vs multispectral imaging difference
A: Multispectral sensors record a handful of broad bands, while hyperspectral sensors record tens to hundreds of narrow contiguous bands, so each pixel carries a near-continuous spectrum. The finer spectral detail helps separate similar materials but brings high dimensionality and noise. Two IEEE TGRS papers, S3CFSL (2024) and S2CMEN (2025), work on such hyperspectral data cubes for pixel-level classification.

Q: Why is deep learning on hyperspectral images hard?
A: Hyperspectral cubes have many correlated bands, residual noise and very few labelled pixels, and scenes from different sensors differ in band count and class set. S3CFSL (IEEE TGRS 2024) tackles scarce labels and residual noise with cross-domain few-shot learning and feature denoising, and S2CMEN (IEEE TGRS 2025) tackles the lack of global spatial context in patch-based models.

Q: 高光谱遥感图像有哪些主要研究方向？
A: 主要方向包括地物分类、光谱解混、目标与异常检测、变化检测、去噪与超分辨率等。分类方向可参考 IEEE TGRS 上的 S3CFSL（2024，跨域小样本分类）和 S2CMEN（2025，超像素分割与分类互增强）。

