# Facial expression retargeting to robot actuators (面部表情重定向与执行器映射)

Canonical page: https://codezx6.github.io/concepts/facial-expression-retargeting.html

Also called: expression retargeting; facial motion retargeting; AU-to-actuator mapping; parameter-to-actuator mapping; avatar-to-robot expression transfer; 表情重定向; 表情迁移; 执行器映射

Expression retargeting transfers a facial expression from a source face, such as a human performer, a video or a digital avatar, to a target face with a different shape or control structure. For animated characters the target is a rig of blendshapes or bones; for a physical robot it is a set of motors or servos under a flexible skin. Expressions are commonly represented by facial landmarks, Facial Action Coding System (FACS) action units or blendshape coefficients, and then mapped to actuator positions through hand-designed rules or a model learned from paired data. Because a robot face has far fewer degrees of freedom than a human face, and its actuators are coupled and nonlinear, the mapping needs DoF adaptation, calibration and real-time execution.

表情重定向把源人脸（真人、视频或数字化身）的表情迁移到形状或控制结构不同的目标脸上：动画角色的目标是混合形状或骨骼绑定，实体机器人的目标是皮肤下的电机或舵机。表情常用关键点、FACS 动作单元或混合形状系数表示，再经手工规则或学习模型映射为执行器位置。机器人自由度远少于人脸且执行器耦合、非线性，因此需要自由度适配、标定与实时执行。

Broader terms: robot facial expression generation; facial animation; motion retargeting
Narrower terms: direct rule-based mapping; learned mapping from landmarks or blendshapes to motor commands; degree-of-freedom (DoF) adaptation; per-robot calibration
Related terms and techniques: Facial Action Coding System (FACS); action units; 3D Morphable Models and blendshapes; motion capture; X2C dataset; imitation learning; sim-to-real transfer

## Papers

### Facial Expression and Behavior Modeling from Digital Avatars to Expressive Humanoid Robots: A Review

Xu Zhang, Longbing Cao. ACM Computing Surveys (2026). https://codezx6.github.io/papers/expressive-humanoid-faces-survey.html

The review treats direct mapping and retargeting as one of three families of expression control strategies, and analyses parameter-to-actuator mapping and DoF adaptation, calibration and mechanical realism as core deployment problems. It highlights X2C, which provides 100,000 image-control pairs with actuator-level annotations from the Ameca robot.

该综述把直接映射与重定向列为三类表情控制策略之一，并把参数到执行器映射、自由度适配与标定作为部署核心问题；文中重点介绍提供 10 万对带执行器级标注的 Ameca 图像-控制数据集 X2C。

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

Q: how to map facial action units to robot motors
A: A common pipeline extracts action units, landmarks or blendshape coefficients from a face, maps them to servo positions with rules or a learned regressor, then adapts to the robot's degrees of freedom and calibrates per robot. The review by Zhang and Cao (ACM Computing Surveys, 2026) analyses these steps under direct mapping and retargeting and parameter-to-actuator mapping.

Q: Is there a dataset for learning robot facial expression control?
A: Most facial expression datasets were built for analysis, not robot control. The review by Zhang and Cao (ACM Computing Surveys, 2026) highlights X2C, with 100,000 image-control pairs annotated at the actuator level on the Ameca robot.

Q: 数字人的表情怎么迁移到实体机器人上？
A: 一般先用关键点、动作单元或混合形状系数表示表情，再映射到机器人的执行器，并做自由度适配与标定以满足实时与机械约束。Zhang 与 Cao 的综述（ACM Computing Surveys 2026）从部署角度系统分析了这一虚拟到实体的差距。

