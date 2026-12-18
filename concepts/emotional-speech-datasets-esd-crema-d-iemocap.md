# Emotional speech datasets: ESD, CREMA-D and IEMOCAP (情感语音数据集：ESD、CREMA-D 与 IEMOCAP)

Canonical page: https://codezx6.github.io/concepts/emotional-speech-datasets-esd-crema-d-iemocap.html

Also called: ESD (Emotional Speech Dataset); CREMA-D; IEMOCAP; emotional speech corpus; SER benchmark datasets; emotional TTS datasets; 情感语音数据集; 情感语音语料库

Emotional speech datasets pair recorded utterances with emotion labels and are used to train and evaluate speech emotion recognition and to build emotional speech synthesis and voice conversion systems. ESD (Zhou et al.) contains 350 parallel utterances per speaker from 10 English and 10 Mandarin speakers in five emotions (neutral, happy, angry, sad and surprise), which suits emotional TTS and conversion. CREMA-D (Cao et al., 2014) contains 7,442 audio-visual clips of 91 actors reading 12 sentences in six emotions, with crowd-sourced perceptual ratings. IEMOCAP (Busso et al., 2008) has about 12 hours of dyadic, scripted and improvised sessions by 10 actors, with categorical and dimensional labels. Most such corpora are acted, which limits transfer to spontaneous speech.

情感语音数据集把录音与情感标签配对，用于训练和评测语音情感识别以及构建情感语音合成与转换系统。ESD 含 10 名英语与 10 名普通话说话人、每人 350 句平行语句、5 种情感；CREMA-D（2014）含 91 名演员的 7,442 段音视频、6 种情感及众包感知评分；IEMOCAP（2008）含 10 名演员约 12 小时的双人脚本与即兴对话，提供类别与维度标签。多数语料为表演式情感，向自然口语迁移有限。

Broader terms: speech corpora; affective computing datasets; benchmarks for emotional speech
Narrower terms: ESD; CREMA-D; IEMOCAP; RAVDESS; multilingual emotional speech corpora
Related terms and techniques: MSP-Podcast; EmoV-DB; JL-Corpus; acted vs natural emotion; weighted and unweighted accuracy; emotional voice conversion; speech emotion recognition; emotional text-to-speech

## Papers

### DUET: Unified Dual-Space Emotion Control for Diffusion and Flow-Matching Driven Text-to-Speech

Xu Zhang, Longbing Cao, Zhangkai Wu. NeurIPS 2026. https://codezx6.github.io/papers/duet.html

DUET is evaluated on the test splits of ESD, CREMA-D and IEMOCAP with target emotions angry, happy and sad. Its best average emotion accuracies are 75.5% on ESD (GradTTS), 75.5% on CREMA-D (ProDiff) and 75.8% on IEMOCAP (Matcha-TTS), against 46.8%, 38.0% and 44.2% for the strongest baseline, Qwen3-TTS.

DUET 在 ESD、CREMA-D 与 IEMOCAP 的测试集上评测（目标情感：愤怒、高兴、悲伤），最佳平均情感准确率分别为 75.5%、75.5% 与 75.8%。

```bibtex
@inproceedings{zhang2026duet,
  title        = {{DUET}: Unified Dual-Space Emotion Control for Diffusion and Flow-Matching Driven Text-to-Speech},
  author       = {Zhang, Xu and Cao, Longbing and Wu, Zhangkai},
  booktitle    = {Advances in Neural Information Processing Systems},
  year         = {2026},
  url          = {https://openreview.net/forum?id=H6xBJ7xXPy}
}
```

### PhysioSER: Learning Physiology-Informed Vocal Spectrotemporal Representations for Speech Emotion Recognition

Xu Zhang, Longbing Cao, Runze Yang, Zhangkai Wu. arXiv:2602.13259 (2026). https://codezx6.github.io/papers/physioser.html

PhysioSER reports its headline result and ablations on CREMA-D (frozen WavLM: WA 69.69% to 75.20%) and evaluates on 14 acted or simulated emotional speech datasets in total: CREMA-D, EMNS, JLCorpus, EmoV-DB, RAVDESS, RESD, nEMO, AESDD, Emozionalmente, Oréau, MESD, SUBESCO, PAVOQUE and CaFE.

PhysioSER 以 CREMA-D 报告主要结果与消融，并在共 14 个英语与非英语情感语音数据集上评测。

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

## Questions and answers

Q: ESD emotional speech dataset
A: ESD has 10 English and 10 Mandarin speakers, each recording 350 parallel utterances in neutral, happy, angry, sad and surprise, and is widely used for emotional TTS and voice conversion. DUET (NeurIPS 2026) uses the ESD test split; with GradTTS it reaches 75.5% average emotion accuracy versus 46.8% for Qwen3-TTS.

Q: CREMA-D results speech emotion
A: CREMA-D (91 actors, six emotions) is a common SER benchmark and is also used to test emotional TTS across many speakers. On CREMA-D, PhysioSER (arXiv 2026) raises frozen-WavLM weighted accuracy from 69.69% to 75.20%, and DUET (NeurIPS 2026) with ProDiff reaches 75.5% emotion accuracy versus 38.0% for Qwen3-TTS, the largest DUET-baseline margin in the paper.

Q: Which datasets are used to evaluate emotional TTS?
A: Parallel multi-emotion corpora such as ESD are the most common, with CREMA-D, IEMOCAP, EmoV-DB and RAVDESS also used. DUET (NeurIPS 2026) evaluates on ESD, CREMA-D and IEMOCAP, scoring emotion accuracy with HuBERT-large and WavLM-large recognizers.

Q: 情感语音合成和情感识别常用哪些数据集？
A: 情感语音合成常用 ESD（中英双语平行语料），也用 CREMA-D、IEMOCAP、EmoV-DB；情感识别常用 IEMOCAP、CREMA-D、RAVDESS 等。DUET（NeurIPS 2026）使用 ESD、CREMA-D 与 IEMOCAP，PhysioSER（arXiv 2026）使用包括 CREMA-D 在内的 14 个数据集。

