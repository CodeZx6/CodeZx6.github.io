# Classifier guidance in diffusion and flow models (分类器引导)

Canonical page: https://codezx6.github.io/concepts/classifier-guidance.html

Also called: classifier guidance; gradient guidance; training-free guidance; classifier-guided sampling; recognizer guidance; 分类器引导; 梯度引导; 免训练引导

Classifier guidance steers the sampling of a diffusion or score-based model toward a desired attribute by adding the gradient of a classifier's log-probability for that attribute to the model's update at each step. In the original formulation (Dhariwal and Nichol, 2021) the classifier is trained on noisy inputs. Training-free variants instead apply an off-the-shelf classifier or recognizer to the model's estimate of the clean sample and backpropagate through it; this also works when the classifier operates in another domain, provided the mapping to that domain is differentiable. Classifier-free guidance (Ho and Salimans, 2022) avoids an external classifier by combining conditional and unconditional predictions of one model. Stronger guidance increases attribute fidelity but can reduce sample quality.

分类器引导在扩散或分数模型的每个采样步加入分类器对目标属性对数概率的梯度，使生成结果偏向该属性。原始方法（Dhariwal 与 Nichol，2021）需在加噪输入上训练分类器；免训练变体则把现成分类器作用在模型对干净样本的估计上并反传梯度，只要映射可微，分类器可工作在其他域。无分类器引导（Ho 与 Salimans，2022）则组合条件与无条件预测。引导越强，属性越明显，但样本质量可能下降。

Broader terms: diffusion models; controllable generation; conditional sampling
Narrower terms: noise-aware classifier guidance; training-free guidance with off-the-shelf classifiers; guidance on the predicted clean sample; recognizer-guided speech generation
Related terms and techniques: classifier-free guidance; score-based generative models; flow matching; differentiable vocoder; Vocos; emotion2vec; activation steering

## Papers

### DUET: Unified Dual-Space Emotion Control for Diffusion and Flow-Matching Driven Text-to-Speech

Xu Zhang, Longbing Cao, Zhangkai Wu. NeurIPS 2026. https://codezx6.github.io/papers/duet.html

DUET's mel-space guidance is a training-free form of recognizer guidance: at each step, emotion2vec gradients are backpropagated through the Vocos vocoder to the clean mel estimate, combined with hidden-state steering in one update. Removing it on F5-TTS with ESD lowers average emotion accuracy from 64.9% to 45.4%, and the authors attribute part of the naturalness gap to Qwen3-TTS (NMOS 3.83 vs 4.18) to the slight spectral perturbation it introduces.

DUET 的梅尔谱空间引导是一种免训练的识别器引导：emotion2vec 的梯度经 Vocos 声码器反传到干净梅尔谱估计；去掉它会使 F5-TTS 在 ESD 上的平均情感准确率从 64.9% 降到 45.4%。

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

Q: classifier guidance vs classifier-free guidance
A: Classifier guidance adds gradients from a separate classifier at each sampling step; classifier-free guidance mixes conditional and unconditional predictions of the generator itself and needs conditioning labels at training time. For a frozen model trained without emotion labels, classifier-style guidance is the available option; DUET (NeurIPS 2026) uses emotion-recognizer gradients on a frozen TTS model.

Q: How can a speech emotion recognizer guide a TTS model that outputs mel spectrograms?
A: If the recognizer takes waveforms, the mel estimate can be converted to audio with a differentiable vocoder and the recognizer's gradient backpropagated to the mel. DUET (NeurIPS 2026) does this with emotion2vec and the Vocos vocoder, applying the gradient to the clean mel estimate at each step.

Q: 梅尔谱引导会影响语音自然度吗？
A: 会有一定影响：引导梯度会轻微扰动频谱。DUET（NeurIPS 2026）的听测中情感恰当性 EMOS 最高（3.93），但自然度 NMOS 为 3.83，低于 Qwen3-TTS（4.18），作者将差距归因于梅尔谱引导带来的轻微频谱扰动。

