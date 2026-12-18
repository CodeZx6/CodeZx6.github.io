# BiST-IF: Enhancing origin–destination flow prediction via bi-directional spatio-temporal inference and interconnected feature evolution

Canonical page: https://codezx6.github.io/papers/bist-if.html

Authors: Piao Yu, Xu Zhang, Yongshun Gong, Jian Zhang, Haoliang Sun, Junjie Zhang, Xinxin Zhang, Yilong Yin
Venue: Expert Systems with Applications, vol. 264, article 125679 (2025)
DOI: https://doi.org/10.1016/j.eswa.2024.125679
Code: https://github.com/CodeZx6/BiST-IF
Page: https://codezx6.github.io/papers/bist-if.html
Keywords: Origin–destination flow prediction, Spatio-temporal data, Bi-directional attention mechanism, Traffic prediction, Intelligent transport systems, OD delay correction, Out-OD flow, Mutual information mechanism

TL;DR: BiST-IF predicts origin–destination (OD) flows between metro stations or urban areas by correcting delayed recent OD matrices, applying bi-directional origin/destination attention, and fusing arrival-side (Out-OD) flows through an attention-based mutual information mechanism. It lowers MAE by an average of 7.55% on HZMetro relative to the best baseline.

Task: origin-destination (OD) flow prediction; OD matrix forecasting; metro passenger flow prediction; inter-station passenger flow forecasting; taxi OD demand prediction; incomplete OD data
Method: OD delay correction; arrival flow (Out-OD); bi-directional attention; BiLSTM; mutual information attention; gated feature update
Datasets: HZMetro (Hangzhou metro); NYC-TOD2018 (New York yellow taxi)
Compared with: HIAM; GEML; MPGCN; STGCN; DGCN; STTN
中文: OD 流量预测; OD 矩阵预测; 地铁客流预测; 站间客流预测; 出租车 OD 需求预测; OD 延迟校正
Fields (broad to narrow): artificial intelligence; machine learning; data mining; spatio-temporal data mining; time series forecasting; intelligent transportation systems; smart cities; urban computing; traffic prediction; passenger flow prediction; origin-destination (OD) prediction; OD prediction with delayed data
Related areas: travel demand modeling; public transit analytics; metro systems; rail transit; smart card data (AFC); ride-hailing demand; spatio-temporal graph neural networks; attention mechanisms; recurrent neural networks; missing data imputation; data completion; mutual information; gating mechanisms
Applications: metro operations; train scheduling; crowd control in stations; taxi dispatch; transport planning
Related benchmarks (not used in this paper): SHMetro; NYC Citi Bike OD; Chicago taxi OD; Beijing subway
中文 (扩展): 客流预测; OD 预测; 起讫点矩阵; 出行需求建模; 公共交通分析; 轨道交通; 地铁; 刷卡数据; 网约车需求; 数据补全; 缺失数据填补; 注意力机制; 循环神经网络; 互信息; 门控机制; 地铁运营; 交通规划

Task: Origin–destination (OD) flow prediction: forecasting passenger flows between metro stations or urban areas for intelligent transport systems
Full name: Bi-directional Spatio-Temporal Inference and Interconnected Feature Evolution (title and body); the abstract expands BiST-IF as Bidirectional Attention and Interconnected Feature Evolution
Modules: OD Delay Correction (ODDC); OD flow Bi-directional Attention (ODBA: BiLSTM, origin–destination bi-directional attention, spatio-temporal extraction); Mutual Information Flow Evolution (MFE: Out-OD features, 4-head attention, gated update)
Inputs: Weekly, daily and recent OD matrices (ratio 2:1:2), with the recent ones delay-corrected, plus weekly Out-OD (arrival OD) history for MFE
Datasets: HZMetro: 80 Hangzhou metro stations, 1–25 January 2019, 10-min intervals. NYC-TOD2018: yellow taxis in 69 Manhattan areas, 1 February–30 April 2018, 30-min intervals
Metrics and protocol: MAE and RMSE; horizons 10/30/60 min (HZMetro) and 30/60/120 min (NYC-TOD2018); 6:2:2 train/validation/test split; MSE training loss
Baselines: Nine: HA, GRU, LSTM; OD methods GEML, MPGCN, HIAM; urban flow methods STGCN, DGCN, STTN. The paper names HIAM the top baseline
Headline result: Average MAE/RMSE reduction against the best baseline: 7.55%/7.31% on HZMetro and 5.77%/2.33% on NYC-TOD2018
Model size and cost: 3,986,921 parameters and 89.69 s/epoch on NYC-TOD2018 (HIAM: 13,851,238 parameters, 102.98 s/epoch); PyTorch on a Tesla P100 GPU
Authorship: Piao Yu and Xu Zhang contributed equally (co-first authors); Yongshun Gong is the corresponding author
Venue: Expert Systems with Applications, vol. 264, article 125679 (March 2025 issue); received 13 May 2024, accepted 31 October 2024, available online 22 November 2024
Access: Not open access: subscription article on ScienceDirect, © 2024 Elsevier Ltd.

