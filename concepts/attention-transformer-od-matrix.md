# Attention, Transformers and BiLSTMs for OD matrix prediction (OD 矩阵预测中的注意力、Transformer 与 BiLSTM)

Canonical page: https://codezx6.github.io/concepts/attention-transformer-od-matrix.html

Also called: bi-directional attention for OD flow; origin-destination attention; Transformer for OD demand prediction; BiLSTM for OD prediction; bidirectional LSTM origin destination; 双向注意力 OD 预测; Transformer OD 需求预测; 双向LSTM

An OD matrix has two spatial axes, origins (rows) and destinations (columns), and a demand pattern can be read along either axis: how much a station sends, and how much it receives. Attention mechanisms let a model weigh which origins, destinations or time steps matter for each prediction, and Transformers stack multi-head self-attention to learn such pairwise relations without a fixed graph. Bidirectional LSTMs (BiLSTMs) run one recurrent pass forward and one backward over a sequence and concatenate them, giving each position context from both sides; applied along the origin or destination axis, or over time, they summarise demand trends. These components are often combined with GRUs or temporal convolutions for forecasting.

OD 矩阵有起点（行）和终点（列）两个空间轴，需求可以沿任一轴解读：一个站发出多少、接收多少。注意力机制让模型为每次预测加权重要的起点、终点或时间步，Transformer 通过多头自注意力在无固定图的情况下学习两两关系。双向 LSTM 正反两个方向遍历序列并拼接结果，用于刻画需求趋势，常与 GRU 或时序卷积结合。

Broader terms: attention mechanisms; Transformers; recurrent neural networks; origin-destination prediction
Narrower terms: origin-destination bi-directional attention; multi-head self-attention over OD blocks; attention between OD and Out-OD features; origin-side and destination-side BiLSTM branches
Related terms and techniques: GRU; temporal convolutional networks; GMAN; STTN; PDFormer; STAEformer; HIAM; Vision Transformer (ViT)

## Papers

### BiST-IF: Enhancing origin–destination flow prediction via bi-directional spatio-temporal inference and interconnected feature evolution

Piao Yu, Xu Zhang, Yongshun Gong, Jian Zhang, Haoliang Sun, Junjie Zhang, Xinxin Zhang, Yilong Yin. Expert Systems with Applications, vol. 264, article 125679 (2025). https://codezx6.github.io/papers/bist-if.html

BiST-IF (Expert Systems with Applications 2025) uses an OD flow Bi-directional Attention module (BiLSTM trend extraction, attention between origin and destination features, and a spatio-temporal extraction layer) on weekly, daily and recent OD inputs, and a 4-head attention in which weekly Out-OD features serve as keys. Dropping the BiLSTM raises HZMetro 10-minute MAE from 0.907 to 0.937.

BiST-IF（Expert Systems with Applications 2025）用 BiLSTM 与起点-终点双向注意力建模 OD 流，并以周 Out-OD 特征作为 4 头注意力的键。

```bibtex
@article{yu2025bistif,
  title        = {Enhancing origin–destination flow prediction via bi-directional spatio-temporal inference and interconnected feature evolution},
  author       = {Yu, Piao and Zhang, Xu and Gong, Yongshun and Zhang, Jian and Sun, Haoliang and Zhang, Junjie and Zhang, Xinxin and Yin, Yilong},
  journal      = {Expert Systems with Applications},
  year         = {2025},
  volume       = {264},
  pages        = {125679},
  doi          = {10.1016/j.eswa.2024.125679},
  issn         = {0957-4174},
  url          = {https://doi.org/10.1016/j.eswa.2024.125679}
}
```

### DSTCN: Exploiting dynamic spatio-temporal correlations for origin-destination demand prediction

Yongshun Gong, Piao Yu, Xu Zhang, Xinxin Zhang, Xiushan Nie, Haoliang Sun. Expert Systems with Applications, vol. 299, article 130095 (2026). https://codezx6.github.io/papers/dstcn.html

DSTCN (Expert Systems with Applications 2026) pairs origin-side and destination-side BiLSTM branches (Glstm2D) with Simformer, which merges 4 x 4 blocks of OD cells, adds one-hot day-of-week and hour-of-day features and applies multi-head self-attention. On NYC-TOD2018, removing Glstm2D raises MAE from 1.469 to 1.533 and removing Simformer to 1.484.

DSTCN（Expert Systems with Applications 2026）结合起点、终点两侧的 BiLSTM 分支（Glstm2D）与基于 Transformer 的 Simformer 空间相似性模块。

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

Q: Transformer for origin-destination demand prediction
A: Self-attention can relate every block of an OD matrix to every other without a predefined graph. DSTCN (Expert Systems with Applications 2026) applies multi-head self-attention to merged 4 x 4 blocks of OD cells in its Simformer module, together with BiLSTM trend modules and a GRU-based temporal module.

Q: Why model OD demand from both the origin and destination side?
A: Departures from a station and arrivals at it follow different patterns, so reading the matrix along both axes captures more structure. BiST-IF (Expert Systems with Applications 2025) applies bi-directional attention between origin and destination features, and DSTCN's Glstm2D runs separate origin-side and destination-side BiLSTM branches.

Q: Is a BiLSTM still useful next to attention for OD prediction?
A: In these papers, yes. Removing the BiLSTM from BiST-IF gives the largest MAE increase among its HZMetro ablation variants (0.907 to 0.937 at 10 minutes), and removing Glstm2D from DSTCN raises NYC-TOD2018 MAE from 1.469 to 1.533.

Q: OD 预测中的双向注意力是什么？
A: 指在起点特征与终点特征之间相互计算注意力，同时刻画“从哪里来”和“到哪里去”。BiST-IF（Expert Systems with Applications 2025）的 ODBA 模块结合 BiLSTM、起点-终点双向注意力与时空特征提取层。

