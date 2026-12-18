# Activation steering (representation steering) (激活引导（表征引导）)

Canonical page: https://codezx6.github.io/concepts/activation-steering.html

Also called: representation steering; steering vectors; activation addition; inference-time intervention; hidden-state steering; 激活引导; 表征引导; 隐状态操控; 推理时干预

Activation steering changes the behaviour of a frozen neural network at inference time by adding a vector to its intermediate activations (hidden states), shifting them along a direction associated with a target concept. The direction is often obtained from the difference between mean activations for contrasting inputs, or from the weight vector of a linear probe trained to decode the concept from hidden states. The approach assumes that the concept is represented approximately linearly in the model's representation space. Practical choices include which layer to steer, how strongly to scale the vector and at which positions or time steps to apply it. Steering was popularised for large language models, for example activation addition and inference-time intervention, and has since been applied to image, audio and speech generators.

激活引导是在推理时向冻结神经网络的中间激活（隐状态）加上一个向量，使其沿目标概念的方向移动，从而改变模型行为而无需微调。方向通常来自对比输入的平均激活之差，或来自在隐状态上训练的线性探针权重，前提是概念在表示空间中近似线性。实践中需选择作用层、缩放强度和作用位置；该方法先在大语言模型中流行，后被用于图像、音频与语音生成。

Broader terms: representation engineering; interpretability; controllable generation; inference-time intervention
Narrower terms: difference-of-means steering vectors; probe-derived steering directions; layer selection for steering; emotion steering in TTS
Related terms and techniques: linear probing; linear representation hypothesis; activation patching; classifier guidance; concept erasure; EmoSteer-TTS

## Papers

### DUET: Unified Dual-Space Emotion Control for Diffusion and Flow-Matching Driven Text-to-Speech

Xu Zhang, Longbing Cao, Zhangkai Wu. NeurIPS 2026. https://codezx6.github.io/papers/duet.html

DUET's hidden-state steering is activation steering for speech synthesis: linear probes on frozen TTS hidden states choose the most discriminative layer and give the emotion direction, and the steering vector is scaled to the hidden-state norm. On F5-TTS the emotion direction is nearly orthogonal to speaker identity (absolute cosine similarity 0.029), and removing steering lowers ESD emotion accuracy from 64.9% to 40.6%.

DUET 的隐状态操控就是语音合成中的激活引导：用线性探针选择最具判别性的层并得到情感方向；在 F5-TTS 上去掉操控会使 ESD 平均情感准确率从 64.9% 降到 40.6%。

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

Q: what is activation steering
A: Activation steering adds a learned direction vector to a frozen model's hidden states during inference to push its output toward a concept, without changing the weights. DUET (Zhang, Cao and Wu, NeurIPS 2026) applies it to text-to-speech, steering frozen TTS hidden states along an emotion direction.

Q: Does activation steering work for text-to-speech or diffusion models?
A: Yes, if the target attribute is linearly represented in the hidden states. DUET (NeurIPS 2026) finds that emotion is a linearly decodable direction in frozen diffusion and flow-matching TTS models and steers along it at each generation step; its authors note it is weaker for temporally concentrated emotions such as anger, because one uniform direction is applied across positions.

Q: How do you find a steering direction?
A: Typical recipes take the difference of mean activations between examples with and without the concept, or train a linear probe on hidden states and use its weight vector, then pick the layer where the concept is most decodable. DUET (NeurIPS 2026) uses probe-derived emotion directions at the most discriminative layer, scaled to the hidden-state norm.

Q: 激活引导和微调有什么区别？
A: 微调会更新模型权重，激活引导则保持权重冻结，只在推理时沿某个方向修改隐状态，成本更低、可即插即用。DUET（NeurIPS 2026）用这种方式为冻结的扩散与流匹配 TTS 加入情感控制，只训练轻量线性探针。

