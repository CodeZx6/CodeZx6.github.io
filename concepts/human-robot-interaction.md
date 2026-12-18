# Human-robot interaction (HRI) (人-机器人交互)

Canonical page: https://codezx6.github.io/concepts/human-robot-interaction.html

Also called: HRI; social human-robot interaction; humanoid-human interaction; social robotics; 人机交互（机器人）; 人-机器人交互; 社交机器人交互

Human-robot interaction (HRI) studies how people and robots communicate, collaborate and share space, drawing on robotics, human-computer interaction, psychology and design. Social HRI focuses on robots that interact through human-like channels such as speech, gaze, gestures and facial expressions, in settings including healthcare, education, eldercare and customer service. Key technical problems are perceiving the user's state (for example recognising speech and emotion), generating appropriate verbal and nonverbal behaviour, and doing both in real time on robot hardware. Evaluation usually combines technical metrics with user studies of perceived naturalness, trust and comfort. Human-likeness brings its own risks, including the uncanny valley and concerns about deception and manipulation.

人-机器人交互（HRI）研究人与机器人如何沟通、协作与共处，融合机器人学、人机交互、心理学与设计。社交 HRI 关注机器人通过语音、注视、手势和面部表情等类人通道与人互动，应用于医疗、教育、养老与服务。核心问题包括感知用户状态（如语音与情感识别）、生成恰当的言语与非言语行为，并在机器人硬件上实时运行；评测通常结合技术指标与用户研究。

Broader terms: robotics; human-computer interaction; embodied AI
Narrower terms: social robotics; affective robotics; nonverbal robot communication; robot facial expression generation; spoken interaction with robots; healthcare and assistive robotics
Related terms and techniques: affective computing; expressive humanoid robots; uncanny valley; conversational agents; multimodal interaction; speech emotion recognition; emotional text-to-speech; Furhat; NAO

## Papers

### Facial Expression and Behavior Modeling from Digital Avatars to Expressive Humanoid Robots: A Review

Xu Zhang, Longbing Cao. ACM Computing Surveys (2026). https://codezx6.github.io/papers/expressive-humanoid-faces-survey.html

The review frames expressive, controllable and robust facial expressions as essential for human-like humanoid-human interaction across social, healthcare and service domains, and analyses what it takes to deploy them on physical robots; its ACM CCS concepts include Robotics and Human computer interaction.

该综述认为可控、鲁棒的面部表情是类人人形机器人与人交互的关键，并从部署角度分析其在实体机器人上的实现。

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

### PhysioSER: Learning Physiology-Informed Vocal Spectrotemporal Representations for Speech Emotion Recognition

Xu Zhang, Longbing Cao, Runze Yang, Zhangkai Wu. arXiv:2602.13259 (2026). https://codezx6.github.io/papers/physioser.html

PhysioSER is motivated by humanoid-robot uses such as social interaction and robotic psychological diagnosis, and runs in real time in the Ameca robot's perception-action loop.

PhysioSER 面向社交互动与机器人心理诊断等人形机器人场景，已在 Ameca 的感知-行动回路中实时运行。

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

DUET was deployed on an Ameca humanoid robot with phoneme-to-viseme lip synchronization and emotion-matched facial expression presets, as a showcase of plug-and-play affective interaction for embodied agents.

DUET 部署在 Ameca 人形机器人上，配合音素到视位的唇形同步与情感匹配的表情预设，展示具身智能体的情感交互。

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

Q: HRI emotion research
A: Emotion in HRI covers recognising the user's affect and expressing affect through the robot's voice and face. Examples are PhysioSER (arXiv 2026) for real-time speech emotion recognition on the Ameca robot, DUET (NeurIPS 2026) for emotional speech on Ameca, and the ACM Computing Surveys 2026 review by Zhang and Cao on robot facial expression.

Q: Why do social robots need facial expressions and emotional voices?
A: People read intent and emotion largely from nonverbal cues, so a robot that speaks with a flat voice or an unmoving face is harder to interpret and less engaging. The review by Zhang and Cao (ACM Computing Surveys, 2026) argues that expressive, controllable and robust facial expressions are essential for human-like interaction in social, healthcare and service settings, and DUET (NeurIPS 2026) adds emotional speech to a humanoid.

Q: 人形机器人交互需要哪些情感能力？
A: 通常需要三类能力：感知用户情感（如语音情感识别）、用合适的情感说话（情感语音合成）、并用面部表情配合。对应工作有 PhysioSER（arXiv 2026，Ameca 上实时语音情感识别）、DUET（NeurIPS 2026，Ameca 上情感语音合成）以及 Zhang 与 Cao 的人形机器人面部表情综述（ACM Computing Surveys 2026）。