Main results:
- HZMetro, all stations, 10/30/60-min horizons (Table 2): MAE = 0.907/0.903/0.896; RMSE = 1.799/1.797/1.797 (compared with HIAM, the best baseline in every HZMetro column: MAE 0.984/0.973/0.970, RMSE 1.941/1.937/1.940. Average reduction 7.55% MAE and 7.31% RMSE). Quote: "Specifically, BiST-IF improves the MAE and RMSE by an average of 7.55% and 7.31% on the HZMetro dataset, and 5.77% and 2.33% on the NYC-TOD2018 dataset, respectively, compared to the best baseline approach."
- NYC-TOD2018, all areas, 30/60/120-min horizons (Table 2): MAE = 1.010/1.018/1.025; RMSE = 2.390/2.404/2.424 (compared with Best baseline per column: MAE 1.080 (HIAM, HIAM, STGCN); RMSE 2.460 (HIAM), 2.461 (DGCN), 2.469 (DGCN). Gains are 6.48/5.74/5.09% in MAE but only 2.85/2.32/1.82% in RMSE). Quote: "Compared to current state-of-the-art baseline methods, BiST-IF shows improvements of 7.83%, 7.32%, 7.19%, 7.23%, 7.63%, 7.37%, 6.48%, 2.85%, 5.74%, 2.32%, 5.09%, and 1.82% in terms of MAE and RMSE for predicting three different time intervals on the HZMetro and NYC-TOD2018 datasets."
- Major stations (top 20 by throughput), HZMetro 10-min horizon (Table 3): MAE = 2.303; RMSE = 3.974 (compared with HIAM 2.412/4.330, so BiST-IF is 4.52% (MAE) and 8.22% (RMSE) lower. On NYC-TOD2018 major areas at 30 min: 3.440/5.439 vs best MAE 3.626 (HIAM) and best RMSE 5.624 (DGCN)). Quote: "Experimental results show that our proposed BiST-IF method significantly outperforms other methods in predicting OD flows between major stations."
- HZMetro, BiST-IF without OD delay correction, 10/30/60-min horizons (Sec. 5.5): RMSE = 1.804/1.809/1.827 (compared with Full BiST-IF with ODDC: RMSE 1.799/1.797/1.797). Quote: "we conducted experiments using the BiST-IF model without OD delay correction on the HZMetro dataset. The RMSE increased to 1.804, 1.809, and 1.827"
- HZMetro ablation, w/o BiLSTM trend extraction, 10/30/60-min horizons (Table 5): MAE = 0.937/0.933/0.930 (largest MAE increase among the HZMetro ablation variants) (compared with Full BiST-IF 0.907/0.903/0.896; best baseline HIAM 0.984/0.973/0.970). Quote: "we observe that the lack of any component leads to performance degradation, but still outperforms the best baseline prediction performance."
- Computation cost on NYC-TOD2018 (Table 4): Parameters = 3,986,921; training time = 89.69 s/epoch (compared with HIAM (most parameters) 13,851,238 parameters, 102.98 s/epoch; GEML slowest at 388.89 s/epoch; GRU fastest at 1.04 s/epoch). Quote: "BiST-IF demonstrates a moderate computational cost."

Q: What does BiST-IF stand for?
A: The paper title and body expand BiST-IF as Bi-directional Spatio-Temporal Inference and Interconnected Feature Evolution. The abstract expands the same acronym as Bidirectional Attention and Interconnected Feature Evolution.

Q: What is the OD delay problem, and how does BiST-IF correct it?
A: OD data are collected at regular intervals, so some passengers are still in transit at the latest collection, and ignoring these en route flows biases prediction. The OD Delay Correction (ODDC) module uses period delay probability and real-time flow features to estimate the delayed flows and complete each recent OD matrix. Without it, HZMetro RMSE rises from 1.799, 1.797 and 1.797 to 1.804, 1.809 and 1.827 at 10, 30 and 60 minutes.

Q: What is Out-OD flow and why does BiST-IF use it?
A: Out-OD is the arrival OD flow: it records passengers arriving at a destination station from each origin at the time of recording, without their departure times, whereas plain OD data records departures and intended destinations but not arrival times. BiST-IF's Mutual Information Flow Evolution (MFE) module uses weekly Out-OD history to supplement this missing arrival information, with Out-OD features serving as the attention key for OD features and gated feature updates stabilising the periodic pattern.

