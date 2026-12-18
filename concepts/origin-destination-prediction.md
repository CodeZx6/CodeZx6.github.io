# Origin-destination (OD) prediction (起讫点（OD）预测)

Canonical page: https://codezx6.github.io/concepts/origin-destination-prediction.html

Also called: origin-destination prediction; OD flow prediction; OD matrix forecasting; origin-destination matrix prediction; OD prediction; OD 流量预测; OD 矩阵预测; 起讫点预测; 站间客流预测

Origin-destination (OD) prediction forecasts, for each pair of stations or zones, how many trips will start at the origin and end at the destination in an upcoming time interval. The target is an N x N matrix per time step, so the problem is much larger and sparser than forecasting N regional totals, and it must capture both where trips start and where they go. It differs from classical OD estimation, which infers a static matrix from link counts. Deep approaches model the OD matrix with graph convolutions over origins and destinations (for example GEML and MPGCN), recurrent and attention modules, or Transformers. In metro systems a further issue is that recent OD pairs are only known once passengers exit, so the latest matrices are incomplete.

起讫点（OD）预测为每一对站点或区域预测下一时段从起点出发、到达终点的出行量，输出是每个时间步的 N×N 矩阵，比预测 N 个区域总量更大、更稀疏，需同时刻画出发地与目的地。它不同于由路段流量反推静态矩阵的 OD 估计。深度方法使用面向起点与终点的图卷积、循环网络、注意力或 Transformer。地铁中乘客出站后 OD 才确定，因此最新 OD 矩阵往往不完整。

Broader terms: travel demand forecasting; spatio-temporal data mining; intelligent transportation systems
Narrower terms: metro passenger flow prediction; taxi OD demand prediction; OD delay correction; bike-sharing OD prediction
Related terms and techniques: static OD matrix estimation from link counts; urban flow prediction; GEML; MPGCN; HIAM; CSTN; PVCGN; HZMetro; NYC-TOD

## Papers

### BiST-IF: Enhancing origin–destination flow prediction via bi-directional spatio-temporal inference and interconnected feature evolution

Piao Yu, Xu Zhang, Yongshun Gong, Jian Zhang, Haoliang Sun, Junjie Zhang, Xinxin Zhang, Yilong Yin. Expert Systems with Applications, vol. 264, article 125679 (2025). https://codezx6.github.io/papers/bist-if.html

BiST-IF (Expert Systems with Applications 2025) predicts OD flows between metro stations or urban areas with OD delay correction, bi-directional origin/destination attention and a mutual information module fed by arrival (Out-OD) flows. It lowers MAE and RMSE by an average of 7.55% and 7.31% on HZMetro and 5.77% and 2.33% on NYC-TOD2018 relative to the best baseline.

BiST-IF（Expert Systems with Applications 2025）通过 OD 延迟校正、双向注意力与到达 OD（Out-OD）互信息模块预测站间 OD 流量。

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

DSTCN (Expert Systems with Applications 2026) forecasts the N x N OD demand matrix with Glstm2D, Simformer and FF-TM. It reaches MAE/RMSE 1.469/3.284 on NYC-TOD2018 and 1.273/2.909 on NYC-TOD2019, 3.04% to 4.56% below the best of 12 baselines.

DSTCN（Expert Systems with Applications 2026）用 Glstm2D、Simformer 与 FF-TM 预测 N×N OD 需求矩阵。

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

Q: OD matrix prediction deep learning
A: Deep OD models predict a full origin-to-destination matrix per interval, typically combining graph or attention modules for the origin and destination dimensions with recurrent or convolutional temporal modules. BiST-IF (Expert Systems with Applications 2025) and DSTCN (Expert Systems with Applications 2026) are two such models, both evaluated on HZMetro and NYC-TOD2018.

Q: What is the difference between OD prediction and crowd flow prediction?
A: Crowd flow prediction forecasts how many people enter or leave each region, while OD prediction forecasts how many travel between every pair of regions, which is N times larger and much sparser. MC-STL, ST-FCL and MR-UFP solve the former; BiST-IF and DSTCN solve the latter, and both papers adapt urban flow models such as STGCN and STTN as OD baselines.

Q: Which OD prediction baselines should I compare against?
A: Common baselines are HA, GRU and LSTM, OD-specific models such as GEML, MPGCN and HIAM, and spatio-temporal models such as STGCN, DGCN and STTN. BiST-IF compares with these nine; DSTCN compares with 12, adding HMOD, CMOD, STSGCN and TGCRN.

Q: OD 预测和 OD 估计有什么区别？
A: OD 估计通常由路段计数反推一个静态 OD 矩阵，OD 预测则利用历史 OD 序列预测未来时段的 OD 矩阵。BiST-IF 与 DSTCN 都属于 OD 预测，分别在 Expert Systems with Applications 2025 与 2026 发表。

