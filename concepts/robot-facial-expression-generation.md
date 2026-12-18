# Robot facial expression generation (机器人面部表情生成)

Canonical page: https://codezx6.github.io/concepts/robot-facial-expression-generation.html

Also called: robotic facial expression synthesis; humanoid facial expression control; robot face animation; expressive robot face; facial expression imitation for robots; 机器人表情生成; 仿人机器人面部表情; 表情机器人控制

Robot facial expression generation is the task of producing facial expressions and facial behaviour on a physical robot head, typically a human-like face whose skin is moved by motors or servos. Inputs can be an emotion label, text or speech, a human performer's face, or a digital avatar's expression parameters; the output is a sequence of actuator commands. The task combines facial expression modeling from graphics and vision with robotics: expressions must be mapped onto a limited number of degrees of freedom, respect mechanical limits, be calibrated per robot and run in real time. Methods range from hand-designed rules and preset expressions to learned mappings and reinforcement or imitation learning. Evaluation uses geometric error, recognisability of the intended emotion and user studies.

机器人面部表情生成是在实体机器人头部（通常由电机或舵机驱动皮肤的类人脸）上产生面部表情与行为。输入可以是情感标签、文本或语音、真人面部或数字化身的表情参数，输出为执行器指令序列。该任务需要把表情映射到有限自由度、满足机械约束、逐台标定并实时运行；方法涵盖手工规则、预设表情、学习式映射及强化与模仿学习。

Broader terms: human-robot interaction; affective robotics; facial animation; humanoid robotics
Narrower terms: expression retargeting to actuators; lip synchronization on robot faces; emotion-driven expression generation; facial expression imitation; learning-based expression control; real-time expression control
Related terms and techniques: facial behavior modeling; 3D Morphable Models and blendshapes; Facial Action Coding System (FACS); talking-head generation; X2C dataset; Ameca; uncanny valley

## Papers

### Facial Expression and Behavior Modeling from Digital Avatars to Expressive Humanoid Robots: A Review

Xu Zhang, Longbing Cao. ACM Computing Surveys (2026). https://codezx6.github.io/papers/expressive-humanoid-faces-survey.html

The ACM Computing Surveys review surveys this task: it groups control strategies into direct mapping and retargeting, abstract generation from semantic or multimodal inputs (emotion labels, text, audio), and learning-based optimization and adaptation, and analyses deployment through parameter-to-actuator mapping, DoF adaptation, calibration and real-time operation.

该综述将表情控制策略分为直接映射与重定向、基于语义或多模态输入的抽象生成、基于学习的优化与适应，并分析参数到执行器映射、自由度适配、标定与实时运行。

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

### DUET: Unified Dual-Space Emotion Control for Diffusion and Flow-Matching Driven Text-to-Speech

Xu Zhang, Longbing Cao, Zhangkai Wu. NeurIPS 2026. https://codezx6.github.io/papers/duet.html

In DUET's robot deployment, emotion-matched facial expression presets and phoneme-to-viseme lip synchronization accompany the generated emotional speech on Ameca.

DUET 在 Ameca 上部署时，情感语音配合情感匹配的表情预设和音素到视位的唇形同步。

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

PhysioSER's deployment maps the recognised vocal emotion directly to Ameca's facial expressions in real time, without automatic speech recognition.

PhysioSER 在 Ameca 上实时将识别出的语音情感直接映射为面部表情，无需语音识别。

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

Q: How do humanoid robots make facial expressions?
A: Robots such as Ameca move a flexible skin with many small actuators; software maps an expression representation (presets, action units, landmarks or blendshape coefficients) to actuator commands in real time. The review by Zhang and Cao (ACM Computing Surveys, 2026) analyses this pipeline from modeling paradigms through control strategies to deployment on hardware.

Q: Can NeRF or 3D Gaussian splatting avatars drive a physical robot face?
A: Not directly so far. According to the review by Zhang and Cao (ACM Computing Surveys, 2026), only the parametric paradigm (3DMMs, blendshapes) and its intersection with generative models have been demonstrated on a physical robot face; volumetric and neural implicit models such as NeRF, 3D Gaussian splatting and SDF remain screen-based because they lack actuator-aligned control.

Q: Can a robot choose its facial expression from the user's voice?
A: Yes: a speech emotion recognizer can select or drive the robot's expression. PhysioSER (arXiv 2026) does this in real time on the Ameca humanoid, mapping vocal emotion directly to facial expressions without speech recognition.

Q: 机器人面部表情生成有哪些方法？
A: 主要有三类：直接映射与重定向（把人脸或化身的表情参数映射到执行器）、基于情感标签、文本或音频的抽象生成，以及基于强化学习、模仿学习或用户反馈的优化与适应。Zhang 与 Cao 的综述（ACM Computing Surveys 2026）对此做了系统梳理，并分析标定、自由度适配与实时部署。

