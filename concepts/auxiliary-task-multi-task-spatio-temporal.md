# Multi-task learning with auxiliary tasks for urban flow prediction (带辅助任务的多任务城市流量预测)

Canonical page: https://codezx6.github.io/concepts/auxiliary-task-multi-task-spatio-temporal.html

Also called: auxiliary task learning; auxiliary learning for traffic prediction; multi-task spatio-temporal learning; region classification auxiliary task; mutual reinforcement of tasks; 多任务学习; 辅助任务学习; 互增强学习

Multi-task learning trains one model on several related tasks with shared representations, so that signals from one task regularise and inform the others. In auxiliary learning, the extra tasks are not needed at test time but are added because they push the shared encoder toward useful features, which is valuable when the main task has little data. A practical difficulty is balancing losses of different scales: common remedies include fixed weights, uncertainty-based weighting and gradient normalisation (GradNorm). In spatio-temporal prediction, auxiliary tasks include predicting region attributes, land use or points of interest, reconstructing masked inputs, or forecasting related quantities such as demand and supply.

多任务学习在共享表示上同时训练多个相关任务，使各任务互相约束、互相补充。辅助学习中的额外任务在测试时不需要，但能引导共享编码器学到有用特征，在主任务数据少时尤为有用。难点是平衡不同量级的损失，常用固定权重、不确定性加权或 GradNorm。时空预测中的辅助任务可以是区域属性、土地利用或兴趣点预测等。

Broader terms: multi-task learning; transfer learning; representation learning
Narrower terms: multi-scale region classification; loss balancing in multi-task learning; joint prediction and classification
Related terms and techniques: uncertainty-weighted multi-task loss; GradNorm; urban region profiling; region representation learning; points of interest (POI); text-enhanced spatio-temporal modeling

## Papers

### MR-UFP: Enhancing urban flow prediction via mutual reinforcement with multi-scale regional information

Xu Zhang, Mengxin Cao, Yongshun Gong, Xiaoming Wu, Xiangjun Dong, Ying Guo, Long Zhao, Chengqi Zhang. Neural Networks, vol. 182, article 106900 (2025). https://codezx6.github.io/papers/mr-ufp.html

MR-UFP (Neural Networks 2025) turns spatial feature extraction into a multi-scale region-classification auxiliary task (road/non-road, coarse and fine-grained; 2/5/142 classes on TaxiBJ) trained jointly with flow prediction. Its joint loss 2·L_P·L_rcf/(L_P + L_rcf) keeps either loss from dominating, giving TaxiBJ P1 RMSE 15.36 versus 15.41 for a plain sum; removing the auxiliary task raises RMSE to 15.80.

MR-UFP（Neural Networks 2025）把空间特征提取转化为多尺度区域分类辅助任务，并用联合损失 2·L_P·L_rcf/(L_P+L_rcf) 与流量预测互相增强；去掉辅助任务后 TaxiBJ P1 的 RMSE 由 15.36 升至 15.80。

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

Q: How do I balance two losses of different scale in multi-task learning?
A: Options include tuned fixed weights, learned uncertainty weights and GradNorm. MR-UFP (Neural Networks 2025) uses Loss = 2·L_P·L_rcf/(L_P + L_rcf), a harmonic-mean form that gives more weight to the smaller loss; on TaxiBJ P1 it gives RMSE 15.36 against 15.41 for L_P + L_rcf.

Q: auxiliary task improves urban flow prediction
A: An auxiliary task can help the spatial encoder when flow data alone are small or noisy. In MR-UFP (Neural Networks 2025), classifying hand-labeled regions at three scales is trained jointly with flow prediction, and removing it raises TaxiBJ P1 RMSE from 15.36 to 15.80.

Q: 辅助任务如何提升城市流量预测？
A: 辅助任务让共享编码器学习对主任务有用的空间语义。MR-UFP（Neural Networks 2025）依据真实地图把区域标注为道路/非道路、粗粒度和细粒度三种尺度，区域分类与流量预测联合训练、互相增强。

