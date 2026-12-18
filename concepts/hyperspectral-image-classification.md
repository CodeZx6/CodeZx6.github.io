# Hyperspectral image classification (高光谱图像分类)

Canonical page: https://codezx6.github.io/concepts/hyperspectral-image-classification.html

Also called: HSI classification; hyperspectral classification; pixel-wise hyperspectral classification; hyperspectral land-cover classification; spectral-spatial classification; 高光谱分类; 高光谱地物分类; 高光谱像元分类

Hyperspectral image (HSI) classification assigns a land-cover or material label to every pixel of a hyperspectral data cube, using the pixel's spectrum and, in spectral-spatial methods, its spatial neighbourhood. Early approaches fed raw or dimension-reduced spectra to classifiers such as support vector machines or random forests. Current methods use 2D and 3D convolutional networks, graph networks and Transformers that model spectral and spatial dependencies jointly, often on small patches centred on each pixel. Results are normally reported as overall accuracy (OA), average per-class accuracy (AA) and Cohen's Kappa on public scenes such as Indian Pines, Pavia University, Salinas and Houston. Key difficulties are the small number of labelled pixels, high spectral dimensionality, mixed pixels and the shift between scenes captured by different sensors.

高光谱图像分类为数据立方体中的每个像素赋予地物类别，依据像素光谱，空谱方法还利用其空间邻域。早期用支持向量机、随机森林，现多用三维卷积、图网络和 Transformer 联合建模光谱与空间依赖。结果通常以总体精度 OA、平均精度 AA 和 Kappa 在 Indian Pines、Pavia University、Salinas、Houston 等场景上报告；难点是标注少、维度高、混合像元和跨场景分布差异。

Broader terms: hyperspectral remote sensing; remote sensing image classification; semantic segmentation; computer vision
Narrower terms: few-shot hyperspectral classification; cross-domain (cross-scene) hyperspectral classification; superpixel-based HSI classification; spectral-spatial classification; semi-supervised HSI classification; open-set HSI classification
Related terms and techniques: support vector machines on spectra; 3D convolutional neural networks; HybridSN; SpectralFormer; graph convolutional networks; Indian Pines; Pavia University; Salinas; overall accuracy (OA), average accuracy (AA) and Kappa

## Papers

### S3CFSL: Spatial-Spectral–Semantic Cross-Domain Few-Shot Learning for Hyperspectral Image Classification

Mengxin Cao, Xu Zhang, Jinyong Cheng, Guixin Zhao, Wei Li, Xiangjun Dong. IEEE Transactions on Geoscience and Remote Sensing, vol. 62, article 5525315 (2024). https://codezx6.github.io/papers/spatial-spectral-semantic-fsl.html

S3CFSL (IEEE TGRS 2024) classifies target scenes with only five labelled samples per class by transferring from the Chikusei source scene, and reports OA of 98.52% on Pavia Centre, 88.79% on Salinas and 77.63% on Houston.

S3CFSL（IEEE TGRS 2024）以 Chikusei 为源域，目标域每类仅 5 个标注样本，在 Pavia Centre、Salinas、Houston 上 OA 为 98.52%、88.79%、77.63%。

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

S2CMEN (IEEE TGRS 2025) adds superpixel-derived global spatial context to a Spectral-Swin Transformer classifier and reports OA of 97.38% on Indian Pines, 92.33% on Pavia University and 91.38% on Houston.

S2CMEN（IEEE TGRS 2025）将超像素全局空间上下文与 Spectral-Swin Transformer 结合，在 Indian Pines、Pavia University、Houston 上 OA 为 97.38%、92.33%、91.38%。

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

Q: deep learning methods for hyperspectral image classification
A: Common families are 3D CNNs, hybrid 2D/3D CNNs, graph convolutional networks over superpixels, and spectral-spatial Transformers. Two recent examples are S3CFSL (IEEE TGRS 2024), a cross-domain few-shot method built on a cross-spatial–spectral transformer, and S2CMEN (IEEE TGRS 2025), which jointly trains superpixel segmentation and classification with a GCN and a Spectral-Swin Transformer.

Q: What do OA, AA and Kappa mean in hyperspectral classification?
A: OA is the share of correctly classified test pixels, AA is the mean of the per-class accuracies so that small classes count equally, and Kappa measures agreement corrected for chance. S3CFSL (IEEE TGRS 2024) reports all three, for example OA 98.52%, AA 95.77% and Kappa 0.9728 on Pavia Centre.

Q: Can the Houston accuracies of S3CFSL and S2CMEN be compared directly?
A: No. S3CFSL (IEEE TGRS 2024) uses Chikusei as source and only five labelled Houston samples per class (OA 77.63%), while S2CMEN (IEEE TGRS 2025) trains and tests on splits of each dataset (OA 91.38%), so the settings differ.

Q: 高光谱图像分类现在常用什么方法？
A: 常用方法包括三维卷积网络、基于超像素的图卷积网络和空谱 Transformer；标注稀少时还会用小样本学习与域适应。可参考 IEEE TGRS 上的 S3CFSL（2024，跨域小样本）和 S2CMEN（2025，超像素分割与分类互增强）。

