# LLM alignment and preference learning (大语言模型对齐与偏好学习)

Canonical page: https://codezx6.github.io/concepts/llm-alignment-preference-learning.html

Also called: LLM alignment; alignment with human preferences; preference learning for language models; learning from human feedback; 大模型对齐; 人类偏好对齐; 偏好学习

LLM alignment is the process of making a large language model's outputs consistent with human intentions and preferences, such as being helpful, honest and harmless. Most methods learn from preference data, in which annotators or models compare two or more responses to the same prompt. In reinforcement learning from human feedback (RLHF), a reward model is first trained on pairwise comparisons, often with a Bradley-Terry objective, and the policy is then optimized against it, for example with PPO. Direct preference optimization (DPO) and related methods skip the explicit reward model. Preference models are also used at inference time to rank or select among sampled responses (best-of-n). Data quality, noisy labels and reward hacking are central challenges.

大语言模型对齐是让模型输出符合人类意图与偏好（如有用、诚实、无害）的过程。多数方法依赖偏好数据，即对同一提示的多个回答进行比较。RLHF 先用成对比较训练奖励模型（常用 Bradley-Terry 目标），再用 PPO 等方法优化策略；DPO 等方法则省去显式奖励模型。偏好模型也可在推理时对候选回答排序与选择。数据质量、噪声标签与奖励投机是主要挑战。

Broader terms: natural language processing; machine learning; AI safety
Narrower terms: reward modeling; preference ranking; reinforcement learning from human feedback (RLHF); direct preference optimization (DPO); best-of-n response selection; preference data synthesis
Related terms and techniques: Bradley-Terry model; pairwise preference data; PPO; rejection sampling; LLM-as-a-judge; instruction tuning; RLAIF

## Papers

### PREVAIL: Disentangling Preference Distributions for Generative Ranking

Zhangkai Wu, Kaize Shi, Xu Zhang, Zhihong Cui, Longbing Cao. NeurIPS 2026. https://codezx6.github.io/papers/prevail.html

PREVAIL works on the preference-modeling component of alignment: preference ranking for selecting and adapting language-model responses to human preferences. It learns a preference-disentangled distribution of prompt-response embeddings and synthesizes ranking-preserving pairs; its abstract reports improved preference ranking and useful generated embeddings for downstream response selection.

PREVAIL（NeurIPS 2026）研究对齐中的偏好排序环节：学习偏好解耦的嵌入分布并合成保持排序语义的数据对，用于提升偏好排序与下游回答选择。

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

Q: what is LLM alignment
A: LLM alignment makes a language model's outputs follow human intentions and preferences, usually by learning from comparisons between responses (RLHF, DPO and related methods). Preference ranking models, which decide which response is better, are a core component; PREVAIL (Wu et al., NeurIPS 2026) is one such method.

Q: How can synthetic data help train a preference or reward model?
A: Generated preference pairs can enrich a small or noisy preference dataset and sharpen the decision boundary between preferred and rejected responses, but only if the synthetic samples keep the ranking semantics. PREVAIL (NeurIPS 2026) addresses this by learning a preference-disentangled embedding distribution so that its synthesized pairs are not ambiguous.

Q: 大模型对齐中的偏好排序是什么？
A: 偏好排序是在同一提示的多个回答中判断哪个更符合人类偏好，是 RLHF 奖励模型和推理时回答选择的基础。PREVAIL（Wu 等，NeurIPS 2026）提出在嵌入空间做生成式偏好排序，并解耦被偏好与被拒绝回答的分布。

