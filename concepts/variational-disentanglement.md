# Variational disentanglement (ELBO, mutual information, MMD) (变分解耦)

Canonical page: https://codezx6.github.io/concepts/variational-disentanglement.html

Also called: variational disentanglement; disentangled VAE; class-conditional VAE; class-conditional ELBO; latent disentanglement; MMD regularization; 变分解耦; 解耦表征学习; 类条件变分推断

Variational disentanglement learns latent representations in which distinct factors of variation, such as class, style or content, occupy separate or separable parts of the latent space, using variational autoencoders (VAEs). A VAE maximizes the evidence lower bound (ELBO): a reconstruction term minus a Kullback-Leibler (KL) divergence that pulls the approximate posterior toward a prior. Class-conditional VAEs add a label to the encoder, decoder or prior. Disentanglement is encouraged by reweighting or decomposing the ELBO (beta-VAE, FactorVAE), by mutual-information objectives that make latents informative about one factor, or by replacing per-sample KL with a distribution-level penalty such as maximum mean discrepancy (MMD), a kernel two-sample distance that matches the aggregate latent distribution to a target.

变分解耦用变分自编码器（VAE）学习潜在表示，使类别、风格、内容等不同变化因素在潜空间中相互分离。VAE 最大化证据下界（ELBO），即重构项减去近似后验与先验之间的 KL 散度；类条件 VAE 在编码器、解码器或先验中引入标签。常见解耦手段包括重加权或分解 ELBO（beta-VAE、FactorVAE）、互信息目标，以及用最大均值差异（MMD）等分布级距离匹配聚合潜在分布。

Broader terms: variational inference; deep generative models; representation learning
Narrower terms: class-conditional ELBO; mutual-information-based class separation; MMD aggregate posterior matching; beta-VAE; FactorVAE
Related terms and techniques: maximum mean discrepancy (MMD); Kullback-Leibler divergence; variational autoencoder (VAE); conditional VAE; InfoVAE; embedding-space data synthesis; generative preference ranking

## Papers

### PREVAIL: Disentangling Preference Distributions for Generative Ranking

Zhangkai Wu, Kaize Shi, Xu Zhang, Zhihong Cui, Longbing Cao. NeurIPS 2026. https://codezx6.github.io/papers/prevail.html

PREVAIL (PREference VAriational dIsentangLement, NeurIPS 2026) formulates embedding-level generative preference ranking with a unified class-conditional ELBO and decomposes it to expose the latent entanglement between preferred and rejected embeddings. Its two variants add a deep class-separation objective (PREVAIL-MI) or a probabilistic aggregate-matching objective (PREVAIL-MMD), so that the learned distribution separates the two classes.

PREVAIL（NeurIPS 2026）用统一的类条件 ELBO 刻画嵌入级生成式偏好排序并分解出潜在纠缠项，变体 PREVAIL-MI 加入深度类别分离目标，PREVAIL-MMD 加入概率聚合匹配目标。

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

Q: what is maximum mean discrepancy
A: Maximum mean discrepancy (MMD) is a kernel-based distance between two distributions, computed from samples by comparing mean embeddings in a reproducing kernel Hilbert space; it is used for two-sample tests, domain adaptation and as a VAE regulariser. PREVAIL-MMD (Wu et al., NeurIPS 2026), named after this distance, is described as a probabilistic aggregate-matching objective for learning a preference-disentangled embedding distribution.

Q: class-conditional ELBO disentanglement
A: Conditioning a VAE on a class label and decomposing its ELBO shows which terms let latents of different classes overlap. PREVAIL (NeurIPS 2026) applies this to preferred and rejected response embeddings, exposing their latent entanglement and motivating its MI and MMD variants.

Q: What is the difference between MI-based and MMD-based disentanglement?
A: MI-based objectives push latents to carry information that separates classes, often through a learned critic or classifier; MMD-based objectives match whole distributions with a kernel distance, without per-sample targets. PREVAIL (NeurIPS 2026) offers both: PREVAIL-MI with a deep class-separation objective and PREVAIL-MMD with a probabilistic aggregate-matching objective.

Q: 变分解耦在偏好学习中怎么用？
A: 可以用类条件 VAE 分别建模被偏好与被拒绝回答的嵌入，并通过互信息或 MMD 目标让两类分布分开，从而合成不含糊的训练样本。PREVAIL（Wu 等，NeurIPS 2026）就是这样的框架，提供 PREVAIL-MI 与 PREVAIL-MMD 两种变体。

