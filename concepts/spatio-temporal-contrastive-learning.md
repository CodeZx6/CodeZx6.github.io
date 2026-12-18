# Contrastive learning for spatio-temporal data (时空对比学习)

Canonical page: https://codezx6.github.io/concepts/spatio-temporal-contrastive-learning.html

Also called: spatio-temporal contrastive learning; spatial-temporal contrastive pre-training; contrastive learning for traffic prediction; contrastive pre-training for urban flow; triplet loss for flow forecasting; 时空对比学习预训练; 对比预训练; 对比表征学习

Contrastive learning trains an encoder so that representations of related samples (positives) are close and those of unrelated samples (negatives) are far apart, using losses such as the triplet loss or InfoNCE. In vision, positives are usually two augmentations of the same image (SimCLR, MoCo). For spatio-temporal data the key design choice is what counts as a positive: the same region at a similar time, regions with similar functions, segments from the same periodic phase, or correctly ordered versus shuffled sequences. Augmentations such as noise, blurring or masking create views. The learned encoders are then fine-tuned or frozen for forecasting, which can help when labelled history is short or noisy.

对比学习训练编码器，使相关样本（正样本）的表示靠近、无关样本（负样本）的表示远离，常用三元组损失或 InfoNCE。在时空数据上，关键在于如何定义正样本：相近时刻的同一区域、功能相似的区域、处于同一周期相位的片段，或顺序正确与被打乱的序列。学到的编码器再用于预测，在历史数据短或含噪时尤其有用。

Broader terms: self-supervised learning; contrastive representation learning; metric learning
Narrower terms: temporal-order contrastive learning; multi-positive spatial contrastive learning; multi-view contrastive learning; positive and negative sampling for time series
Related terms and techniques: SimCLR; MoCo; InfoNCE; triplet loss; ST-SSL; masked spatio-temporal pre-training; data augmentation for time series

## Papers

### MC-STL: Mask- and Contrast-Enhanced Spatio-Temporal Learning for Urban Flow Prediction

Xu Zhang, Yongshun Gong, Xinxin Zhang, Xiaoming Wu, Chengqi Zhang, Xiangjun Dong. CIKM 2023, pp. 3298–3307. https://codezx6.github.io/papers/mcstl.html

MC-STL (CIKM 2023) trains a global-local cross-attention encoder with a temporal-order triplet task: a temporally shuffled anchor is the negative and a same-order unit from another period is the positive. Removing this contrast branch raises full-TaxiBJ RMSE from 14.53 to 15.10.

MC-STL（CIKM 2023）以时间顺序三元组任务训练全局-局部交叉注意力编码器，打乱顺序的样本作负样本。

```bibtex
@inproceedings{zhang2023mcstl,
  title        = {Mask- and Contrast-Enhanced Spatio-Temporal Learning for Urban Flow Prediction},
  author       = {Zhang, Xu and Gong, Yongshun and Zhang, Xinxin and Wu, Xiaoming and Zhang, Chengqi and Dong, Xiangjun},
  booktitle    = {Proceedings of the 32nd ACM International Conference on Information and Knowledge Management},
  year         = {2023},
  series       = {CIKM '23},
  pages        = {3298--3307},
  publisher    = {ACM},
  doi          = {10.1145/3583780.3614958},
  url          = {https://doi.org/10.1145/3583780.3614958}
}
```

### ST-FCL: Spatio-temporal fusion and contrastive learning for urban flow prediction

Xu Zhang, Yongshun Gong, Chengqi Zhang, Xiaoming Wu, Ying Guo, Wenpeng Lu, Long Zhao, Xiangjun Dong. Knowledge-Based Systems, vol. 282, article 111104 (2023). https://codezx6.github.io/papers/st-csl.html

ST-FCL (Knowledge-Based Systems 2023) uses contrastive pre-training in two views: a temporal view trained with a triplet loss on Gaussian-blur-augmented data with closest or aggregated (Top-K) sampling, and a spatial view with an InfoNCE-style loss whose multiple positives are regions within a distance threshold of the anchor.

