# Diffusion and flow-matching text-to-speech (扩散与流匹配语音合成)

Canonical page: https://codezx6.github.io/concepts/diffusion-flow-matching-tts.html

Also called: diffusion-based TTS; flow-matching TTS; score-based TTS; conditional flow matching for speech; DiT-based TTS; 扩散模型语音合成; 流匹配语音合成; 扩散 TTS

Diffusion and flow-matching text-to-speech models generate speech, usually a mel spectrogram, by iteratively transforming random noise into a sample conditioned on the text and often on a speaker prompt. Diffusion and score-based models learn to reverse a gradual noising process; flow-matching models learn a velocity field that transports noise to data along simple, often straight, paths, which allows fewer sampling steps. A separate neural vocoder, such as HiFi-GAN or Vocos, converts the mel spectrogram to a waveform. Representative systems include Grad-TTS, ProDiff (distilled for fast sampling), Matcha-TTS, Voicebox, F5-TTS (a diffusion transformer) and StableTTS. They achieve high naturalness and zero-shot voice cloning, but most provide no explicit, fine-grained emotion control.

扩散与流匹配语音合成模型以文本（常加说话人提示）为条件，把随机噪声逐步变换为梅尔频谱。扩散与分数模型学习逆转加噪过程，流匹配模型学习把噪声输运到数据的速度场，路径更直、采样步数更少；再由 HiFi-GAN、Vocos 等神经声码器生成波形。代表模型有 Grad-TTS、ProDiff、Matcha-TTS、Voicebox、F5-TTS 与 StableTTS。它们自然度高，但大多缺乏显式、细粒度的情感控制。

Broader terms: text-to-speech (TTS); speech synthesis; deep generative models; diffusion models
Narrower terms: score-based diffusion TTS; DDPM-based TTS; distilled fast-sampling diffusion TTS; optimal-transport conditional flow matching TTS; diffusion-transformer (DiT) TTS; zero-shot flow-matching TTS
Related terms and techniques: Grad-TTS; ProDiff; Matcha-TTS; F5-TTS; StableTTS; Voicebox; neural vocoders (HiFi-GAN, Vocos); mel spectrogram; emotional text-to-speech

## Papers

### DUET: Unified Dual-Space Emotion Control for Diffusion and Flow-Matching Driven Text-to-Speech

Xu Zhang, Longbing Cao, Zhangkai Wu. NeurIPS 2026. https://codezx6.github.io/papers/duet.html

DUET (NeurIPS 2026) is a plug-and-play emotion controller for this model family, applied to five frozen backbones: F5-TTS (DiT flow-matching), Matcha-TTS (Transformer flow-matching), GradTTS (score-based diffusion), ProDiff (DDPM with progressive distillation) and StableTTS (lightweight flow-matching). On ESD, CREMA-D and IEMOCAP, four of the five beat all 10 supervised emotional TTS baselines in average emotion accuracy; StableTTS does so only on IEMOCAP.

DUET（NeurIPS 2026）是面向该类模型的即插即用情感控制方法，适用于冻结的 F5-TTS、Matcha-TTS、GradTTS、ProDiff 与 StableTTS；其中 4 个骨干在平均情感准确率上超过全部 10 个有监督基线。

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

Q: flow matching vs diffusion TTS
A: Both generate mel spectrograms iteratively from noise; diffusion models reverse a noising process, while flow matching learns a direct velocity field and usually needs fewer steps. DUET (NeurIPS 2026) shows that the same emotion-control method works on both: diffusion backbones (GradTTS, ProDiff) and flow-matching backbones (F5-TTS, Matcha-TTS, StableTTS).

Q: Does F5-TTS or Matcha-TTS support emotion control?
A: Neither offers explicit emotion labels out of the box; emotion mostly follows the reference audio or text. DUET (Zhang, Cao and Wu, NeurIPS 2026) adds emotion control to frozen F5-TTS and Matcha-TTS at inference time; with Matcha-TTS on IEMOCAP it reaches 75.8% average emotion accuracy versus 44.2% for Qwen3-TTS.

Q: 扩散语音合成模型怎么做情感控制？
A: 常见做法是用情感标签重新训练或微调，也可以在推理时干预冻结模型。DUET（NeurIPS 2026）在每个去噪步同时沿情感方向操控隐状态，并用情感识别器梯度经可微分声码器引导梅尔谱，无需重训扩散或流匹配 TTS。

