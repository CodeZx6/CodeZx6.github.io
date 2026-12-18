# TaxiBJ (TaxiBJ 北京出租车流量数据集)

Canonical page: https://codezx6.github.io/concepts/taxibj-dataset.html

Also called: TaxiBJ dataset; TaxiBJ benchmark; Beijing taxi crowd flow dataset; TaxiBJ P1-P4; 北京出租车数据集; TaxiBJ 数据集

TaxiBJ is a crowd flow benchmark built from Beijing taxi GPS trajectories and released with ST-ResNet (Zhang, Zheng and Qi, AAAI 2017). The city is divided into a 32 x 32 grid, and every 30 minutes each cell gets an inflow and an outflow value, giving two-channel flow maps. The data cover four periods between July 2013 and April 2016, usually called P1 to P4, and come with meteorological data and holiday information as external factors. A common protocol uses the last four weeks as the test set and reports RMSE and MAE. It remains the most widely used benchmark for grid-based urban flow prediction, together with BikeNYC.

TaxiBJ 是由北京出租车 GPS 轨迹构建的人群流量基准，随 ST-ResNet（AAAI 2017）发布。城市被划为 32×32 网格，每 30 分钟统计每格的流入与流出，形成双通道流量图；覆盖 2013 年 7 月至 2016 年 4 月的四个时段（P1–P4），并附带天气与节假日数据。常以最后四周为测试集，报告 RMSE 与 MAE。

Broader terms: urban flow prediction benchmarks; spatio-temporal datasets; traffic datasets
Narrower terms: TaxiBJ P1; TaxiBJ P2; TaxiBJ P3; TaxiBJ P4
Related terms and techniques: BikeNYC; ST-ResNet; TaxiNYC; BikeDC; external factors (weather, holidays)

## Papers

### MC-STL: Mask- and Contrast-Enhanced Spatio-Temporal Learning for Urban Flow Prediction

Xu Zhang, Yongshun Gong, Xinxin Zhang, Xiaoming Wu, Chengqi Zhang, Xiangjun Dong. CIKM 2023, pp. 3298–3307. https://codezx6.github.io/papers/mcstl.html

MC-STL (CIKM 2023) evaluates on TaxiBJ P1-P4 and the full set; on full TaxiBJ (last 28 days as test) it reaches RMSE 14.53 / MAE 8.70 against 14.72 / 8.79 for ST-GSP.

MC-STL（CIKM 2023）在完整 TaxiBJ 上 RMSE/MAE 为 14.53/8.70。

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

ST-FCL (Knowledge-Based Systems 2023) reaches RMSE 14.71, MAE 8.85 and R² 0.9806 on full TaxiBJ (ATFM 15.41 / 9.18), and also reports 20-100% subsets of each period.

ST-FCL（Knowledge-Based Systems 2023）在完整 TaxiBJ 上 RMSE 14.71、MAE 8.85、R² 0.9806。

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

MR-UFP (Neural Networks 2025) reaches RMSE 14.32 / MAE 8.56 on full TaxiBJ against 14.53 / 8.70 for MC-STL, and releases hand-labeled region classes for TaxiBJ (2/5/142 at three scales).

MR-UFP（Neural Networks 2025）在完整 TaxiBJ 上 RMSE/MAE 为 14.32/8.56，并公开 TaxiBJ 区域标签。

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

Q: TaxiBJ RMSE results
A: Results depend on the split; on the full set with the last 28 days as test, MC-STL (CIKM 2023) reports RMSE 14.53, ST-FCL (Knowledge-Based Systems 2023) 14.71, and MR-UFP (Neural Networks 2025) 14.32, each against the baselines in its own paper.

Q: What are TaxiBJ P1, P2, P3 and P4?
A: They are the four separate time periods in TaxiBJ, between July 2013 and April 2016, often evaluated separately as well as together. MC-STL reports all four plus the full set, and ST-FCL and MR-UFP also test 20-100% subsets of each period.

Q: TaxiBJ 数据集是什么？
A: TaxiBJ 是北京出租车人群流量数据集，32×32 网格、30 分钟间隔，分 P1–P4 四个时段并附天气与节假日数据，是城市流量预测最常用的基准。MC-STL、ST-FCL、MR-UFP 都在 TaxiBJ 上评测。

