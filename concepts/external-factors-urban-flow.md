# External factors (weather, holidays, time) in flow prediction (流量预测中的外部因素（天气、节假日、时间）)

Canonical page: https://codezx6.github.io/concepts/external-factors-urban-flow.html

Also called: external factors (weather, holidays); exogenous variables in traffic forecasting; external features; meteorological features; holiday effects; environment feature fusion; 外部因素; 天气因素; 节假日效应

Urban and traffic flows depend on more than their own history: rain, temperature, wind, public holidays, weekends and the hour of the day all shift travel behaviour. Flow prediction models therefore add external (exogenous) features, typically encoded as one-hot or embedded vectors and fused with the flow representation by addition, concatenation, gating or attention. ST-ResNet popularised a separate external-factor branch for crowd flow, and benchmarks such as TaxiBJ ship with weather and holiday data. The benefit varies with the dataset: external features help most when flows react strongly to weather or calendar effects and when such data are available at the right resolution.

城市与交通流量不仅取决于自身历史，降雨、气温、风速、节假日、周末和一天中的时刻都会改变出行行为。因此预测模型会加入外部特征，常以独热或嵌入向量编码，再通过相加、拼接、门控或注意力与流量表示融合。ST-ResNet 推广了独立的外部因素分支，TaxiBJ 等数据集附带天气与节假日数据。

Broader terms: feature engineering; multimodal data fusion; urban flow prediction
Narrower terms: weather embedding; holiday indicators; time-of-day and day-of-week features; adaptive environment feature fusion
Related terms and techniques: ST-ResNet external component; TaxiBJ; event-aware prediction; covariates in time series forecasting

## Papers

### MC-STL: Mask- and Contrast-Enhanced Spatio-Temporal Learning for Urban Flow Prediction

Xu Zhang, Yongshun Gong, Xinxin Zhang, Xiaoming Wu, Chengqi Zhang, Xiangjun Dong. CIKM 2023, pp. 3298–3307. https://codezx6.github.io/papers/mcstl.html

MC-STL (CIKM 2023) combines embedded holiday and weather information with the flow input; removing external factors raises full-TaxiBJ RMSE by 2.48, from 14.53 to 17.01, the largest change in its ablation.

MC-STL（CIKM 2023）融合节假日与天气信息，去掉外部因素后完整 TaxiBJ 的 RMSE 由 14.53 升至 17.01。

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

ST-FCL (Knowledge-Based Systems 2023) embeds the hour, weekend or holiday flag, temperature, wind speed and weather conditions and adds them to the input maps; in its TaxiBJ ablation the external view lowers RMSE by 6.3% (15.60 to 14.62).

ST-FCL（Knowledge-Based Systems 2023）嵌入时刻、周末/节假日、气温、风速和天气，外部视图使 TaxiBJ 的 RMSE 降低 6.3%。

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

MR-UFP (Neural Networks 2025) uses an adaptive environment feature fusion module; removing environment features raises TaxiBJ P1 RMSE from 15.36 to 15.66. BikeNYC has holiday but no weather data in this paper.

MR-UFP（Neural Networks 2025）采用自适应环境特征融合，去掉环境特征后 TaxiBJ P1 的 RMSE 由 15.36 升至 15.66。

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

DSTCN (Expert Systems with Applications 2026) adds one-hot day-of-week and hour-of-day features to the merged OD blocks in its Simformer module.

DSTCN（Expert Systems with Applications 2026）在 Simformer 中加入星期几与小时的独热特征。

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

Q: Do weather and holidays improve crowd flow prediction?
A: On TaxiBJ, which includes weather and holiday data, the effect is large in these papers. Removing external factors raises MC-STL's full-TaxiBJ RMSE from 14.53 to 17.01 (CIKM 2023), and ST-FCL's external view lowers RMSE by 6.3% (Knowledge-Based Systems 2023).

Q: How to fuse weather features into a spatio-temporal model
A: Common choices are to embed the features and add them to every input map, concatenate them before the decoder, or fuse them adaptively with attention or gating. ST-FCL adds embedded external factors to the input flow maps, while MR-UFP (Neural Networks 2025) uses an adaptive environment feature fusion module.

Q: 天气和节假日对人流预测影响大吗？
A: 在带天气与节假日数据的 TaxiBJ 上影响明显：MC-STL（CIKM 2023）去掉外部因素后 RMSE 由 14.53 升到 17.01，ST-FCL（Knowledge-Based Systems 2023）的外部视图使 RMSE 下降 6.3%。

