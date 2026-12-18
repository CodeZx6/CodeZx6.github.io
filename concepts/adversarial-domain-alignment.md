# Domain alignment and adversarial domain adaptation (域对齐与对抗式域适应)

Canonical page: https://codezx6.github.io/concepts/adversarial-domain-alignment.html

Also called: domain adaptation; unsupervised domain adaptation (UDA); distribution alignment; conditional domain adversarial network (CDAN); domain-adversarial neural network (DANN); 域适应; 分布对齐; 域对抗训练; 语义增强域对齐

Domain adaptation trains a model on a labelled source distribution so that it still performs well on a target distribution that differs, for example because of a new sensor, location or acquisition condition. Domain alignment methods make the feature distributions of the two domains similar. Statistic-matching methods minimise a discrepancy such as maximum mean discrepancy (MMD) or correlation alignment (CORAL). Adversarial methods such as the domain-adversarial neural network (DANN) train the feature extractor to fool a domain discriminator, often through a gradient-reversal layer. The conditional domain adversarial network (CDAN) conditions the discriminator on classifier predictions so that alignment respects class structure. Because aligning only marginal distributions can mismatch classes, many methods add semantic or class-aware constraints, for example with pseudo-labels or clustering.

域适应让在有标注源域上训练的模型在分布不同的目标域（如不同传感器、地点或成像条件）上仍表现良好；域对齐方法使两域特征分布相近。统计匹配类方法最小化 MMD、CORAL 等差异；对抗类方法如 DANN 让特征提取器骗过域判别器，常借助梯度反转层；CDAN 让判别器以分类预测为条件，使对齐尊重类别结构。仅对齐边缘分布可能造成类别错配，因此常加入伪标签、聚类等语义约束。

Broader terms: transfer learning; domain shift (dataset shift); representation learning
Narrower terms: DANN; CDAN; MMD-based alignment; CORAL; class-conditional (semantic) alignment; clustering- or pseudo-label-guided alignment
Related terms and techniques: domain generalization; few-shot learning; gradient reversal layer; k-means clustering; cross-scene hyperspectral classification; covariate shift

## Papers

### S3CFSL: Spatial-Spectral–Semantic Cross-Domain Few-Shot Learning for Hyperspectral Image Classification

Mengxin Cao, Xu Zhang, Jinyong Cheng, Guixin Zhao, Wei Li, Xiangjun Dong. IEEE Transactions on Geoscience and Remote Sensing, vol. 62, article 5525315 (2024). https://codezx6.github.io/papers/spatial-spectral-semantic-fsl.html

S3CFSL (IEEE TGRS 2024) introduces semantic-enhanced domain alignment (SEDA), which adds convolutional semantic masks and k-means clustering (k = 2) on top of a conditional domain adversarial network. In its ablation, adding SEDA raises OA from 97.25 to 98.52 on Pavia Centre, 87.44 to 88.79 on Salinas and 75.69 to 77.63 on Houston.

S3CFSL（IEEE TGRS 2024）提出语义增强域对齐 SEDA：在条件域对抗网络上加入卷积语义掩码与 k-means 聚类（k = 2），消融中使 Pavia Centre 的 OA 由 97.25 提升到 98.52。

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

Q: CDAN conditional domain adversarial network for hyperspectral images
A: CDAN conditions the domain discriminator on the classifier's predictions, so source and target features are aligned per class rather than only globally. S3CFSL (IEEE TGRS 2024) builds its semantic-enhanced domain alignment on a conditional domain adversarial network for cross-domain few-shot hyperspectral classification.

Q: What is the difference between domain adaptation and domain generalization?
A: Domain adaptation uses data from the target domain during training, labelled or not, and aligns the two domains; domain generalization never sees the target and tries to learn features that hold across many source domains. S3CFSL (IEEE TGRS 2024) is an adaptation-style method: it trains on Chikusei and a few labelled samples from each target scene.

Q: semantic-aware domain alignment for few-shot learning
A: Semantic-aware alignment adds class or cluster information to domain alignment so that features of the same meaning are pulled together across domains. In S3CFSL (IEEE TGRS 2024), SEDA uses semantic masks and k-means clustering to strengthen the link between cross-domain data and semantic information, which the paper reports improves cross-domain distributional consistency.

Q: 域对齐在跨域高光谱分类中有什么作用？
A: 不同场景的高光谱数据分布差异大，域对齐让源域与目标域特征分布趋于一致，使源域学到的知识能用于目标域。S3CFSL（IEEE TGRS 2024）的语义增强域对齐 SEDA 在条件域对抗网络上结合语义掩码和 k-means 聚类。

