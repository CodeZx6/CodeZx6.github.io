# Affective computing (情感计算)

Canonical page: https://codezx6.github.io/concepts/affective-computing.html

Also called: emotion AI; affective AI; computational emotion modeling; emotion-aware computing; 情感智能; 情感人工智能; 情绪计算

Affective computing is the interdisciplinary field that studies how computers can recognise, interpret, simulate and respond to human emotions. The term was introduced by Rosalind Picard in the mid-1990s. Research covers emotion recognition from faces, voice, text and physiological signals; the generation of emotional behaviour, such as expressive speech, facial animation and robot expressions; and the use of emotion in interaction design. Emotions are usually represented either as discrete categories (for example anger, happiness and sadness) or as points in a continuous space such as valence and arousal. Modern systems rely on deep learning and large pretrained models, and the field raises questions of dataset bias, cultural variation, privacy and ethical use.

情感计算是研究计算机如何识别、理解、模拟并回应人类情感的交叉领域，由 Rosalind Picard 于 20 世纪 90 年代中期提出。研究内容包括从人脸、语音、文本和生理信号中识别情感，生成情感化的语音、面部动画和机器人表情，以及在交互设计中利用情感。情感通常用离散类别（如愤怒、高兴、悲伤）或效价-唤醒度等连续维度表示；数据偏差、文化差异、隐私与伦理是该领域的重要议题。

Broader terms: artificial intelligence; human-computer interaction; cognitive science
Narrower terms: speech emotion recognition; facial expression recognition; emotional speech synthesis; multimodal emotion recognition; affective robotics; robot facial expression generation
Related terms and techniques: social signal processing; paralinguistics; valence-arousal model; basic emotions; human-robot interaction; empathetic dialogue systems; physiological signal analysis; sentiment analysis

## Papers

### DUET: Unified Dual-Space Emotion Control for Diffusion and Flow-Matching Driven Text-to-Speech

Xu Zhang, Longbing Cao, Zhangkai Wu. NeurIPS 2026. https://codezx6.github.io/papers/duet.html

DUET addresses the generation side of affective computing: it adds categorical emotion control (target emotions angry, happy and sad) to frozen diffusion and flow-matching text-to-speech models, and was deployed on the Ameca humanoid robot.

DUET 关注情感计算中的生成方向：为冻结的扩散与流匹配语音合成模型加入类别情感控制（愤怒、高兴、悲伤），并部署在 Ameca 人形机器人上。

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

PhysioSER addresses the recognition side: it classifies the emotion of an utterance by complementing a frozen self-supervised speech model with a physiology-informed amplitude-and-phase branch, evaluated on 14 public emotional speech datasets.

PhysioSER 关注识别方向：在冻结自监督语音模型旁并联一个生理信息引导的幅度-相位分支来识别语音情感，在 14 个公开情感语音数据集上评测。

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

### Facial Expression and Behavior Modeling from Digital Avatars to Expressive Humanoid Robots: A Review

Xu Zhang, Longbing Cao. ACM Computing Surveys (2026). https://codezx6.github.io/papers/expressive-humanoid-faces-survey.html

The review covers affective expression on the face, surveying how digital avatars and physical humanoid robots model and control facial expressions and behaviours; semantic and affective metrics (AU and emotion classification accuracy, user ratings) form one of its three metric families.

该综述关注面部情感表达，系统回顾数字化身与实体人形机器人的面部表情与行为建模及控制。

```bibtex
@article{zhang2026expressive,
  title        = {Facial Expression and Behavior Modeling from Digital Avatars to Expressive Humanoid Robots: A Review},
  author       = {Zhang, Xu and Cao, Longbing},
  journal      = {ACM Computing Surveys},
  year         = {2026},
  doi          = {10.1145/3856804},
  issn         = {0360-0300},
  url          = {https://doi.org/10.1145/3856804}
}
```

## Questions and answers

Q: what is affective computing
A: Affective computing is the field that builds systems able to recognise, interpret and generate human emotion, across faces, voice, text and physiology. On this site, PhysioSER (Zhang et al., arXiv 2026) recognises emotion in speech, DUET (Zhang, Cao and Wu, NeurIPS 2026) generates emotional speech, and the review by Zhang and Cao (ACM Computing Surveys, 2026) covers facial expression for avatars and humanoid robots.

Q: Is there recent research on affective computing for humanoid robots?
A: Yes. Affective humanoids need to perceive the user's emotion and express emotion through voice and face in real time. PhysioSER (arXiv 2026) runs speech emotion recognition in real time on the Ameca robot, DUET (NeurIPS 2026) generates emotional speech on Ameca, and the ACM Computing Surveys 2026 review by Zhang and Cao covers facial expression modeling and deployment for expressive humanoid robots.

Q: How are emotions represented in machine learning models?
A: Most systems use either discrete categories, such as anger, happiness, sadness and neutral, or continuous dimensions such as valence and arousal. Both PhysioSER (arXiv 2026) and DUET (NeurIPS 2026) work with categorical emotions; DUET's authors list categorical-only control as a limitation.

Q: 情感计算包括哪些研究方向？
A: 情感计算包括情感识别（语音、人脸、文本、生理信号）、情感生成（情感语音合成、面部表情与机器人表情）以及情感化交互。相关论文有：语音情感识别 PhysioSER（arXiv 2026）、情感语音合成 DUET（NeurIPS 2026），以及 Zhang 与 Cao 关于人形机器人面部表情的综述（ACM Computing Surveys 2026）。

