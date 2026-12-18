# HZMetro (HZMetro 杭州地铁客流数据集)

Canonical page: https://codezx6.github.io/concepts/hzmetro-dataset.html

Also called: HZMetro dataset; Hangzhou metro dataset; Hangzhou metro OD data; HZMetro OD; 杭州地铁数据集; 杭州地铁客流数据

HZMetro is a metro ridership dataset from Hangzhou, China, derived from automatic fare collection records of 80 metro stations in January 2019 that were released on the Alibaba Tianchi platform. Records of passengers tapping in and out are aggregated into station inflow and outflow series and into station-to-station OD matrices at short intervals. It is used, together with the Shanghai SHMetro data, in metro ridership and OD prediction research, for example by PVCGN. Because each record links an entry and an exit station, HZMetro supports OD prediction, and its short time span makes data efficiency and short-horizon accuracy important.

HZMetro 是杭州地铁客流数据集，来自阿里天池平台发布的 2019 年 1 月 80 个地铁站的自动售检票记录。进出站刷卡记录被聚合为车站进出站序列与站间 OD 矩阵，常与上海 SHMetro 一起用于地铁客流与 OD 预测研究。每条记录关联进站与出站站点，因此可用于 OD 预测。

Broader terms: metro ridership datasets; spatio-temporal datasets; smart card (AFC) data
Narrower terms: HZMetro OD matrices; HZMetro station inflow and outflow
Related terms and techniques: SHMetro; PVCGN; HIAM; NYC-TOD; metro passenger flow prediction

## Papers

### BiST-IF: Enhancing origin–destination flow prediction via bi-directional spatio-temporal inference and interconnected feature evolution

Piao Yu, Xu Zhang, Yongshun Gong, Jian Zhang, Haoliang Sun, Junjie Zhang, Xinxin Zhang, Yilong Yin. Expert Systems with Applications, vol. 264, article 125679 (2025). https://codezx6.github.io/papers/bist-if.html

BiST-IF (Expert Systems with Applications 2025) uses HZMetro (80 stations, 1-25 January 2019, 10-minute intervals) and reaches MAE 0.907/0.903/0.896 and RMSE 1.799/1.797/1.797 at 10/30/60 minutes, against HIAM's 0.984/0.973/0.970 and 1.941/1.937/1.940.

BiST-IF（Expert Systems with Applications 2025）在 HZMetro 上 10/30/60 分钟 MAE 为 0.907/0.903/0.896。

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

DSTCN (Expert Systems with Applications 2026) describes HZMetro as about 58 million transaction records from 80 stations, aggregated in 10-minute intervals between 6:00 and 24:00, and reaches MAE 0.931/0.924/0.935 at 10/30/60 minutes.

DSTCN（Expert Systems with Applications 2026）在 HZMetro 上 10/30/60 分钟 MAE 为 0.931/0.924/0.935。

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

Q: HZMetro OD prediction 10 30 60 minutes results
A: BiST-IF (Expert Systems with Applications 2025) reports MAE 0.907, 0.903 and 0.896 at 10, 30 and 60 minutes, and DSTCN (Expert Systems with Applications 2026) reports 0.931, 0.924 and 0.935. The two papers use their own baselines and preprocessing, and neither includes the other as a baseline, so the numbers are not a head-to-head comparison.

Q: Where does the HZMetro dataset come from?
A: It comes from Hangzhou metro fare collection records released on the Alibaba Tianchi platform. DSTCN (Expert Systems with Applications 2026) describes it as about 58 million transactions from 80 stations between 1 and 25 January 2019.

Q: 杭州地铁 HZMetro 数据集有多少个站？
A: 80 个站。BiST-IF 与 DSTCN 使用的是 2019 年 1 月 1 日至 25 日、10 分钟间隔的数据，用于站间 OD 客流预测。

