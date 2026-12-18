# Cross-domain few-shot hyperspectral image classification (跨域小样本高光谱图像分类)

Canonical page: https://codezx6.github.io/concepts/cross-domain-few-shot-hyperspectral-classification.html

Also called: cross-domain few-shot learning (CDFSL) for HSI; few-shot hyperspectral image classification; meta-learning for hyperspectral classification; cross-scene few-shot HSI classification; 跨域小样本学习; 小样本高光谱分类; 高光谱少样本分类; 跨场景高光谱分类; 特征去噪

Few-shot learning trains a model to recognise classes from only a handful of labelled examples per class, usually through episodic (meta-learning) training on N-way K-shot tasks and a metric such as the distance to class prototypes. In cross-domain few-shot hyperspectral classification, a model first learns from a source scene with many labels and is then applied to a different target scene with only a few labelled pixels per class. Source and target typically differ in sensor, band count, location and label set, so what transfers is general spectral-spatial knowledge rather than class identities. Methods therefore combine few-shot episodes on both domains with domain adaptation that aligns their feature distributions. Residual noise and the sample-selection bias of a tiny labelled target set are known obstacles.

小样本学习让模型凭每类少量标注识别类别，常用 N-way K-shot 情景式元学习。跨域小样本高光谱分类先在标注充足的源场景上学习，再对仅有少量标注的目标场景分类；两者的传感器、波段数和类别集合往往不同，迁移的是通用空谱知识。方法通常在两域交替进行情景训练并用域适应对齐特征分布，残留噪声和极少样本的选择偏差是主要障碍。

Broader terms: few-shot learning; meta-learning; transfer learning; domain adaptation; hyperspectral image classification
Narrower terms: N-way K-shot episodic training; source-to-target scene transfer with disjoint label sets; feature denoising for transferable features; semantic-aware domain alignment; label-efficient HSI classification
Related terms and techniques: DFSL; DCFSL; Gia-FSL; GCC-FSL; prototypical networks; relation networks; Chikusei; domain generalization; Gaussian filtering; self-supervised pre-training for HSI

## Papers

### S3CFSL: Spatial-Spectral–Semantic Cross-Domain Few-Shot Learning for Hyperspectral Image Classification

Mengxin Cao, Xu Zhang, Jinyong Cheng, Guixin Zhao, Wei Li, Xiangjun Dong. IEEE Transactions on Geoscience and Remote Sensing, vol. 62, article 5525315 (2024). https://codezx6.github.io/papers/spatial-spectral-semantic-fsl.html

S3CFSL (IEEE TGRS 2024) is a method for exactly this task: Chikusei (19 classes, 128 bands) is the labelled source, and Pavia Centre, Salinas and Houston are targets with five labelled samples per class and non-overlapping label sets. It alternates few-shot episodes on source and target, applies Gaussian feature denoising, and adds semantic-enhanced domain alignment (SEDA).

S3CFSL（IEEE TGRS 2024）正是针对该任务：以 Chikusei（19 类、128 波段）为源域，Pavia Centre、Salinas、Houston 为目标域（每类 5 个标注、类别不重叠），结合高斯特征去噪与语义增强域对齐。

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

## Questions and answers

Q: few-shot hyperspectral classification with Chikusei as source domain
A: Chikusei is a common source scene because it has many labelled pixels (19 classes and 128 bands as described in S3CFSL). S3CFSL (IEEE TGRS 2024) transfers from Chikusei to Pavia Centre, Salinas and Houston with five labelled samples per target class, reaching OA of 98.52%, 88.79% and 77.63%.

Q: How does feature denoising help cross-domain few-shot learning?
A: Noise that survives preprocessing can corrupt the features a model tries to transfer, and with so few target labels it is hard to average out. S3CFSL (IEEE TGRS 2024) applies a Gaussian filter to the extracted features and adds the result back to the unfiltered features to avoid over-blurring; Gaussian filtering beat median, mean and no filtering on all three target datasets, and adding denoising raised Pavia Centre OA from 96.47 to 97.25.

Q: Why can the source and target scenes have different classes in cross-domain few-shot HSI classification?
A: Episodic few-shot training learns how to compare samples rather than a fixed classifier, so new classes can be recognised from a few labelled examples. In S3CFSL (IEEE TGRS 2024) the Chikusei source classes do not overlap with the Pavia Centre, Salinas or Houston target classes.

Q: 跨域小样本高光谱分类怎么做？
A: 一般在标注充足的源场景和只有少量标注的目标场景上交替进行小样本情景训练，并用域适应对齐两域特征。IEEE TGRS 2024 的 S3CFSL 在此基础上加入跨空间-光谱 Transformer、高斯特征去噪和语义增强域对齐（SEDA），以 Chikusei 为源域，目标域每类 5 个样本。

