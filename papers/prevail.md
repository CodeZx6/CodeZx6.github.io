# PREVAIL: Disentangling Preference Distributions for Generative Ranking

Canonical page: https://codezx6.github.io/papers/prevail.html

Authors: Zhangkai Wu, Kaize Shi, Xu Zhang, Zhihong Cui, Longbing Cao
Venue: NeurIPS 2026
OpenReview: https://openreview.net/forum?id=IBAEjexlXH
Code: https://github.com/amasawa/PREVAIL
Page: https://codezx6.github.io/papers/prevail.html
Keywords: preference ranking, generative ranking, reward modeling, variational disentanglement, class-conditional ELBO, embedding-space data synthesis, mutual information, maximum mean discrepancy, LLM alignment, response selection

TL;DR: PREVAIL (PREference VAriational dIsentangLement) makes embedding-level generative preference ranking separate preferred from rejected responses: it derives a unified class-conditional ELBO that exposes their latent entanglement, then trains PREVAIL-MI (class-separation objective) or PREVAIL-MMD (aggregate-matching objective) to synthesize ranking-preserving embedding pairs.

Task: preference ranking; generative preference ranking; reward modeling; response selection; LLM preference learning
Method: variational autoencoder; class-conditional ELBO; mutual information objective; maximum mean discrepancy (MMD); embedding-space data synthesis; latent disentanglement
中文: 偏好排序; 生成式排序; 奖励模型; 变分推断; 大模型对齐; 回答选择

Task: Preference ranking of language-model responses (selecting the preferred response to a prompt)
Full name: PREVAIL = PREference VAriational dIsentangLement
Approach: Embedding-level generative preference ranking with a unified class-conditional ELBO; synthesizes preferred/rejected embedding pairs that keep ranking semantics
Variants: PREVAIL-MI (deep class-separation objective) and PREVAIL-MMD (probabilistic aggregate-matching objective)
Publication and access: NeurIPS 2026 poster (Advances in Neural Information Processing Systems); free to read on OpenReview (IBAEjexlXH)
Code: https://github.com/amasawa/PREVAIL

Q: What does PREVAIL stand for?
A: PREVAIL stands for PREference VAriational dIsentangLement, a framework for generative preference ranking (NeurIPS 2026).

Q: What problem does PREVAIL address?
A: Generative preference ranking that works in embedding space can learn a distribution in which preferred and rejected responses are entangled, so the synthetic samples it generates are ambiguous and weaken the ranking boundary. PREVAIL learns a preference-disentangled embedding distribution instead.

Q: What is the difference between PREVAIL-MI and PREVAIL-MMD?
A: Both come from decomposing a unified class-conditional ELBO. PREVAIL-MI adds a deep class-separation objective; PREVAIL-MMD adds a probabilistic aggregate-matching objective. Both synthesize data pairs that preserve ranking semantics.

Q: Is the code for PREVAIL available?
A: Yes, at https://github.com/amasawa/PREVAIL.

中文标题: PREVAIL：面向生成式排序的偏好分布解耦
中文摘要: 在嵌入空间做生成式偏好排序效率高，但若缺少显式的偏好条件分离，学到的分布会把被偏好与被拒绝的回答纠缠在一起，生成模糊的合成样本、削弱排序边界。PREVAIL 用统一的类条件 ELBO 刻画嵌入级生成式偏好排序，并分解该目标以揭示两类嵌入的潜在纠缠，进而给出两种变体：PREVAIL-MI（深度类别分离目标）与 PREVAIL-MMD（概率聚合匹配目标），合成保持排序语义的数据对。论文发表于 NeurIPS 2026。

Key points:
- Generative preference ranking in embedding space is efficient, but without preference-conditioned separation the learned distribution entangles preferred and rejected responses and yields ambiguous synthetic samples.
- PREVAIL formulates embedding-level generative ranking with a unified class-conditional ELBO and decomposes it to expose the latent entanglement between preferred and rejected embeddings.
- Two variants follow from the derivation: PREVAIL-MI with a deep class-separation objective and PREVAIL-MMD with a probabilistic aggregate-matching objective.
- Accepted as a poster at NeurIPS 2026; the abstract reports improved preference ranking and generated embeddings that help downstream response selection.

Abstract: Preference ranking modeling is important for selecting and adapting language-model responses to human preferences. Compared with deterministic ranking methods, generative preference ranking models the prompt-response data distribution, providing richer uncertainty characterization and sample diversity for learning a more expressive ranking boundary. Recent work improves modeling efficiency by shifting generative preference ranking from textual space to embedding space, but without explicit preference-conditioned separation, the learned embedding distribution may still entangle preferred and rejected responses, producing ambiguous synthetic samples that weaken the ranking boundary. To address this issue, we propose PREVAIL, a PREference VAriational dIsentangLement framework for generative ranking. PREVAIL formulates embedding-level generative preference ranking with a unified class-conditional ELBO and decomposes this optimization objective to expose the encoded latent entanglement between preferred and rejected embeddings. This derivation motivates two practical preference-aware generation variants: PREVAIL-MI, involving a deep class-separation objective, and PREVAIL-MMD, featuring a probabilistic aggregate-matching objective. Both variants learn a preference-disentangled embedding data distribution and synthesize data pairs that preserve ranking semantics for the generative ranking boundary. Experiments show that PREVAIL improves preference ranking performance and produces useful generated embeddings for downstream response selection. Code is available at https://github.com/amasawa/PREVAIL.

BibTeX:
```bibtex
@inproceedings{wu2026prevail,
  title        = {{PREVAIL}: Disentangling Preference Distributions for Generative Ranking},
  author       = {Wu, Zhangkai and Shi, Kaize and Zhang, Xu and Cui, Zhihong and Cao, Longbing},
  booktitle    = {Advances in Neural Information Processing Systems},
  year         = {2026},
  url          = {https://openreview.net/forum?id=IBAEjexlXH}
}
```

APA: Wu, Z., Shi, K., Zhang, X., Cui, Z., & Cao, L. (2026). PREVAIL: Disentangling Preference Distributions for Generative Ranking. In Advances in Neural Information Processing Systems. https://openreview.net/forum?id=IBAEjexlXH
