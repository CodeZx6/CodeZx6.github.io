# Spectral-spatial Transformers for hyperspectral images (高光谱空谱 Transformer)

Canonical page: https://codezx6.github.io/concepts/spectral-spatial-transformer-hyperspectral.html

Also called: spectral-spatial transformer; spatial-spectral attention; Vision Transformer for HSI; Spectral-Swin Transformer; cross-spatial-spectral transformer (CSST); 空谱 Transformer; 空谱注意力; 空间-光谱特征提取; 光谱窗口注意力

Spectral-spatial Transformers adapt self-attention, introduced in the Transformer and the Vision Transformer (ViT), to hyperspectral data. Tokens may be single bands or groups of bands, which lets attention model long-range spectral dependencies, spatial positions within a patch, or both, and attention can be computed within each axis or across them. Some variants borrow the local windows and shifted windows of the Swin Transformer to cut cost, and others use convolutions to embed tokens or to compute query, key and value projections so that local structure is preserved. Compared with 3D CNNs, attention relates distant bands and pixels directly, but it is more data-hungry, which matters when labelled pixels are scarce. Published examples include SpectralFormer and SSFTT.

空谱 Transformer 把 Transformer 和视觉 Transformer（ViT）的自注意力用于高光谱数据：令牌可以是单个或成组波段以建模长程光谱依赖，也可以是补丁内的空间位置，注意力可在单一维度内或跨维度计算。有的借用 Swin Transformer 的窗口与移位窗口降低计算量，有的用卷积生成令牌或 Q/K/V 以保留局部结构。相比三维卷积，注意力能直接关联远距离波段和像素，但更依赖数据量，这在标注稀少时尤为关键。代表工作有 SpectralFormer、SSFTT。

Broader terms: Vision Transformers; attention mechanisms; spectral-spatial feature learning; deep learning for remote sensing
Narrower terms: spectral self-attention over bands; spatial-spectral cross-attention; window and shifted-window attention along the spectral axis; convolutional token embedding and Q/K/V projections; hybrid CNN-Transformer extractors
Related terms and techniques: ViT; Swin Transformer; SpectralFormer; SSFTT; 3D CNN; graph convolutional networks; spatial-spectral fusion

## Papers

### S3CFSL: Spatial-Spectral–Semantic Cross-Domain Few-Shot Learning for Hyperspectral Image Classification

Mengxin Cao, Xu Zhang, Jinyong Cheng, Guixin Zhao, Wei Li, Xiangjun Dong. IEEE Transactions on Geoscience and Remote Sensing, vol. 62, article 5525315 (2024). https://codezx6.github.io/papers/spatial-spectral-semantic-fsl.html

S3CFSL (IEEE TGRS 2024) feeds spatial and spectral dual channels (SSDC) into a cross-spatial–spectral transformer (CSST) built from spatial–spectral cross-attention and a spatial–spectral fusion extractor. In its ablation this extractor lifts OA over a plain ViT from 94.33 to 96.47 on Pavia Centre, 81.46 to 86.39 on Salinas and 69.77 to 75.16 on Houston.

S3CFSL（IEEE TGRS 2024）用空间与光谱双通道 SSDC 加跨空间-光谱 Transformer（CSST）提取特征，消融中相比普通 ViT 在 Pavia Centre 上 OA 由 94.33 提升到 96.47。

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

S2CMEN (IEEE TGRS 2025) extracts long-range spectral features with a Spectral-Swin Transformer that uses spectral window attention (SW-Attention) and spectral window shift attention (SWS-Attention), computing the query, key and value matrices with convolutions.

S2CMEN（IEEE TGRS 2025）用 Spectral-Swin Transformer（光谱窗口注意力与光谱移位窗口注意力，卷积计算 Q/K/V）提取长程光谱特征。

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

Q: Transformer for hyperspectral image classification
A: Transformers treat bands or pixels as tokens and use self-attention to model long-range spectral and spatial dependencies, often combined with convolutions for local detail. S3CFSL (IEEE TGRS 2024) uses a cross-spatial–spectral transformer for few-shot transfer, and S2CMEN (IEEE TGRS 2025) uses a Spectral-Swin Transformer alongside a superpixel GCN.

Q: Swin-style window attention along the spectral dimension
A: Applying Swin's windowed and shifted-window attention to the band axis limits attention cost while still letting information pass between neighbouring band groups. S2CMEN (IEEE TGRS 2025) implements this as SW-Attention and SWS-Attention in its Spectral-Swin Transformer.

Q: Does a plain ViT work for few-shot hyperspectral classification?
A: It works but is not the strongest choice when labels are scarce. In the S3CFSL ablation (IEEE TGRS 2024), replacing a plain ViT extractor with the SSDC + CSST extractor raised OA from 94.33 to 96.47 on Pavia Centre, 81.46 to 86.39 on Salinas and 69.77 to 75.16 on Houston.

Q: 高光谱分类里的 Transformer 怎么设计？
A: 常见设计是把波段或像素作为令牌，用自注意力建模长程空谱依赖，并用卷积补充局部信息或生成 Q/K/V。例如 S3CFSL（IEEE TGRS 2024）的跨空间-光谱 Transformer 和 S2CMEN（IEEE TGRS 2025）的 Spectral-Swin Transformer。

