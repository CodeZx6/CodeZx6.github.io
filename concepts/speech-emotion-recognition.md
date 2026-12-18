# Speech emotion recognition (SER) (语音情感识别)

Canonical page: https://codezx6.github.io/concepts/speech-emotion-recognition.html

Also called: SER; emotion recognition from speech; vocal emotion recognition; acoustic emotion recognition; 语音情感识别; 语音情绪识别; 声音情感识别

Speech emotion recognition (SER) infers a speaker's emotional state from the acoustic signal of an utterance, usually as a category (for example angry, happy, sad or neutral) or as continuous dimensions such as valence and arousal. Classical systems used hand-crafted features such as pitch, energy, MFCCs and voice-quality descriptors with classifiers like SVMs. Deep systems learn from spectrograms or raw waveforms, and current practice often builds on self-supervised speech models such as wav2vec 2.0, HuBERT and WavLM, either fine-tuned or kept frozen as feature extractors. Results are reported as weighted accuracy, unweighted (class-balanced) accuracy or F1. Open problems include small and mostly acted datasets, cross-corpus and cross-lingual generalization, and interpretability.

语音情感识别（SER）根据语音的声学信号判断说话人的情感，通常输出类别（如愤怒、高兴、悲伤、中性）或效价、唤醒度等连续维度。传统方法用音高、能量、MFCC 等手工特征配合 SVM 等分类器；深度方法从频谱或原始波形学习，目前常基于 wav2vec 2.0、HuBERT、WavLM 等自监督模型微调或冻结使用。常用指标为加权准确率、非加权准确率与 F1；数据少、跨语料泛化与可解释性是主要难题。

Broader terms: affective computing; paralinguistics; audio classification; speech processing
Narrower terms: categorical speech emotion recognition; dimensional emotion recognition (valence, arousal); cross-corpus and multilingual SER; physiology-informed SER; multimodal emotion recognition
Related terms and techniques: self-supervised speech representations; eGeMAPS acoustic features; MFCC; phase-aware speech features; emotional speech datasets; weighted and unweighted accuracy; emotion2vec; CREMA-D; IEMOCAP

## Papers

### PhysioSER: Learning Physiology-Informed Vocal Spectrotemporal Representations for Speech Emotion Recognition

Xu Zhang, Longbing Cao, Runze Yang, Zhangkai Wu. arXiv:2602.13259 (2026). https://codezx6.github.io/papers/physioser.html

PhysioSER (arXiv 2026) is an SER method that complements a frozen self-supervised backbone with a physiology-informed amplitude-and-phase branch encoded by quaternion convolutions. On CREMA-D with frozen WavLM, weighted accuracy rises from 69.69% to 75.20%, and across 14 datasets and 6 backbones it improves WA and macro-F1 over the backbone-only baseline in every pair.

PhysioSER（arXiv 2026）为冻结自监督骨干并联生理信息引导的幅度-相位四元数分支；CREMA-D 上冻结 WavLM 的加权准确率由 69.69% 提升到 75.20%。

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

DUET uses SER models in two roles: emotion2vec supplies the gradients for its mel-space guidance, and two separate fine-tuned recognizers (HuBERT-large and WavLM-large), not used for guidance or probe labeling, measure the emotion accuracy of the generated speech.

DUET 用 emotion2vec 的梯度做梅尔谱引导，并用未参与引导的 HuBERT-large 与 WavLM-large 情感识别模型评估生成语音的情感准确率。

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

Q: speech emotion recognition features
A: Common inputs are prosodic and spectral features (pitch, energy, MFCCs, log-mel spectrograms) and, increasingly, self-supervised speech embeddings; phase-derived features are rarely used. PhysioSER (arXiv 2026) adds log-magnitude, spectral flux, instantaneous frequency and group delay, embedded as quaternions, alongside a frozen self-supervised backbone.

Q: Can a frozen WavLM or HuBERT be used for speech emotion recognition without fine-tuning?
A: Yes: a frozen backbone with a pooling layer and classifier is a common, cheap baseline, though full fine-tuning is usually stronger. In PhysioSER (arXiv 2026), frozen WavLM plus a classifier gives 69.69% WA on CREMA-D, fully fine-tuned WavLM gives 73.66% with 94.61M parameters, and adding the PhysioSER branch to the frozen model gives 75.20% with 2.03M trainable parameters.

Q: What is the difference between weighted and unweighted accuracy in SER?
A: Weighted accuracy (WA) is overall accuracy across all test utterances, so frequent classes dominate; unweighted accuracy (UA) averages per-class recall, so every emotion counts equally. PhysioSER (arXiv 2026) reports WA, UA and macro-F1 as the mean of five random seeds.

Q: 语音情感识别常用哪些数据集和指标？
A: 常用数据集有 IEMOCAP、CREMA-D、RAVDESS、MSP-Podcast 及多种非英语语料；指标通常为加权准确率（WA）、非加权准确率（UA）和宏平均 F1。PhysioSER（arXiv 2026）在 14 个公开数据集（5 个英语、9 个非英语）上报告 WA、UA 与宏 F1。

