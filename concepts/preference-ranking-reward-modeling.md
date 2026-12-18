# Preference ranking and reward modeling (偏好排序与奖励建模)

Canonical page: https://codezx6.github.io/concepts/preference-ranking-reward-modeling.html

Also called: preference ranking; reward modeling; reward model; pairwise preference modeling; response ranking; 偏好排序; 奖励模型; 奖励建模; 回答排序

Preference ranking learns to order candidate responses to a prompt according to human preferences; a reward model does so by assigning each response a scalar score. Models are trained on preference pairs, a chosen and a rejected response to the same prompt, and a standard objective is the Bradley-Terry likelihood that the chosen response scores higher. Such deterministic scorers learn a single decision boundary. Generative approaches instead model the distribution of prompt-response data, which can characterize uncertainty and produce synthetic samples that help shape the ranking boundary; working on embeddings rather than text makes this cheaper. Reward and ranking models are used to train aligned policies (RLHF), to filter training data and to select the best of several sampled responses at inference time.

偏好排序学习按人类偏好对同一提示的候选回答排序；奖励模型则为每个回答打出标量分数。训练数据为偏好对（被选中与被拒绝的回答），常用 Bradley-Terry 目标。确定性打分器只学习单一决策边界，生成式方法则建模提示-回答的数据分布，可刻画不确定性并合成样本以丰富排序边界，在嵌入空间进行可降低成本。奖励与排序模型用于 RLHF、数据过滤和推理时回答选择。

Broader terms: LLM alignment; learning to rank; machine learning
Narrower terms: Bradley-Terry reward models; generative preference ranking; embedding-level preference ranking; preference data augmentation; best-of-n response selection
Related terms and techniques: RLHF; DPO; variational autoencoders; maximum mean discrepancy; LLM-as-a-judge; data synthesis; RewardBench

## Papers

### PREVAIL: Disentangling Preference Distributions for Generative Ranking

Zhangkai Wu, Kaize Shi, Xu Zhang, Zhihong Cui, Longbing Cao. NeurIPS 2026. https://codezx6.github.io/papers/prevail.html

PREVAIL (NeurIPS 2026) is an embedding-level generative preference ranking framework. It formulates the problem with a unified class-conditional ELBO, decomposes it to expose the latent entanglement between preferred and rejected embeddings, and proposes PREVAIL-MI and PREVAIL-MMD to synthesize data pairs that preserve ranking semantics.

PREVAIL（NeurIPS 2026）是嵌入级生成式偏好排序框架，用统一的类条件 ELBO 揭示被偏好与被拒绝嵌入的潜在纠缠，并提出 PREVAIL-MI 与 PREVAIL-MMD 两种变体合成保持排序语义的数据对。

```bibtex
@inproceedings{wu2026prevail,
  title        = {{PREVAIL}: Disentangling Preference Distributions for Generative Ranking},
  author       = {Wu, Zhangkai and Shi, Kaize and Zhang, Xu and Cui, Zhihong and Cao, Longbing},
  booktitle    = {Advances in Neural Information Processing Systems},
  year         = {2026},
  url          = {https://openreview.net/forum?id=IBAEjexlXH}
}
```

## Questions and answers

Q: reward model vs preference ranking
A: A reward model outputs a scalar score per response, and ranking follows from comparing scores; preference ranking is the broader task of ordering responses by preference, which can also be done by generative or pairwise models. PREVAIL (Wu et al., NeurIPS 2026) is a generative preference ranking method that works in embedding space.

Q: What is generative preference ranking?
A: Instead of learning only a deterministic scorer, generative preference ranking models the prompt-response data distribution, which gives richer uncertainty characterization and sample diversity for learning a more expressive ranking boundary. PREVAIL (NeurIPS 2026) does this at the embedding level and makes the learned distribution separate preferred from rejected responses.

Q: Why can preferred and rejected responses become entangled in a learned embedding distribution?
A: Without an explicit preference-conditioned separation, a generative model of embeddings may place preferred and rejected responses in overlapping regions, so the samples it synthesizes are ambiguous and weaken the ranking boundary. PREVAIL (NeurIPS 2026) exposes this entanglement by decomposing a class-conditional ELBO and counters it with class-separation (MI) or aggregate-matching (MMD) objectives.

Q: 奖励模型和偏好排序有什么关系？
A: 奖励模型为每个回答打分，排序由分数比较得到；偏好排序是更广义的任务，也可用生成式方法完成。PREVAIL（Wu 等，NeurIPS 2026）在嵌入空间建模偏好数据分布，并合成保持排序语义的样本来增强排序边界。

