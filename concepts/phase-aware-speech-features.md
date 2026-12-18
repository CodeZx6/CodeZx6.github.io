# Phase-aware speech features (group delay, instantaneous frequency) (相位感知语音特征（群时延、瞬时频率）)

Canonical page: https://codezx6.github.io/concepts/phase-aware-speech-features.html

Also called: phase features; STFT phase features; group delay; instantaneous frequency; amplitude and phase features; 相位特征; 群时延; 群延迟; 瞬时频率; 幅度与相位

Phase-aware speech features use the phase of the short-time Fourier transform (STFT), which most speech systems discard in favour of the magnitude spectrum. Raw phase is wrapped and looks noise-like, so it is usually converted into derivatives with clearer structure. Group delay, the negative derivative of phase with respect to frequency, reflects resonance (formant) structure and timing. Instantaneous frequency, the time derivative of phase, tracks the frequency of the dominant component in each bin, for example the harmonics of the fundamental. Phase-derived features have been used in speech recognition, speaker verification, spoofing detection and speech enhancement, where they complement magnitude features such as log spectra, MFCCs and spectral flux.

相位感知语音特征利用短时傅里叶变换（STFT）的相位，而多数语音系统只用幅度谱。原始相位存在卷绕、看似噪声，因此通常转为导数形式：群时延是相位对频率的负导数，反映共振峰结构与时序；瞬时频率是相位对时间的导数，跟踪各频点主导分量（如基频谐波）的频率。相位特征已用于语音识别、说话人验证、伪造检测与语音增强，与对数幅度谱、MFCC、谱通量等幅度特征互补。

Broader terms: speech signal processing; time-frequency analysis; acoustic feature extraction
Narrower terms: group delay function; modified group delay features; instantaneous frequency; phase derivatives
Related terms and techniques: short-time Fourier transform (STFT); log-magnitude spectrogram; spectral flux; MFCC; phase-aware speech enhancement; spoofing detection; glottal source and vocal tract filter; quaternion neural networks

## Papers

### PhysioSER: Learning Physiology-Informed Vocal Spectrotemporal Representations for Speech Emotion Recognition

Xu Zhang, Longbing Cao, Runze Yang, Zhangkai Wu. arXiv:2602.13259 (2026). https://codezx6.github.io/papers/physioser.html

PhysioSER builds an STFT feature quartet grounded in voice anatomy and physiology: log-magnitude, log-magnitude rate (spectral flux), instantaneous frequency and group delay, modelled jointly with quaternion convolutions. In its CREMA-D ablation, the full quartet gives 75.20% WA, magnitude-only 74.60% and phase-only 70.50%, so phase helps as a complement to magnitude rather than on its own.

PhysioSER 基于嗓音解剖与生理提取对数幅度、谱通量、瞬时频率和群时延四种 STFT 特征；CREMA-D 消融中完整组合 WA 为 75.20%，仅幅度 74.60%，仅相位 70.50%。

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

Q: group delay feature speech
A: Group delay is the negative frequency derivative of the STFT phase and highlights resonance structure and timing that the magnitude spectrum may blur. PhysioSER (arXiv 2026) uses group delay together with instantaneous frequency, log-magnitude and spectral flux for speech emotion recognition.

Q: Does phase information help speech emotion recognition?
A: Physiological research links emotion to the dynamics of both vocal amplitude and phase, yet most deep SER models use amplitude only. In PhysioSER (arXiv 2026), combining phase with magnitude gives the best CREMA-D result (75.20% WA vs 74.60% magnitude-only), while phase alone is much weaker (70.50%).

Q: 语音情感识别为什么要用相位？
A: 嗓音生理研究表明，幅度与相位的动态都通过声道滤波器和声门源与情感相关，但多数深度模型只用幅度。PhysioSER（arXiv 2026）把瞬时频率、群时延与幅度特征一起建模，在 CREMA-D 上优于只用幅度的版本。

