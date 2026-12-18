# Intelligent transportation systems (智能交通系统)

Canonical page: https://codezx6.github.io/concepts/intelligent-transportation-systems.html

Also called: ITS; intelligent transport systems; smart transportation; traffic prediction; transportation data science; 智能交通; 交通预测; 交通大数据

Intelligent transportation systems (ITS) apply sensing, communication, data analysis and control to make transport networks safer, more efficient and more sustainable. Data-driven ITS research centres on prediction: forecasting traffic speed and volume on road sensors, crowd inflow and outflow in city regions, passenger flow at transit stations and origin-destination travel demand, so that operators can manage congestion, schedule services and dispatch vehicles in advance. Early methods used statistical models such as historical averages, ARIMA and Kalman filters; current methods are mostly deep spatio-temporal models built from recurrent networks, temporal convolutions, graph neural networks and attention or Transformer layers, often trained on public benchmarks such as PeMS, METR-LA, TaxiBJ or metro smart-card data.

智能交通系统（ITS）综合运用感知、通信、数据分析与控制技术，使交通更安全、高效、可持续。数据驱动的 ITS 研究以预测为核心：预测路段速度与流量、城市区域人流流入流出、车站客流和起讫点出行需求，以便提前疏导拥堵、调度运力。方法从历史均值、ARIMA 等统计模型发展到基于循环网络、时序卷积、图神经网络与 Transformer 的深度时空模型。

Broader terms: transportation engineering; urban computing; cyber-physical systems; artificial intelligence
Narrower terms: traffic flow forecasting; urban flow prediction; origin-destination prediction; metro passenger flow prediction; travel demand forecasting; traffic management; vehicle dispatch
Related terms and techniques: spatio-temporal data mining; PeMS; METR-LA; PEMS-BAY; STGCN; DCRNN; Graph WaveNet; smart card (AFC) data; ride-hailing

## Papers

### MC-STL: Mask- and Contrast-Enhanced Spatio-Temporal Learning for Urban Flow Prediction

Xu Zhang, Yongshun Gong, Xinxin Zhang, Xiaoming Wu, Chengqi Zhang, Xiangjun Dong. CIKM 2023, pp. 3298–3307. https://codezx6.github.io/papers/mcstl.html

MC-STL (CIKM 2023) describes urban flow prediction as a critical mission of intelligent transportation systems and proposes mask- and contrast-enhanced spatio-temporal pre-training for it.

MC-STL（CIKM 2023）将城市流量预测视为智能交通系统的关键任务。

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

MR-UFP (Neural Networks 2025) treats urban flow prediction as a key component of ITS, aimed at optimising routes and resource allocation.

MR-UFP（Neural Networks 2025）将城市流量预测作为 ITS 的关键组成部分，服务于路线优化与资源分配。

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

BiST-IF (Expert Systems with Applications 2025) predicts inter-station passenger OD flows for intelligent transport systems, correcting delayed OD data and using arrival (Out-OD) flows.

BiST-IF（Expert Systems with Applications 2025）为智能交通系统预测站间 OD 客流。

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

DSTCN (Expert Systems with Applications 2026) calls OD demand prediction fundamental to ITS, enabling real-time traffic management, dynamic vehicle dispatch and resource allocation.

DSTCN（Expert Systems with Applications 2026）认为 OD 需求预测是 ITS 的基础，支撑实时交通管理与动态车辆调度。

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

Q: deep learning traffic prediction ITS papers 2025
A: Recent ITS prediction work spans road traffic, grid-level urban flow and OD demand. On this site, MR-UFP (Neural Networks 2025) and BiST-IF (Expert Systems with Applications 2025) were published in 2025, and DSTCN (Expert Systems with Applications 2026) appeared online in October 2025.

Q: What prediction tasks do intelligent transportation systems need?
A: Operators need forecasts of road traffic, regional inflow and outflow, station ridership and origin-destination demand. MC-STL, ST-FCL and MR-UFP forecast regional inflow and outflow on city grids, while BiST-IF and DSTCN forecast OD matrices for the Hangzhou metro and New York taxis.

Q: 智能交通系统中的 OD 预测有什么用？
A: OD 预测告诉运营方未来一段时间内从每个起点到每个终点有多少出行，可用于列车与车辆调度、站内客流管控和资源分配。BiST-IF（Expert Systems with Applications 2025）与 DSTCN（Expert Systems with Applications 2026）分别在杭州地铁和纽约出租车数据上研究这一问题。

