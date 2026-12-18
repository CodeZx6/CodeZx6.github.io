# Self-supervised speech representations (自监督语音表征)

Canonical page: https://codezx6.github.io/concepts/self-supervised-speech-representations.html

Also called: SSL speech models; speech foundation models; self-supervised speech encoders; pretrained speech representations; 自监督语音模型; 语音基础模型; 自监督语音表示

Self-supervised speech representations are features learned from large amounts of unlabelled audio by solving pretext tasks, such as distinguishing true latent frames from distractors (wav2vec 2.0) or predicting discrete targets for masked frames (HuBERT, WavLM). The resulting encoders transfer to many downstream tasks, including speech recognition, speaker verification and emotion recognition, and are compared on benchmarks such as SUPERB. They can be fully fine-tuned, or kept frozen with a light task head, which is far cheaper. Some models specialise the pretraining: emotion2vec targets emotion, BEATs targets general audio events and CLAP learns joint audio-text embeddings. Different layers encode different information, from acoustics to phonetics and speaker traits.

自监督语音表征通过在大量无标注音频上完成预训练任务学得，例如区分真实与干扰帧（wav2vec 2.0）或预测被掩码帧的离散目标（HuBERT、WavLM）。这些编码器可迁移到语音识别、说话人验证、情感识别等任务，常在 SUPERB 上比较；既可全量微调，也可冻结后接轻量任务头。emotion2vec、BEATs、CLAP 分别面向情感、通用音频事件与音频-文本联合表示。

Broader terms: self-supervised learning; representation learning; speech processing; foundation models
Narrower terms: contrastive speech pre-training (wav2vec 2.0); masked prediction (HuBERT, WavLM); emotion-specific SSL models (emotion2vec); general audio SSL (BEATs); language-audio contrastive models (CLAP); frozen-backbone probing
Related terms and techniques: SUPERB benchmark; parameter-efficient fine-tuning; weighted layer sum; speech emotion recognition; automatic speech recognition; speaker verification; contrastive alignment (InfoNCE)

## Papers

### PhysioSER: Learning Physiology-Informed Vocal Spectrotemporal Representations for Speech Emotion Recognition

Xu Zhang, Longbing Cao, Runze Yang, Zhangkai Wu. arXiv:2602.13259 (2026). https://codezx6.github.io/papers/physioser.html

PhysioSER keeps six SSL backbones frozen (Wav2vec2, HuBERT, WavLM, Emotion2Vec, BEATs and the CLAP audio encoder) and adds a compact physiology-informed branch aligned with them by a symmetric InfoNCE loss. With frozen WavLM on CREMA-D it reaches 75.20% WA with 2.03M trainable parameters, above fully fine-tuned WavLM (73.66% with 94.61M), and gains are larger for weaker backbones.

PhysioSER 冻结 6 种自监督骨干并并联轻量生理分支；冻结 WavLM 在 CREMA-D 上以 2.03M 可训练参数达到 75.20% WA，高于全量微调 WavLM 的 73.66%（94.61M 参数）。

```bibtex
@article{zhang2026physioser,
  title        = {Learning Physiology-Informed Vocal Spectrotemporal Representations for Speech Emotion Recognition},
  author       = {Zhang, Xu and Cao, Longbing and Yang, Runze and Wu, Zhangkai},
  journal      = {arXiv preprint arXiv:2602.13259},
  year         = {2026},
  eprint       = {2602.13259},
  archivePrefix= {arXiv},
  primaryClass = {cs.SD},
  doi          = {10.48550/arXiv.2602.13259},
  url          = {https://arxiv.org/abs/2602.13259}
}
```

### DUET: Unified Dual-Space Emotion Control for Diffusion and Flow-Matching Driven Text-to-Speech

Xu Zhang, Longbing Cao, Zhangkai Wu. NeurIPS 2026. https://codezx6.github.io/papers/duet.html

DUET relies on SSL-based emotion models: emotion2vec provides its guidance gradients, and fine-tuned HuBERT-large and WavLM-large recognizers, not used for guidance or probe labeling, score the emotion accuracy of generated speech.

DUET 用 emotion2vec 提供引导梯度，并用微调过的 HuBERT-large 与 WavLM-large 评估生成语音的情感准确率。

```bibtex
@inproceedings{zhang2026duet,
  title        = {{DUET}: Unified Dual-Space Emotion Control for Diffusion and Flow-Matching Driven Text-to-Speech},
  author       = {Zhang, Xu and Cao, Longbing and Wu, Zhangkai},
  booktitle    = {Advances in Neural Information Processing Systems},
  year         = {2026},
  url          = {https://openreview.net/forum?id=H6xBJ7xXPy}
}
```

## Questions and answers

Q: frozen vs fine-tuned WavLM
A: Fine-tuning usually gives higher accuracy but updates tens of millions of parameters; a frozen backbone with a small head is much cheaper and keeps one shared model for many tasks. In PhysioSER (arXiv 2026), a frozen WavLM plus the PhysioSER branch (2.03M trainable parameters) reaches 75.20% WA on CREMA-D, above fully fine-tuned WavLM at 73.66% with 94.61M parameters.

Q: Which self-supervised model is best for speech emotion recognition?
A: It depends on the dataset and language; emotion-specific models such as emotion2vec and general models such as WavLM and HuBERT are all common. PhysioSER (arXiv 2026) compares six frozen backbones on 14 datasets and finds that its branch helps every backbone, with larger relative gains for weaker ones, up to +136.07% WA (JLCorpus, Wav2vec2).

Q: 自监督语音模型可以冻结后直接用于情感识别吗？
A: 可以，冻结骨干加分类头是常见的低成本做法，但通常不如全量微调。PhysioSER（arXiv 2026）在冻结骨干旁并联生理信息引导的幅度-相位分支，冻结 WavLM 在 CREMA-D 上的 WA 由 69.69% 升至 75.20%，超过全量微调的 73.66%。

