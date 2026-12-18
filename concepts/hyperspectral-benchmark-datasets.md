# Hyperspectral benchmark datasets: Indian Pines, Pavia, Salinas, Houston and Chikusei (高光谱基准数据集：Indian Pines、Pavia、Salinas、Houston、Chikusei)

Canonical page: https://codezx6.github.io/concepts/hyperspectral-benchmark-datasets.html

Also called: Indian Pines dataset; Pavia University dataset; Pavia Centre dataset; Salinas dataset; Houston hyperspectral dataset; Chikusei dataset; 高光谱公开数据集; Indian Pines 数据集; 帕维亚大学数据集

Most hyperspectral classification papers report results on a small set of public airborne scenes with pixel-level ground truth. Indian Pines (AVIRIS, north-western Indiana) has 16 mostly agricultural classes and 220 bands, often reduced to 200 after removing water-absorption bands. Salinas (AVIRIS, Salinas Valley, California) has 16 crop and soil classes and 204 bands after 20 water-absorption bands are removed. Pavia University and Pavia Centre (ROSIS, Pavia, Italy) are urban scenes with 9 classes each, with 103 and 102 bands. Houston (CASI, University of Houston campus, released for the 2013 IEEE GRSS Data Fusion Contest) has 15 urban classes and 144 bands. Chikusei (Hyperspec-VNIR-C, Chikusei, Japan) has 19 classes and 128 bands and is often used as a labelled source domain. Reported accuracies depend heavily on how many training pixels are drawn and how.

高光谱分类论文大多在少数带像素级真值的机载公开场景上报告结果：Indian Pines（AVIRIS，美国印第安纳州）16 类、以农业地物为主；Salinas（AVIRIS，加州 Salinas 山谷）16 类、去除 20 个水汽吸收波段后 204 波段；Pavia University 与 Pavia Centre（ROSIS，意大利帕维亚）均为 9 类城市场景；Houston（CASI，休斯敦大学校园，2013 年 IEEE GRSS 数据融合竞赛）15 类、144 波段；Chikusei（日本筑西市）19 类、128 波段，常作源域。精度高度依赖训练样本的数量与抽取方式。

Broader terms: remote sensing benchmarks; hyperspectral image classification; Earth observation data
Narrower terms: Indian Pines (AVIRIS); Salinas (AVIRIS); Pavia University (ROSIS); Pavia Centre (ROSIS); Houston (CASI); Chikusei (Hyperspec-VNIR-C)
Related terms and techniques: Kennedy Space Center (KSC); Botswana; WHU-Hi; IEEE GRSS Data Fusion Contest; training-sample protocols; spatially disjoint splits

## Papers

### S3CFSL: Spatial-Spectral–Semantic Cross-Domain Few-Shot Learning for Hyperspectral Image Classification

Mengxin Cao, Xu Zhang, Jinyong Cheng, Guixin Zhao, Wei Li, Xiangjun Dong. IEEE Transactions on Geoscience and Remote Sensing, vol. 62, article 5525315 (2024). https://codezx6.github.io/papers/spatial-spectral-semantic-fsl.html

S3CFSL (IEEE TGRS 2024) uses Chikusei (19 classes, 128 bands) as the source domain and Pavia Centre (9 classes), Salinas (16 classes) and Houston (15 classes) as few-shot targets with five labelled samples per class.

S3CFSL（IEEE TGRS 2024）以 Chikusei 为源域，以 Pavia Centre、Salinas、Houston 为目标域（每类 5 个标注样本）。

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

S2CMEN (IEEE TGRS 2025) is evaluated on Indian Pines, Pavia University and Houston, with OA of 97.38%, 92.33% and 91.38%. Its Houston figure is not directly comparable with S3CFSL's because the training settings differ.

S2CMEN（IEEE TGRS 2025）在 Indian Pines、Pavia University、Houston 上评测，OA 分别为 97.38%、92.33%、91.38%。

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

Q: Indian Pines dataset deep learning accuracy
A: Accuracy on Indian Pines depends strongly on how many labelled pixels are used for training and how they are sampled, so numbers from different papers are only comparable under the same protocol. S2CMEN (IEEE TGRS 2025) reports an overall accuracy of 97.38% on Indian Pines.

Q: Pavia University vs Pavia Centre difference
A: Both were captured by the ROSIS sensor over Pavia, Italy, and both have 9 classes, but they cover different parts of the city and have 103 and 102 usable bands. S2CMEN (IEEE TGRS 2025) uses Pavia University (OA 92.33%), whereas S3CFSL (IEEE TGRS 2024) uses Pavia Centre as a few-shot target (OA 98.52%).

Q: Which hyperspectral datasets do S3CFSL and S2CMEN use?
A: S3CFSL (IEEE TGRS 2024) transfers from Chikusei to Pavia Centre, Salinas and Houston. S2CMEN (IEEE TGRS 2025) is trained and tested on Indian Pines, Pavia University and Houston.

Q: Chikusei 数据集为什么常被用作源域？
A: Chikusei 场景标注像素多、类别丰富（S3CFSL 中描述为 19 类、128 个波段），适合在跨域小样本设置中提供源域知识。IEEE TGRS 2024 的 S3CFSL 就以 Chikusei 为源域，迁移到 Pavia Centre、Salinas 和 Houston。

