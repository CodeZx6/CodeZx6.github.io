# Urban computing (城市计算)

Canonical page: https://codezx6.github.io/concepts/urban-computing.html

Also called: urban informatics; smart city computing; city-scale data mining; smart cities; AI for smart cities; 城市智能; 智慧城市; 城市大数据

Urban computing is the interdisciplinary study of acquiring, integrating and analysing the large, heterogeneous data generated in cities, such as vehicle trajectories, transit smart-card records, bike-sharing trips, points of interest, weather and road networks, to address urban problems in transport, environment, energy, planning and public safety. The term was popularised in computer science by Zheng and colleagues (ACM TIST, 2014). Core techniques come from data mining, machine learning and spatio-temporal modelling, and typical problems include crowd and traffic flow prediction, travel demand forecasting, region function discovery and resource allocation. A recurring theme is cross-domain fusion: combining mobility data with external context such as weather, holidays or map information.

城市计算是一个交叉领域，采集、整合并分析城市中产生的大规模异构数据（车辆轨迹、公交刷卡、共享单车、兴趣点、天气、路网等），以解决交通、环境、能源、规划与公共安全等城市问题。核心技术来自数据挖掘、机器学习与时空建模，典型问题包括人流与交通流预测、出行需求预测、区域功能发现与资源分配，并强调融合天气、节假日、地图等跨域信息。

Broader terms: computer science; data mining; ubiquitous computing
Narrower terms: urban flow prediction; origin-destination prediction; human mobility modeling; urban region representation learning; urban planning analytics
Related terms and techniques: spatio-temporal data mining; intelligent transportation systems; functional zones; bike-sharing rebalancing; trip planning; public safety; ST-ResNet; TaxiBJ

## Papers

### MC-STL: Mask- and Contrast-Enhanced Spatio-Temporal Learning for Urban Flow Prediction

Xu Zhang, Yongshun Gong, Xinxin Zhang, Xiaoming Wu, Chengqi Zhang, Xiangjun Dong. CIKM 2023, pp. 3298–3307. https://codezx6.github.io/papers/mcstl.html

MC-STL (CIKM 2023) frames urban flow prediction as a service for trip planning, congestion control and public safety, and combines flow maps with embedded holiday and weather information.

MC-STL（CIKM 2023）将城市流量预测用于出行规划、拥堵控制与公共安全，并融合节假日与天气信息。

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

ST-FCL (Knowledge-Based Systems 2023) motivates urban flow prediction by urban planning, management and safety, and models implied relations between similar functional areas of a city.

ST-FCL（Knowledge-Based Systems 2023）面向城市规划、管理与安全，建模相似功能区之间的隐含关联。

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

MR-UFP (Neural Networks 2025) fuses flow data with region labels hand-annotated from real maps at three scales (road/non-road, coarse, fine-grained), an example of cross-domain urban data fusion.

MR-UFP（Neural Networks 2025）融合依据真实地图人工标注的三尺度区域标签，体现跨域城市数据融合。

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

DSTCN (Expert Systems with Applications 2026) presents OD demand prediction as a basis for real-time traffic management, dynamic vehicle dispatch and resource allocation in cities.

DSTCN（Expert Systems with Applications 2026）将 OD 需求预测作为实时交通管理、动态车辆调度与资源分配的基础。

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

Q: urban computing deep learning crowd flow
A: Crowd flow prediction is one of the core problems of urban computing: forecasting how many people enter and leave each city region. MC-STL (CIKM 2023), ST-FCL (Knowledge-Based Systems 2023) and MR-UFP (Neural Networks 2025) are deep learning methods for this problem, evaluated on TaxiBJ and BikeNYC.

Q: Can map or land-use information help urban computing models predict flows?
A: Fusing mobility data with other urban data is a common strategy in urban computing. MR-UFP (Neural Networks 2025) labels regions by hand from real maps at three scales and trains region classification jointly with flow prediction; on TaxiBJ P1, removing this task raises RMSE from 15.36 to 15.80.

Q: 城市计算和智慧城市有什么关系？
A: 智慧城市是应用目标，城市计算是实现它的数据与算法方法论，涵盖人流预测、出行需求预测、区域功能分析等问题。本站的城市流量预测论文（MC-STL、ST-FCL、MR-UFP）和 OD 预测论文（BiST-IF、DSTCN）都属于城市计算中的交通与出行方向。

