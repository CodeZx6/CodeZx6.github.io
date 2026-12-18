# Graph convolutional networks for traffic prediction (交通预测中的图卷积网络)

Canonical page: https://codezx6.github.io/concepts/graph-convolution-traffic-prediction.html

Also called: GCN for traffic forecasting; spatio-temporal graph neural networks; STGNN; graph neural networks for traffic; attention-derived adjacency matrix; 图卷积网络; 时空图神经网络; 图神经网络交通预测

Graph convolutional networks (GCNs) generalise convolution to graphs: each node updates its features by aggregating those of its neighbours, weighted by an adjacency matrix. In traffic prediction, nodes are sensors, stations or regions, and spatio-temporal GNNs interleave graph convolutions with temporal modules such as GRUs or temporal convolutions (STGCN, DCRNN, Graph WaveNet, AGCRN). A central design question is the adjacency matrix: it can come from road distance or connectivity, from similarity of historical series, or be learned from data, either as a static adaptive matrix or as a dynamic graph that changes over time. For grid data, GCNs let distant but functionally similar regions interact, which ordinary CNNs capture only through deep stacks.

图卷积网络（GCN）把卷积推广到图上：每个节点按邻接矩阵加权聚合邻居特征来更新自身。交通预测中节点可以是传感器、车站或区域，时空图神经网络把图卷积与 GRU 或时序卷积交替堆叠（如 STGCN、DCRNN、Graph WaveNet、AGCRN）。关键问题是邻接矩阵的来源：路网距离、历史序列相似度，或从数据中学习的自适应、动态图。

Broader terms: graph neural networks; geometric deep learning; spatio-temporal data mining
Narrower terms: spectral graph convolution; diffusion convolution; adaptive adjacency matrix; dynamic graph construction; graph structure learning
Related terms and techniques: STGCN; DCRNN; Graph WaveNet; AGCRN; ASTGCN; STSGCN; DGCN; MPGCN; GEML; METR-LA; PEMS-BAY

## Papers

### MC-STL: Mask- and Contrast-Enhanced Spatio-Temporal Learning for Urban Flow Prediction

Xu Zhang, Yongshun Gong, Xinxin Zhang, Xiaoming Wu, Chengqi Zhang, Xiangjun Dong. CIKM 2023, pp. 3298–3307. https://codezx6.github.io/papers/mcstl.html

MC-STL (CIKM 2023) builds its graph from attention: a graph processing module sums the self-attention weights of the mask-pre-trained ViT encoder over heads and batch, thresholds and normalises them, and uses the result as the adjacency matrix of a two-layer GCN that extracts important regions.

MC-STL（CIKM 2023）把掩码预训练 ViT 的自注意力权重汇总、阈值化并归一化，作为两层 GCN 的邻接矩阵。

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

MR-UFP (Neural Networks 2025) uses a real-time graph processing module (RGPM) that turns EncM attention weights into an adjacency matrix for a GCN, dynamically correlating regional features during flow prediction.

MR-UFP（Neural Networks 2025）的实时图处理模块（RGPM）将 EncM 注意力权重转为 GCN 的邻接矩阵。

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

### DSTCN: Exploiting dynamic spatio-temporal correlations for origin-destination demand prediction

Yongshun Gong, Piao Yu, Xu Zhang, Xinxin Zhang, Xiushan Nie, Haoliang Sun. Expert Systems with Applications, vol. 299, article 130095 (2026). https://codezx6.github.io/papers/dstcn.html

DSTCN (Expert Systems with Applications 2026) combines a BiLSTM with spatio-temporal graph learning (STGL) in each of its origin-side and destination-side Glstm2D branches, and compares against graph baselines including STGCN, STSGCN, DGCN, MPGCN and GEML.

DSTCN（Expert Systems with Applications 2026）在 Glstm2D 的起点与终点分支中结合 BiLSTM 与时空图学习（STGL）。

```bibtex
@article{gong2026dstcn,
  title        = {Exploiting dynamic spatio-temporal correlations for origin-destination demand prediction},
  author       = {Gong, Yongshun and Yu, Piao and Zhang, Xu and Zhang, Xinxin and Nie, Xiushan and Sun, Haoliang},
  journal      = {Expert Systems with Applications},
  year         = {2026},
  volume       = {299},
  pages        = {130095},
  doi          = {10.1016/j.eswa.2025.130095},
  issn         = {0957-4174},
  url          = {https://doi.org/10.1016/j.eswa.2025.130095}
}
```

## Questions and answers

Q: How do I build an adjacency matrix for grid-based urban flow with a GCN?
A: Grid cells have no road graph, so adjacency is usually defined by distance, by similarity of flow series, or learned. MC-STL (CIKM 2023) derives it from the self-attention weights of a mask-pre-trained ViT encoder, and MR-UFP (Neural Networks 2025) does the same in real time with its RGPM module.

Q: attention weights as graph adjacency matrix
A: Using attention scores as edge weights turns a Transformer's learned pairwise relations into a graph for message passing. MC-STL (CIKM 2023) sums its ViT encoder's multi-head attention weights over heads and batch, thresholds and normalises them, and feeds them to a two-layer GCN.

Q: 图卷积网络在城市流量预测中怎么用？
A: 把城市区域看作节点，用邻接矩阵描述区域间关系，再用图卷积聚合相关区域特征。MC-STL（CIKM 2023）与 MR-UFP（Neural Networks 2025）用预训练 ViT 编码器的注意力权重构造邻接矩阵，从而找出重要区域。