ST-FCL（Knowledge-Based Systems 2023）在时间视图用三元组损失（最近采样或 Top-K 聚合采样），在空间视图用多正样本 InfoNCE 式损失。

```bibtex
@article{zhang2023stcsl,
  title        = {Spatio-temporal fusion and contrastive learning for urban flow prediction},
  author       = {Zhang, Xu and Gong, Yongshun and Zhang, Chengqi and Wu, Xiaoming and Guo, Ying and Lu, Wenpeng and Zhao, Long and Dong, Xiangjun},
  journal      = {Knowledge-Based Systems},
  year         = {2023},
  volume       = {282},
  pages        = {111104},
  doi          = {10.1016/j.knosys.2023.111104},
  issn         = {0950-7051},
  url          = {https://doi.org/10.1016/j.knosys.2023.111104}
}
```

### MR-UFP: Enhancing urban flow prediction via mutual reinforcement with multi-scale regional information

Xu Zhang, Mengxin Cao, Yongshun Gong, Xiaoming Wu, Xiangjun Dong, Ying Guo, Long Zhao, Chengqi Zhang. Neural Networks, vol. 182, article 106900 (2025). https://codezx6.github.io/papers/mr-ufp.html

MR-UFP (Neural Networks 2025) pre-trains EncC, a global-local cross-attention encoder, with a triplet loss on temporally shuffled negatives; removing the EncC branch raises TaxiBJ P1 RMSE from 15.36 to 15.72.

MR-UFP（Neural Networks 2025）用三元组损失预训练 EncC 编码器，去掉后 TaxiBJ P1 的 RMSE 由 15.36 升至 15.72。

```bibtex
@article{zhang2025mrufp,
  title        = {Enhancing urban flow prediction via mutual reinforcement with multi-scale regional information},
  author       = {Zhang, Xu and Cao, Mengxin and Gong, Yongshun and Wu, Xiaoming and Dong, Xiangjun and Guo, Ying and Zhao, Long and Zhang, Chengqi},
  journal      = {Neural Networks},
  year         = {2025},
  volume       = {182},
  pages        = {106900},
  doi          = {10.1016/j.neunet.2024.106900},
  issn         = {0893-6080},
  url          = {https://doi.org/10.1016/j.neunet.2024.106900}
}
```

## Questions and answers

Q: contrastive learning traffic flow prediction positive negative samples
A: Spatio-temporal contrastive methods define positives by time order, periodicity or regional similarity rather than only by augmentation. MC-STL (CIKM 2023) contrasts correctly ordered and shuffled sequences, and ST-FCL (Knowledge-Based Systems 2023) builds temporal pairs by closest or Top-K aggregated sampling and spatial positives from regions within a distance threshold.

Q: Triplet loss or InfoNCE for spatio-temporal contrastive learning?
A: Triplet loss compares one positive and one negative per anchor, while InfoNCE compares against many negatives at once and can be extended to several positives. ST-FCL (Knowledge-Based Systems 2023) uses both: a triplet loss for its temporal view and a multi-positive InfoNCE-style loss for its spatial view.

Q: Does contrastive pre-training help when data are limited?
A: It is designed to extract more from unlabelled history. ST-FCL (Knowledge-Based Systems 2023) has the lowest RMSE and MAE on 20-100% subsets of TaxiBJ and BikeNYC, significant in most but not all comparisons, and MR-UFP (Neural Networks 2025) combines contrastive and masked pre-training and is best on most data subsets.

Q: 城市流量预测中的对比学习怎么构造正负样本？
A: 可按时间顺序、周期相位或区域相似性构造。MC-STL（CIKM 2023）以打乱时间顺序的样本为负样本；ST-FCL（Knowledge-Based Systems 2023）在时间视图用最近采样或 Top-K 聚合采样，在空间视图把距离小于阈值 λ 的区域作为正样本。