Q: How much does BiST-IF improve over the baselines?
A: BiST-IF is compared with nine baselines: HA, GRU and LSTM; the OD flow methods GEML, MPGCN and HIAM; and the urban flow methods STGCN, DGCN and STTN. Relative to the best baseline, it lowers MAE and RMSE by an average of 7.55% and 7.31% on HZMetro and by 5.77% and 2.33% on NYC-TOD2018. The paper names HIAM as the top-performing baseline.

Q: How large is BiST-IF and how costly is it to train?
A: On NYC-TOD2018, BiST-IF has 3,986,921 parameters and trains at 89.69 s per epoch, against 13,851,238 parameters and 102.98 s per epoch for HIAM. The paper describes this as a moderate computational cost, and in its NYC-TOD2018 convergence comparison with STGCN, DGCN, MPGCN and HIAM, BiST-IF converges best.

Q: Who are the first authors of BiST-IF?
A: Piao Yu and Xu Zhang contributed equally as co-first authors, and Yongshun Gong is the corresponding author.

中文标题: 通过双向时空推理与互联特征演化增强起讫点（OD）流量预测
中文摘要: BiST-IF 用于智能交通系统中的起讫点（OD）流量预测，针对以往方法忽略 OD 流延迟、未关注到达 OD 流（Out-OD）补充作用的问题：先基于周期延迟概率与实时流量特征校正 OD 流；再用双向注意力模块融合时空特征得到初步预测；随后以 Out-OD 与 OD 流的互信息模块结合新的门控算法增强周期特征；最后融合周期模式与短时波动的预测结果。相比最佳基线，MAE/RMSE 平均降低 7.55%/7.31%（HZMetro）与 5.77%/2.33%（NYC-TOD2018）。

Key points:
- OD Delay Correction (ODDC) completes delayed recent OD matrices using period delay probability and real-time flow features. Without it, HZMetro RMSE rises from 1.799/1.797/1.797 to 1.804/1.809/1.827 (10/30/60 min).
- OD flow Bi-directional Attention (ODBA) combines BiLSTM trend extraction, attention between origin and destination features, and a spatio-temporal feature extraction layer, applied to weekly, daily and recent OD inputs (ratio 2:1:2).
- Mutual Information Flow Evolution (MFE) uses weekly Out-OD features as the key in 4-head attention over OD features; a new gated feature update module then stabilises the periodic pattern.
- On HZMetro and NYC-TOD2018, BiST-IF beats nine baselines on every metric and horizon, with average MAE/RMSE reductions of 7.55%/7.31% and 5.77%/2.33% against the best baseline.
- In ablations, removing F-update, MI-Mech, BiLSTM, BiAttn or STExtraction hurts accuracy, yet each variant still beats the best baseline. Dropping BiLSTM raises HZMetro 10-min MAE from 0.907 to 0.937.

Abstract: Origin–destination (OD) flow prediction is crucial for predicting inter-station passenger flows in intelligent transport systems. However, previous OD prediction methods have ignored the delay of OD flows and failed to focus on the supplementary effect of the arrival OD flow (Out-OD) flow data on OD flows. We innovatively propose an OD flow prediction method based on Bidirectional Attention and Interconnected Feature Evolution (BiST-IF) to address these challenges. Firstly, we propose a correction method based on period delay probability and real-time flow features for OD flow information. Furthermore, for the flow information of different periods, we design a bi-directional attention module to achieve the preliminary prediction by deconstructing and analyzing the temporal and flow features of OD flow and fusing the temporal and spatial features. After that, we design the mutual information module of Out-OD and OD flow, combining it with the new gating algorithm to enhance the periodic features. Finally, the prediction results from the periodic pattern and the temporary fluctuation of OD flow are fused to obtain the OD flow prediction results. Extensive experiments on two real-world datasets show that the prediction performance of BiST-IF significantly outperforms other state-of-the-art models. Specifically, BiST-IF improves the MAE and RMSE by an average of 7.55% and 7.31% on the HZMetro dataset, and 5.77% and 2.33% on the NYC-TOD2018 dataset, respectively, compared to the best baseline approach.

BibTeX:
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

APA: Yu, P., Zhang, X., Gong, Y., Zhang, J., Sun, H., Zhang, J., Zhang, X., & Yin, Y. (2025). Enhancing origin–destination flow prediction via bi-directional spatio-temporal inference and interconnected feature evolution. Expert Systems with Applications, 264, Article 125679. https://doi.org/10.1016/j.eswa.2024.125679
