# Emotional text-to-speech (情感语音合成)

Canonical page: https://codezx6.github.io/concepts/emotional-text-to-speech.html

Also called: emotional TTS; emotional speech synthesis; expressive speech synthesis; emotion-controllable TTS; affective speech generation; 情感 TTS; 情绪语音合成; 表现力语音合成; 情感可控语音合成

Emotional text-to-speech (TTS) generates speech from text so that it conveys a chosen emotion, such as anger, happiness or sadness, rather than a neutral reading style. Emotion is carried mainly by prosody (pitch, energy, duration and rhythm) and by voice quality. Common approaches condition a TTS model on emotion labels or learned emotion embeddings, transfer style from a reference recording, control emotion intensity with continuous values, or describe the desired style in a natural-language prompt. A recurring difficulty is that emotion is entangled with speaker identity and content in both data and model representations, so changing the emotion can change the voice. Systems are evaluated with emotion classifiers and with human ratings of naturalness and emotional appropriateness.

情感语音合成是让文本转语音系统以指定情感（如愤怒、高兴、悲伤）而非中性语气朗读。情感主要体现在韵律（音高、能量、时长、节奏）与音质上。常见方法包括以情感标签或情感嵌入为条件、从参考音频迁移风格、连续控制情感强度、用自然语言描述风格。主要难点是情感与说话人身份、内容相互纠缠；评测常用情感分类器准确率和人工自然度、情感恰当性评分。

Broader terms: text-to-speech (TTS); speech synthesis; controllable speech generation; affective computing
Narrower terms: emotion intensity control; reference-based emotion transfer; prompt- or instruction-based emotional TTS; emotion control of pretrained TTS without fine-tuning; cross-speaker emotion transfer; mixed-emotion synthesis
Related terms and techniques: speech emotion recognition; emotional voice conversion; prosody modeling; global style tokens; speaker-emotion disentanglement; CosyVoice2; EmoSphere++; EmoKnob; Qwen3-TTS; EmoSteer-TTS

## Papers

### DUET: Unified Dual-Space Emotion Control for Diffusion and Flow-Matching Driven Text-to-Speech

Xu Zhang, Longbing Cao, Zhangkai Wu. NeurIPS 2026. https://codezx6.github.io/papers/duet.html

DUET (NeurIPS 2026) adds emotion control to frozen diffusion and flow-matching TTS models without fine-tuning the backbone: it steers hidden states along a linearly decodable emotion direction and refines the mel estimate with emotion-recognizer gradients through a differentiable vocoder. With GradTTS on ESD it reaches 75.5% average emotion accuracy versus 46.8% for the strongest of 10 supervised emotional TTS baselines (Qwen3-TTS).

DUET（NeurIPS 2026）无需微调骨干即可为冻结的扩散与流匹配 TTS 加入情感控制；GradTTS 在 ESD 上平均情感准确率 75.5%，最强有监督基线 Qwen3-TTS 为 46.8%。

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

Q: emotional TTS methods
A: Main families are label- or embedding-conditioned TTS, reference-audio style transfer, intensity control, natural-language prompts, and inference-time control of a pretrained model. DUET (NeurIPS 2026) belongs to the last family: it steers the hidden states of a frozen diffusion or flow-matching TTS model and adds mel-space guidance from an emotion recognizer.

Q: How can I add emotion control to an existing TTS model without retraining it?
A: One option is inference-time control: find a direction in the model's hidden states that encodes emotion and shift generation along it, optionally guided by an emotion recognizer. DUET (Zhang, Cao and Wu, NeurIPS 2026) does this for frozen F5-TTS, Matcha-TTS, GradTTS, ProDiff and StableTTS; the only trained parts are lightweight linear probes on frozen hidden states.

Q: How is emotional TTS evaluated?
A: Objective evaluation runs speech emotion recognizers on the generated audio; subjective evaluation asks listeners to rate naturalness and emotional appropriateness, often as MOS scores. DUET (NeurIPS 2026) reports emotion accuracy averaged over HuBERT-large and WavLM-large recognizers that were not used for guidance, plus NMOS and EMOS from 20 listeners.

Q: 情感语音合成的难点是什么？
A: 主要难点是情感与说话人身份和文本内容纠缠，改变情感时容易改变音色，且带情感标注的数据有限。DUET（NeurIPS 2026）发现情感在冻结 TTS 的隐状态中是线性可解码的方向，并与说话人身份近乎正交（F5-TTS 上绝对余弦相似度 0.029），据此在不重训模型的情况下控制情感。

