# Taxi and ride-hailing OD demand prediction (出租车与网约车 OD 需求预测)

Canonical page: https://codezx6.github.io/concepts/taxi-od-demand-prediction.html

Also called: taxi demand prediction; taxi OD demand prediction; ride-hailing demand forecasting; online car-hailing OD demand; mobility-on-demand demand prediction; passenger demand modeling; 出租车需求预测; 网约车需求预测; 打车需求预测

Taxi and ride-hailing demand prediction forecasts how many trip requests will arise in each zone, and in the OD variant between each pair of zones, in the next interval. Platforms use such forecasts to reposition idle vehicles, set dispatch policies and balance supply and demand. Zone-level demand can be modelled like crowd flow, but OD demand requires predicting the destination as well, which makes the target an N x N matrix that is sparse and dominated by a few busy pairs. Public research mostly relies on New York City Taxi and Limousine Commission trip records aggregated over taxi zones, because ride-hailing data are rarely released. Models range from CNN-LSTM hybrids for zone demand to graph and attention networks for OD demand.

出租车与网约车需求预测估计下一时段各区域、以及（OD 形式下）各区域对之间的打车需求，平台据此调度空车、制定派单策略、平衡供需。OD 需求需要同时预测目的地，目标是稀疏且由少数热门区域对主导的 N×N 矩阵。由于网约车数据少有公开，研究多使用纽约 TLC 出租车行程记录按出租车分区聚合。

Broader terms: origin-destination prediction; travel demand forecasting; mobility on demand
Narrower terms: zone-to-zone taxi OD demand; next-hour OD demand forecasting; OD prediction for high-demand areas
Related terms and techniques: NYC-TOD; NYC TLC trip records; GEML; CMOD; DMVST-Net; vehicle dispatch; supply-demand balancing; fleet management

## Papers

### DSTCN: Exploiting dynamic spatio-temporal correlations for origin-destination demand prediction

Yongshun Gong, Piao Yu, Xu Zhang, Xinxin Zhang, Xiushan Nie, Haoliang Sun. Expert Systems with Applications, vol. 299, article 130095 (2026). https://codezx6.github.io/papers/dstcn.html

DSTCN (Expert Systems with Applications 2026) forecasts next-hour OD demand between 69 Manhattan taxi zones on NYC-TOD2018 and NYC-TOD2019, built from yellow-taxi trip records. On the OD submatrix of the 20 stations with the highest departure demand it reaches MAE/RMSE 4.952/7.752 (2018) and 4.326/6.879 (2019), better than the best baselines.

DSTCN（Expert Systems with Applications 2026）在纽约曼哈顿 69 个出租车分区的 NYC-TOD2018/2019 上预测下一小时 OD 需求。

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

### BiST-IF: Enhancing origin–destination flow prediction via bi-directional spatio-temporal inference and interconnected feature evolution

Piao Yu, Xu Zhang, Yongshun Gong, Jian Zhang, Haoliang Sun, Junjie Zhang, Xinxin Zhang, Yilong Yin. Expert Systems with Applications, vol. 264, article 125679 (2025). https://codezx6.github.io/papers/bist-if.html

BiST-IF (Expert Systems with Applications 2025) is also evaluated on NYC-TOD2018 (yellow taxis in 69 Manhattan areas, 30-minute intervals, February to April 2018), with MAE 1.010/1.018/1.025 at 30/60/120 minutes.

BiST-IF（Expert Systems with Applications 2025）在 NYC-TOD2018（30 分钟间隔）上评测出租车 OD 流量预测。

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

Q: NYC taxi OD demand prediction model
A: Most NYC taxi OD studies aggregate TLC yellow-taxi trips into a zone-to-zone matrix per interval. DSTCN (Expert Systems with Applications 2026) reaches MAE 1.469 on NYC-TOD2018 and 1.273 on NYC-TOD2019 for next-hour prediction; BiST-IF (Expert Systems with Applications 2025) reports results on a 30-minute NYC-TOD2018 setting.

Q: Do these papers use ride-hailing (Uber or DiDi) data?
A: No. Both BiST-IF and DSTCN evaluate on New York yellow-taxi OD data (NYC-TOD) and on Hangzhou metro data (HZMetro). DSTCN motivates OD demand prediction with dynamic vehicle dispatch, which also applies to ride-hailing, but no ride-hailing dataset is used.

Q: How do models handle the few very busy OD pairs?
A: Busy pairs dominate errors, so papers often report results on high-demand submatrices separately. DSTCN evaluates the OD submatrix of the 20 stations with the highest departure demand and improves MAE and RMSE by 4.48% and 5.75% on NYC-TOD2018 over the best baselines.

Q: 网约车 OD 需求预测有哪些公开数据集？
A: 网约车数据很少公开，研究多用纽约 TLC 出租车行程记录构建的 OD 数据集，例如 NYC-TOD2018 与 NYC-TOD2019。DSTCN（Expert Systems with Applications 2026）和 BiST-IF（Expert Systems with Applications 2025）都使用了 NYC-TOD 数据。

