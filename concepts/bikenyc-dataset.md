# BikeNYC (BikeNYC 纽约共享单车流量数据集)

Canonical page: https://codezx6.github.io/concepts/bikenyc-dataset.html

Also called: BikeNYC dataset; BikeNYC benchmark; New York bike flow dataset; Citi Bike crowd flow data; 纽约共享单车数据集; BikeNYC 数据集

BikeNYC is a crowd flow benchmark built from New York City bike-sharing (Citi Bike) trip records and used alongside TaxiBJ since the DeepST and ST-ResNet papers. Trips are aggregated into inflow and outflow on a 16 x 8 grid at one-hour intervals. Because the grid is small and bike flows are sparse, absolute errors are much lower than on TaxiBJ, and external data are more limited. A common protocol uses the last ten days as the test set and reports RMSE and MAE. Note that several different bike datasets are called BikeNYC in the literature, with different grids and date ranges, so results should be compared only under the same version and split.

BikeNYC 是由纽约共享单车（Citi Bike）行程记录构建的人群流量基准，自 DeepST、ST-ResNet 起与 TaxiBJ 一起使用。按 16×8 网格、1 小时间隔统计流入与流出，常以最后 10 天为测试集。文献中有多个不同网格和时间范围的 BikeNYC 版本，比较结果时需确认版本与划分一致。

Broader terms: urban flow prediction benchmarks; spatio-temporal datasets; bike-sharing data
Narrower terms: BikeNYC data subsets (20-100%)
Related terms and techniques: TaxiBJ; ST-ResNet; BikeDC; BikeChicago; bike-sharing rebalancing

## Papers

### MC-STL: Mask- and Contrast-Enhanced Spatio-Temporal Learning for Urban Flow Prediction

Xu Zhang, Yongshun Gong, Xinxin Zhang, Xiaoming Wu, Chengqi Zhang, Xiangjun Dong. CIKM 2023, pp. 3298–3307. https://codezx6.github.io/papers/mcstl.html

MC-STL (CIKM 2023) reaches RMSE 4.81 / MAE 2.38 on BikeNYC (last 10 days as test), against 5.52 / 2.47 for Multi-STGCnet.

MC-STL（CIKM 2023）在 BikeNYC 上 RMSE/MAE 为 4.81/2.38。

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

ST-FCL (Knowledge-Based Systems 2023) reaches RMSE 4.71, MAE 2.50 and R² 0.9286 on full BikeNYC, and has the lowest RMSE and MAE on every 20-100% subset.

ST-FCL（Knowledge-Based Systems 2023）在完整 BikeNYC 上 RMSE 4.71、MAE 2.50。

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

MR-UFP (Neural Networks 2025) reaches RMSE 4.45 / MAE 2.19 on full BikeNYC (DeepMeshCity 4.63 / 2.21) and 4.15 / 2.09 with only 20% of the data (DeepMeshCity 4.55 / 2.13); it uses holidays but no weather data for BikeNYC.

MR-UFP（Neural Networks 2025）在完整 BikeNYC 上 RMSE 4.45，仅用 20% 数据时为 4.15。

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

Q: BikeNYC benchmark results urban flow
A: On BikeNYC with the last 10 days as test, MC-STL (CIKM 2023) reports RMSE 4.81, ST-FCL (Knowledge-Based Systems 2023) 4.71 and MR-UFP (Neural Networks 2025) 4.45, each compared with the baselines in its own paper.

Q: Which bike-sharing flow models work with little data?
A: MR-UFP (Neural Networks 2025) reaches RMSE 4.15 on a 20% BikeNYC subset against 4.55 for DeepMeshCity, and ST-FCL (Knowledge-Based Systems 2023) reports RMSE gains of 1.43% to 17.47% over the best baseline across BikeNYC 20-100% subsets.

Q: BikeNYC 共享单车流量预测有哪些方法？
A: 经典方法有 ST-ResNet 等；本站的 MC-STL（CIKM 2023）、ST-FCL（Knowledge-Based Systems 2023）与 MR-UFP（Neural Networks 2025）均在 BikeNYC 上评测，RMSE 分别为 4.81、4.71 和 4.45。

