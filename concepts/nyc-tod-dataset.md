# NYC-TOD (New York taxi OD demand) (NYC-TOD 纽约出租车 OD 需求数据集)

Canonical page: https://codezx6.github.io/concepts/nyc-tod-dataset.html

Also called: NYC-TOD; NYC-TOD2018; NYC-TOD2019; NYC taxi OD dataset; Manhattan taxi OD demand; NYC TLC yellow taxi OD; 纽约出租车 OD 数据集; 纽约出租车数据

NYC-TOD refers to taxi origin-destination demand matrices built from the public New York City Taxi and Limousine Commission (TLC) yellow-taxi trip records. Each trip's pickup and drop-off taxi zones are counted per time interval, giving a zone-to-zone OD matrix sequence; the versions used here cover 69 zones in Manhattan, labelled by year (2018, 2019). Because the raw records are public, different papers build the matrices with different date ranges and intervals, so results are comparable only within the same preprocessing. The data are sparse, with demand concentrated on a small number of busy zone pairs.

NYC-TOD 指由纽约出租车与豪华轿车委员会（TLC）公开的黄色出租车行程记录构建的 OD 需求矩阵：按时段统计上下车出租车分区，得到分区间 OD 矩阵序列；这里使用的版本覆盖曼哈顿 69 个分区，按年份分为 2018、2019。不同论文的时间范围与间隔不同，只有在相同预处理下结果才可比。

Broader terms: taxi demand datasets; spatio-temporal datasets; origin-destination datasets
Narrower terms: 2018 version (Manhattan, 69 zones); 2019 version (Manhattan, 69 zones)
Related terms and techniques: NYC TLC trip records; HZMetro; taxi OD demand prediction; GEML; CMOD

## Papers

### BiST-IF: Enhancing origin–destination flow prediction via bi-directional spatio-temporal inference and interconnected feature evolution

Piao Yu, Xu Zhang, Yongshun Gong, Jian Zhang, Haoliang Sun, Junjie Zhang, Xinxin Zhang, Yilong Yin. Expert Systems with Applications, vol. 264, article 125679 (2025). https://codezx6.github.io/papers/bist-if.html

BiST-IF (Expert Systems with Applications 2025) uses NYC-TOD2018 with yellow taxis in 69 Manhattan areas from 1 February to 30 April 2018 at 30-minute intervals, and lowers MAE and RMSE by an average of 5.77% and 2.33% relative to the best baseline.

BiST-IF（Expert Systems with Applications 2025）使用 2018 年 2 月至 4 月、30 分钟间隔的 NYC-TOD2018。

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

DSTCN (Expert Systems with Applications 2026) uses NYC-TOD2018 and NYC-TOD2019, 69 Manhattan zones aggregated hourly over the full years, and reaches MAE/RMSE 1.469/3.284 and 1.273/2.909, 3.04% to 4.56% below the best of 12 baselines (p < .001).

DSTCN（Expert Systems with Applications 2026）使用按小时聚合的全年 NYC-TOD2018 与 NYC-TOD2019。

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

Q: NYC-TOD2018 vs NYC-TOD2019
A: They are the 2018 and 2019 versions of Manhattan yellow-taxi OD demand. DSTCN (Expert Systems with Applications 2026) evaluates on both at hourly resolution, with MAE 1.469 on 2018 and 1.273 on 2019.

Q: Are NYC-TOD2018 results comparable across papers?
A: Only if the preprocessing matches. BiST-IF (Expert Systems with Applications 2025) uses February to April 2018 at 30-minute intervals, while DSTCN (Expert Systems with Applications 2026) uses the full year at hourly intervals, so their NYC-TOD2018 numbers should not be compared directly.

Q: 纽约出租车 OD 需求数据集有哪些？
A: 常用 NYC-TOD2018 与 NYC-TOD2019，由 TLC 黄色出租车行程记录构建，覆盖曼哈顿 69 个分区。DSTCN（Expert Systems with Applications 2026）同时使用这两个版本，BiST-IF（Expert Systems with Applications 2025）使用 NYC-TOD2018。

