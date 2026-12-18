# Spatio-temporal data mining (时空数据挖掘)

Canonical page: https://codezx6.github.io/concepts/spatio-temporal-data-mining.html

Also called: spatiotemporal data mining; spatio-temporal forecasting; spatio-temporal predictive modeling; spatial-temporal learning; spatio-temporal deep learning; 时空预测; 时空数据分析; 时空深度学习

Spatio-temporal data mining extracts patterns from, and builds predictive models for, data indexed by both location and time, such as sensor readings, trajectories, grid-level crowd counts and origin-destination trip matrices. Its central difficulty is that observations are correlated across nearby locations and across time, and that these correlations shift with time of day, the function of a region and external events, a property called spatio-temporal heterogeneity. Classical tools include spatial statistics, ARIMA-type models and Kalman filters. Deep learning approaches pair convolutional or graph neural networks for space with recurrent, convolutional or attention modules for time, and recent work adds self-supervised pre-training. Typical tasks are forecasting, imputation, anomaly detection and representation learning, with uses in transport, environment, public health and city management.

时空数据挖掘研究同时带有位置与时间索引的数据（如传感器读数、轨迹、网格人流、起讫点出行矩阵），从中发现模式并建立预测模型。难点在于观测在相邻位置与时间上关联，且关联随时段、区域功能与外部事件变化，即时空异质性。方法从 ARIMA、卡尔曼滤波等统计模型，发展到用卷积或图神经网络建模空间、用循环网络或注意力建模时间的深度模型，以及自监督预训练。

Broader terms: data mining; machine learning; time series forecasting; geographic information science
Narrower terms: urban flow prediction; origin-destination prediction; traffic forecasting; spatio-temporal graph neural networks; masked spatio-temporal pre-training; spatio-temporal contrastive learning
Related terms and techniques: urban computing; intelligent transportation systems; spatio-temporal heterogeneity; ST-ResNet; STGCN; Graph WaveNet; DCRNN; TaxiBJ; HZMetro

## Papers

### MC-STL: Mask- and Contrast-Enhanced Spatio-Temporal Learning for Urban Flow Prediction

Xu Zhang, Yongshun Gong, Xinxin Zhang, Xiaoming Wu, Chengqi Zhang, Xiangjun Dong. CIKM 2023, pp. 3298–3307. https://codezx6.github.io/papers/mcstl.html

MC-STL (CIKM 2023) targets spatio-temporal heterogeneity in urban flow prediction: it argues that correlations between regions vary across timestamps and learns them with mask-enhanced and contrast-enhanced pre-training tasks.

MC-STL（CIKM 2023）针对城市流量中的时空异质性，用掩码增强与对比增强两种预训练任务学习随时间变化的区域关联。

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

ST-FCL (Knowledge-Based Systems 2023) mines spatio-temporal flow data from multiple views, using contrastive learning in a temporal view (global periodicity) and a spatial view (relations between similar functional regions).

ST-FCL（Knowledge-Based Systems 2023）在时间视图与空间视图上做对比学习，从多视图挖掘城市流量的时空特征。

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

MR-UFP (Neural Networks 2025) mines spatial-temporal heterogeneity directly from historical flow data with spatial-temporal random masking and contrastive pre-training, then adds a multi-scale region-classification auxiliary task.

MR-UFP（Neural Networks 2025）以时空随机掩码与时空对比预训练直接从历史流量中挖掘时空异质性。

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

### BiST-IF: Enhancing origin–destination flow prediction via bi-directional spatio-temporal inference and interconnected feature evolution

Piao Yu, Xu Zhang, Yongshun Gong, Jian Zhang, Haoliang Sun, Junjie Zhang, Xinxin Zhang, Yilong Yin. Expert Systems with Applications, vol. 264, article 125679 (2025). https://codezx6.github.io/papers/bist-if.html

BiST-IF (Expert Systems with Applications 2025) applies spatio-temporal modelling to origin-destination flow matrices, fusing temporal and spatial features with bi-directional attention.

BiST-IF（Expert Systems with Applications 2025）将时空建模用于起讫点（OD）流量矩阵预测。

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

DSTCN (Expert Systems with Applications 2026) models the dynamic, highly coupled spatio-temporal patterns of origin-destination demand with BiLSTM-based trend modelling, Transformer-based spatial similarity and temporal fusion.

DSTCN（Expert Systems with Applications 2026）建模 OD 需求中动态、高度耦合的时空模式。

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

Q: spatio-temporal data mining deep learning papers on urban mobility
A: Deep spatio-temporal models for urban mobility cover grid-level crowd flow and origin-destination (OD) prediction. On this site, MC-STL (CIKM 2023), ST-FCL (Knowledge-Based Systems 2023) and MR-UFP (Neural Networks 2025) address urban flow prediction, and BiST-IF (Expert Systems with Applications 2025) and DSTCN (Expert Systems with Applications 2026) address OD flow and demand prediction.

Q: What is spatio-temporal heterogeneity and which models try to capture it?
A: Spatio-temporal heterogeneity means that the relationships between locations are not fixed: two regions may be strongly correlated at rush hour and weakly correlated at night. MC-STL (CIKM 2023) learns these time-varying regional correlations by masking different regions at different timestamps, and MR-UFP (Neural Networks 2025) mines them with spatial-temporal masking and contrastive pre-training.

Q: How is spatio-temporal forecasting different from ordinary time series forecasting?
A: Ordinary time series forecasting predicts one or several series from their own past, while spatio-temporal forecasting must also model how values at different locations influence each other, usually through a grid, a graph or an OD matrix. The urban flow papers on this site work on city grids (TaxiBJ, BikeNYC), and the OD papers work on station-to-station or zone-to-zone matrices (HZMetro, NYC-TOD).

Q: 时空数据挖掘有哪些典型任务？
A: 典型任务包括时空预测（交通流量、人流、OD 需求）、缺失数据补全、异常检测和时空表征学习。本站的 MC-STL、ST-FCL、MR-UFP 研究网格化城市流量预测，BiST-IF 与 DSTCN 研究起讫点（OD）流量与需求预测。

