# Masked spatio-temporal pre-training (时空掩码预训练)

Canonical page: https://codezx6.github.io/concepts/masked-spatio-temporal-pretraining.html

Also called: spatio-temporal random masking; spatial-temporal random masking; masked pre-training for traffic prediction; masked autoencoding for spatio-temporal data; mask-enhanced spatio-temporal learning; 时空随机遮掩; 时空随机掩码; 掩码预训练

Masked pre-training is a self-supervised strategy in which part of the input is hidden and a model is trained to reconstruct it from the visible remainder; the trained encoder is then reused for a downstream task. It originated with masked language modelling (BERT) and masked image modelling (MAE, which showed that masking about 75% of image patches works well). For spatio-temporal data the masked units can be time steps, sensors, grid regions or region-time patches, and the choice determines which correlations the encoder must learn: masking only in space teaches spatial interpolation, while masking different locations at different times also forces the model to use temporal context. Examples include STEP for long-range traffic series and Transformer encoders for grid flow maps.

掩码预训练是一种自监督策略：遮住部分输入，训练模型由可见部分重建被遮内容，再把编码器用于下游任务。它源于 BERT 的掩码语言建模与 MAE 的掩码图像建模。在时空数据中，被遮的单位可以是时间步、传感器、网格区域或区域-时间块；只在空间上遮掩主要学习空间插值，在不同时刻遮住不同区域则迫使模型同时利用时间上下文。

Broader terms: self-supervised learning; pre-training; representation learning; spatio-temporal data mining
Narrower terms: region-time random masking; masked time-series modeling; masked reconstruction of region flows
Related terms and techniques: masked autoencoders (MAE); BERT masked language modeling; Vision Transformer (ViT); STEP (TSFormer); spatio-temporal contrastive learning; ST-SSL

## Papers

### MC-STL: Mask- and Contrast-Enhanced Spatio-Temporal Learning for Urban Flow Prediction

Xu Zhang, Yongshun Gong, Xinxin Zhang, Xiaoming Wu, Chengqi Zhang, Xiangjun Dong. CIKM 2023, pp. 3298–3307. https://codezx6.github.io/papers/mcstl.html

MC-STL (CIKM 2023) pre-trains a ViT encoder to reconstruct regions masked at different timestamps (spatio-temporal random masking); a masking rate of 0.75 gave the lowest RMSE among 0.25, 0.5 and 0.75. On TaxiBJ this masking gives RMSE 14.53 / MAE 8.70, against 14.91 / 8.86 with conventional image random masking.

MC-STL（CIKM 2023）让 ViT 编码器重建在不同时刻被遮掩的区域，掩码率 0.75 最佳；TaxiBJ 上 RMSE 为 14.53，而图像式随机遮掩为 14.91。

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

### MR-UFP: Enhancing urban flow prediction via mutual reinforcement with multi-scale regional information

Xu Zhang, Mengxin Cao, Yongshun Gong, Xiaoming Wu, Xiangjun Dong, Ying Guo, Long Zhao, Chengqi Zhang. Neural Networks, vol. 182, article 106900 (2025). https://codezx6.github.io/papers/mr-ufp.html

MR-UFP (Neural Networks 2025) pre-trains EncM, a ViT encoder that learns to reconstruct spatio-temporally masked regions with a 75% masking rate; in its TaxiBJ P1 ablation, removing the whole EncM branch raises RMSE from 15.36 to 15.80.

MR-UFP（Neural Networks 2025）以 75% 掩码率预训练 EncM 编码器，去掉整个 EncM 分支后 TaxiBJ P1 的 RMSE 由 15.36 升至 15.80。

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

Q: masked autoencoder for urban flow prediction
A: Masked autoencoding adapts MAE-style pre-training to flow maps: hide some region-time cells and reconstruct them. MC-STL (CIKM 2023) and MR-UFP (Neural Networks 2025) both pre-train a ViT encoder this way on TaxiBJ and BikeNYC before fine-tuning for inflow/outflow prediction.

Q: What masking ratio works best for spatio-temporal masked pre-training?
A: There is no universal value, but high ratios are common following MAE. MC-STL (CIKM 2023) compared 0.25, 0.5 and 0.75 and found 0.75 gave the lowest RMSE on its data, and MR-UFP (Neural Networks 2025) also uses a 75% masking rate.

Q: How much does masked pre-training actually help urban flow prediction?
A: Gains are real but modest in these papers. In MC-STL (CIKM 2023), removing all pre-training raises full-TaxiBJ RMSE only from 14.53 to 14.65, while the masking scheme itself matters more (14.53 with spatio-temporal masking versus 14.91 with image-style masking). In MR-UFP (Neural Networks 2025), removing only the masked pre-training raises TaxiBJ P1 RMSE from 15.36 to 15.45.

Q: 时空随机遮掩和图像随机遮掩有什么区别？
A: 图像随机遮掩在每个时间步遮住同一批区域，只能学到空间关系；时空随机遮掩在不同时刻遮住不同区域，使模型同时利用时间与空间信息重建。MC-STL（CIKM 2023）在 TaxiBJ 上的对比为 RMSE 14.53 对 14.91。

