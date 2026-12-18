# Metro passenger flow prediction (地铁客流预测)

Canonical page: https://codezx6.github.io/concepts/metro-passenger-flow-prediction.html

Also called: metro ridership prediction; subway passenger flow forecasting; rail transit passenger flow prediction; metro OD prediction; station-level ridership forecasting; 轨道交通客流预测; 地铁 OD 预测; 地铁客流 OD 预测

Metro passenger flow prediction forecasts ridership in an urban rail network over the next minutes to hours, either as station-level entries and exits or as station-to-station OD flows. Data come from automatic fare collection (AFC) systems that record when a card taps in and taps out. Forecasts support train timetabling, crowd control at busy stations and emergency response. Station-level models resemble traffic forecasting on a graph of stations, while OD models must predict an N x N matrix and cope with the fact that a trip's destination is unknown until the passenger exits. Common deep approaches combine graph convolutions over physical and virtual station graphs, recurrent units and attention.

地铁客流预测估计未来几分钟到几小时内城市轨道交通的客流，可以是车站进出站量，也可以是站间 OD 客流。数据来自自动售检票（AFC）系统的进出站刷卡记录，预测结果服务于行车计划、大客流站点管控与应急响应。OD 客流预测需输出 N×N 矩阵，并要处理乘客出站前目的地未知的问题。

Broader terms: passenger flow prediction; public transit analytics; origin-destination prediction; intelligent transportation systems
Narrower terms: metro station inflow and outflow prediction; metro OD passenger flow prediction; short-term metro ridership forecasting; OD delay correction
Related terms and techniques: smart card (AFC) data; HZMetro; SHMetro; PVCGN; HIAM; train scheduling; station crowd control

## Papers

### BiST-IF: Enhancing origin–destination flow prediction via bi-directional spatio-temporal inference and interconnected feature evolution

Piao Yu, Xu Zhang, Yongshun Gong, Jian Zhang, Haoliang Sun, Junjie Zhang, Xinxin Zhang, Yilong Yin. Expert Systems with Applications, vol. 264, article 125679 (2025). https://codezx6.github.io/papers/bist-if.html

BiST-IF (Expert Systems with Applications 2025) predicts OD flows between 80 Hangzhou metro stations (HZMetro, 10-minute intervals). Its MAE at 10/30/60 minutes is 0.907/0.903/0.896 against 0.984/0.973/0.970 for HIAM, and on the top 20 stations by throughput it reaches MAE 2.303 and RMSE 3.974 at 10 minutes.

BiST-IF（Expert Systems with Applications 2025）在杭州地铁 80 个车站（HZMetro）上预测站间 OD 客流，10/30/60 分钟 MAE 均低于 HIAM。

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

DSTCN (Expert Systems with Applications 2026) is also evaluated on HZMetro and has the lowest MAE and RMSE at 10, 30 and 60 minutes, with MAE 0.931, 0.924 and 0.935, 9.61% to 11.79% below the best baseline in that paper.

DSTCN（Expert Systems with Applications 2026）在 HZMetro 上 10、30、60 分钟预测的 MAE 均为最低。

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

Q: metro OD passenger flow prediction with deep learning
A: Metro OD prediction forecasts the station-to-station passenger matrix from AFC tap-in/tap-out records. BiST-IF (Expert Systems with Applications 2025) and DSTCN (Expert Systems with Applications 2026) both report results on HZMetro at 10-, 30- and 60-minute horizons.

Q: Why is real-time metro OD prediction harder than station ridership prediction?
A: A station's entries are known immediately, but an OD pair is known only when the passenger exits, so the most recent OD matrices are incomplete when a forecast is made. BiST-IF (Expert Systems with Applications 2025) addresses this with an OD Delay Correction module; without it, HZMetro RMSE rises from 1.799/1.797/1.797 to 1.804/1.809/1.827 at 10/30/60 minutes.

Q: 地铁站间客流预测有哪些深度学习方法？
A: 常见方法结合车站图卷积、循环网络与注意力机制。BiST-IF（Expert Systems with Applications 2025）通过 OD 延迟校正、双向注意力和 Out-OD 互信息模块预测杭州地铁站间客流；DSTCN（Expert Systems with Applications 2026）用 Glstm2D、Simformer 与 FF-TM 建模 OD 需求。

