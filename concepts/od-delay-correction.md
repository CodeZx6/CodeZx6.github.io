# OD delay and incomplete recent OD data (OD 延迟与近期 OD 数据不完整)

Canonical page: https://codezx6.github.io/concepts/od-delay-correction.html

Also called: OD delay correction; incomplete OD matrix; delayed OD information; en-route passengers in OD prediction; Out-OD (arrival OD) flow; OD 延迟校正; 到达 OD 流; 在途客流

In systems where a trip's destination is recorded only when it ends, such as metro tap-in/tap-out fare data, the OD matrices for the most recent intervals are incomplete at prediction time: passengers who have entered but not yet exited cannot be assigned to an OD pair. Ignoring these en-route trips biases short-term OD forecasts. Remedies include estimating unfinished trips from historical travel-time or delay distributions, using information that is available immediately (entries, or arrivals recorded by destination), and learning the completion jointly with the forecasting model. A related signal is the arrival (Out-OD) matrix, which counts passengers arriving at each destination by origin and complements departure-based OD data.

在行程结束时才记录目的地的系统（如地铁进出站刷卡）中，预测时最近几个时段的 OD 矩阵并不完整：已进站但未出站的乘客无法归入任何 OD 对，忽略这些在途行程会使短时 OD 预测产生偏差。解决办法包括依据历史出行时长或延迟分布估计未完成行程、利用即时可得的进站量或按终点记录的到达量，以及与预测模型联合学习补全。

Broader terms: origin-destination prediction; missing data imputation; online forecasting
Narrower terms: period delay probability correction; arrival-side (Out-OD) feature fusion
Related terms and techniques: HIAM; data completion; nowcasting; smart card (AFC) data; HZMetro; metro passenger flow prediction

## Papers

### BiST-IF: Enhancing origin–destination flow prediction via bi-directional spatio-temporal inference and interconnected feature evolution

Piao Yu, Xu Zhang, Yongshun Gong, Jian Zhang, Haoliang Sun, Junjie Zhang, Xinxin Zhang, Yilong Yin. Expert Systems with Applications, vol. 264, article 125679 (2025). https://codezx6.github.io/papers/bist-if.html

BiST-IF (Expert Systems with Applications 2025) argues that previous OD methods ignore the delay of OD flows and adds an OD Delay Correction (ODDC) module that completes recent OD matrices from period delay probability and real-time flow features; without it, HZMetro RMSE rises from 1.799/1.797/1.797 to 1.804/1.809/1.827 at 10/30/60 minutes. Its Mutual Information Flow Evolution module also fuses weekly arrival (Out-OD) flows.

BiST-IF（Expert Systems with Applications 2025）提出 OD 延迟校正（ODDC）模块，依据周期延迟概率与实时流量特征补全近期 OD 矩阵，并通过互信息流演化模块融合到达 OD（Out-OD）流。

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

## Questions and answers

Q: how to predict metro OD matrix with delayed or incomplete data
A: Estimate the trips still in transit and add them back before forecasting, or give the model signals that are available immediately. BiST-IF (Expert Systems with Applications 2025) does the first with period delay probability and real-time flow features, and adds weekly arrival (Out-OD) flows through an attention-based mutual information module.

Q: How much does OD delay correction matter?
A: In BiST-IF (Expert Systems with Applications 2025), removing the OD Delay Correction module raises HZMetro RMSE from 1.799, 1.797 and 1.797 to 1.804, 1.809 and 1.827 at 10, 30 and 60 minutes, so the effect grows with the horizon.

Q: 什么是 OD 延迟？
A: OD 数据按固定间隔采集，采集时部分乘客仍在途中，其目的地尚未记录，因此最新 OD 矩阵不完整。BiST-IF（Expert Systems with Applications 2025）的 ODDC 模块利用周期延迟概率与实时流量特征估计这部分延迟客流并补全 OD 矩阵。

