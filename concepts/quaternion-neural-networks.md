# Quaternion neural networks (四元数神经网络)

Canonical page: https://codezx6.github.io/concepts/quaternion-neural-networks.html

Also called: QNN; quaternion convolution; quaternion CNN; hypercomplex neural networks; Hamilton product layers; 四元数神经网络; 四元数卷积; 超复数神经网络

Quaternion neural networks represent features and weights as quaternions, four-component hypercomplex numbers of the form a + bi + cj + dk, and combine them with the Hamilton product instead of ordinary real multiplication. Because the Hamilton product mixes all four components using a shared set of weights, a quaternion layer models interactions among four related input channels jointly and needs about a quarter of the parameters of a real-valued layer of the same input and output size. Quaternion convolutional, recurrent and fully connected layers, with quaternion-specific batch normalization and activations, have been used for colour images, 3D rotations, multichannel audio and speech recognition. They extend complex-valued networks, which are a natural fit for amplitude-phase data.

四元数神经网络把特征和权重表示为 a + bi + cj + dk 形式的四元数，并用 Hamilton 乘积代替普通实数乘法。Hamilton 乘积用共享权重混合四个分量，因此能联合建模四个相关通道之间的交互，参数量约为同尺寸实值层的四分之一。四元数卷积、循环与全连接层及相应的批归一化和激活函数已用于彩色图像、三维旋转、多通道音频和语音识别，是复值网络的推广。

Broader terms: hypercomplex-valued neural networks; deep learning architectures; complex-valued neural networks (generalisation)
Narrower terms: quaternion convolutional networks; quaternion recurrent networks; quaternion batch normalization; parameterized hypercomplex multiplication (PHM) layers
Related terms and techniques: complex-valued neural networks; multichannel signal modeling; parameter efficiency; phase-aware speech features; spectrotemporal representation learning

## Papers

### PhysioSER: Learning Physiology-Informed Vocal Spectrotemporal Representations for Speech Emotion Recognition

Xu Zhang, Longbing Cao, Runze Yang, Zhangkai Wu. arXiv:2602.13259 (2026). https://codezx6.github.io/papers/physioser.html

PhysioSER's Quaternion Spectrotemporal Encoder (QSE) embeds each time-frequency bin as one quaternion, Q = M + iρ + j f_inst + k τ_g (log-magnitude, spectral flux, instantaneous frequency, group delay), and applies Hamilton-product convolutions, quaternion batch normalization and radial qReLU. Replacing it with a real-valued CNN of comparable size lowers CREMA-D weighted accuracy from 75.20% to 72.78%.

PhysioSER 的四元数时频编码器把每个时频点嵌入为一个四元数（对数幅度、谱通量、瞬时频率、群时延），用 Hamilton 四元数卷积建模；换成同规模实值 CNN 后 CREMA-D 加权准确率由 75.20% 降到 72.78%。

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

Q: quaternion convolution for audio
A: Quaternion convolutions treat four related channels as one hypercomplex value, so a single shared kernel captures their interactions with fewer parameters. PhysioSER (arXiv 2026) uses them to jointly encode four STFT features of the voice for speech emotion recognition.

Q: Why use quaternions instead of a normal CNN?
A: A real-valued CNN treats input channels independently and learns their interactions from scratch, while the Hamilton product imposes a structured coupling among four components. In PhysioSER's CREMA-D ablation (arXiv 2026), the quaternion encoder reaches 75.20% WA versus 72.78% for a real-valued CNN of comparable size.

Q: 四元数网络适合处理什么样的数据？
A: 适合四个分量彼此相关、需要联合建模的数据，例如彩色图像的通道、三维旋转或多通道信号。PhysioSER（arXiv 2026）把语音的幅度与相位相关的四种特征组成四元数，用于语音情感识别。

