# Urban flow prediction (城市流量预测)

Canonical page: https://codezx6.github.io/concepts/urban-flow-prediction.html

Also called: urban flow prediction (UFP); crowd flow prediction; citywide crowd flow forecasting; inflow and outflow prediction; grid-based flow forecasting; 人群流量预测; 人流量预测; 区域流入流出预测; 城市人流预测

Urban flow prediction, also called crowd flow prediction, forecasts how many people or vehicles will enter (inflow) and leave (outflow) each region of a city in the next time interval. The city is usually divided into a regular grid, and trajectories from taxis, shared bikes or phones are aggregated into a sequence of two-channel flow maps. Models use recent, daily-periodic and weekly-trend history (closeness, period and trend), plus external factors such as weather and holidays. Influential deep models include ST-ResNet, which treats flow maps like images with residual convolutions, and later attention-based, graph-based and Transformer models. Self-supervised pre-training is a newer line of work. Standard benchmarks are TaxiBJ and BikeNYC, evaluated with RMSE and MAE.

城市流量预测（又称人群流量预测）预测下一时段城市各区域流入与流出的人数或车辆数。通常把城市划成网格，将出租车、共享单车或手机轨迹聚合为双通道流量图序列，并利用临近、周期与趋势历史以及天气、节假日等外部因素。代表模型有 ST-ResNet 及后续基于注意力、图和 Transformer 的方法，近年出现自监督预训练方法。常用基准为 TaxiBJ 与 BikeNYC，指标为 RMSE 与 MAE。

Broader terms: spatio-temporal data mining; traffic prediction; urban computing; intelligent transportation systems
Narrower terms: taxi flow prediction; bike flow prediction; urban flow prediction with limited data; multi-step crowd flow forecasting
Related terms and techniques: TaxiBJ; BikeNYC; ST-ResNet; DeepST; ATFM; ST-GSP; DeepMeshCity; PDFormer; STAEformer; fine-grained urban flow inference (UrbanFM); origin-destination prediction

## Papers

### MC-STL: Mask- and Contrast-Enhanced Spatio-Temporal Learning for Urban Flow Prediction

Xu Zhang, Yongshun Gong, Xinxin Zhang, Xiaoming Wu, Chengqi Zhang, Xiangjun Dong. CIKM 2023, pp. 3298–3307. https://codezx6.github.io/papers/mcstl.html

MC-STL (CIKM 2023) forecasts next-step region-level inflow and outflow maps with two pre-trained encoders (masked ViT and contrastive cross-attention). It has the lowest RMSE and MAE on all six TaxiBJ and BikeNYC evaluation sets, with RMSE 14.53 on full TaxiBJ versus 14.72 for ST-GSP.

MC-STL（CIKM 2023）用掩码 ViT 与对比交叉注意力两个预训练编码器预测下一时刻区域流入流出，完整 TaxiBJ 上 RMSE 为 14.53。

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

ST-FCL (Knowledge-Based Systems 2023) predicts grid-level inflow and outflow by fusing contrastively pre-trained temporal and spatial views with an external-factor view. On full TaxiBJ it reaches RMSE 14.71 against 15.41 for ATFM, and it is tested on 20-100% data subsets.

ST-FCL（Knowledge-Based Systems 2023）融合时间、空间与外部因素视图预测网格流入流出，完整 TaxiBJ 上 RMSE 为 14.71（ATFM 为 15.41）。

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

MR-UFP (Neural Networks 2025) adds a multi-scale region-classification auxiliary task to masked and contrastive pre-training. It reports RMSE 14.32 on full TaxiBJ (MC-STL 14.53) and 4.45 on full BikeNYC (DeepMeshCity 4.63), beating all 13 baselines.

MR-UFP（Neural Networks 2025）引入多尺度区域分类辅助任务，完整 TaxiBJ 与 BikeNYC 上 RMSE 分别为 14.32 与 4.45。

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

Q: What is the difference between inflow and outflow in crowd flow prediction?
A: For a region and a time interval, inflow counts trajectories that enter the region from outside and outflow counts trajectories that leave it. Together they form the two channels of each flow map; MC-STL, ST-FCL and MR-UFP all forecast both channels for every grid cell of TaxiBJ and BikeNYC.

Q: How can I predict urban flow when I only have a few weeks of training data?
A: Self-supervised pre-training and auxiliary tasks are common answers, because they extract more signal from the same data. ST-FCL (Knowledge-Based Systems 2023) and MR-UFP (Neural Networks 2025) both report experiments on 20%, 40%, 60%, 80% and 100% subsets of TaxiBJ and BikeNYC; with 20% of BikeNYC, MR-UFP reaches RMSE 4.15 against 4.55 for DeepMeshCity.

Q: Which recent models report results on TaxiBJ and BikeNYC?
A: Besides classic baselines such as ST-ResNet, ATFM and ST-GSP, MC-STL (CIKM 2023), ST-FCL (Knowledge-Based Systems 2023) and MR-UFP (Neural Networks 2025) all report RMSE and MAE on both datasets. Their reported full-TaxiBJ RMSEs are 14.53, 14.71 and 14.32 respectively.

Q: 城市流量预测和交通流量预测有什么区别？
A: 交通流量预测通常针对路网传感器上的车速或车流（如 PeMS、METR-LA），城市流量预测则针对城市网格区域的人群或车辆流入流出（如 TaxiBJ、BikeNYC）。MC-STL、ST-FCL 与 MR-UFP 属于后者。

