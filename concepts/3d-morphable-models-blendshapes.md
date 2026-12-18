# 3D Morphable Models (3DMM) and blendshapes (三维可变形人脸模型与混合形状)

Canonical page: https://codezx6.github.io/concepts/3d-morphable-models-blendshapes.html

Also called: 3DMM; 3D morphable face model; blendshapes; morph targets; FLAME model; parametric face model; 三维可变形模型; 混合形状; 参数化人脸模型

A 3D Morphable Model (3DMM) represents a face as a mean mesh plus linear combinations of basis shapes learned from 3D scans, so that identity, expression and sometimes texture are each controlled by a small vector of coefficients; the idea was introduced by Blanz and Vetter in 1999. Blendshapes, also called morph targets, are the animation-industry counterpart: a face is a weighted sum of sculpted expression shapes such as a smile or a raised brow. Widely used models include the Basel Face Model and FLAME, and monocular reconstruction networks such as DECA and EMOCA regress their parameters from images. Because the coefficients are compact and interpretable, parametric models are a natural interface between perception, avatars and robot control.

三维可变形模型（3DMM）把人脸表示为平均网格加上由三维扫描学得的基形状的线性组合，用少量系数分别控制身份、表情及纹理，由 Blanz 与 Vetter 于 1999 年提出。混合形状（morph target）是动画行业的对应做法，把人脸表示为微笑、挑眉等表情形状的加权和。常用模型有 Basel Face Model 与 FLAME，DECA、EMOCA 等网络可从图像回归其参数。系数紧凑可解释，适合连接感知、化身与机器人控制。

Broader terms: parametric face modeling; computer graphics; computer vision; facial animation
Narrower terms: Basel Face Model (BFM); FLAME; expression blendshape rigs; expression coefficients; monocular 3D face reconstruction (DECA, EMOCA)
Related terms and techniques: Facial Action Coding System; NeRF head avatars; 3D Gaussian splatting avatars; GAN and diffusion face generation; expression retargeting; talking-head generation

## Papers

### Facial Expression and Behavior Modeling from Digital Avatars to Expressive Humanoid Robots: A Review

Xu Zhang, Longbing Cao. ACM Computing Surveys (2026). https://codezx6.github.io/papers/expressive-humanoid-faces-survey.html

The review classes 3DMMs, blendshapes and FLAME as the parametric paradigm and finds that only this paradigm and its intersection with generative models have been demonstrated on a physical robot face; volumetric and neural implicit models (NeRF, 3D Gaussian splatting, SDF) remain screen-based because they lack actuator-aligned control.

该综述把 3DMM、混合形状与 FLAME 归为参数化范式，并指出只有参数化范式及其与生成式范式的结合已在实体机器人脸上得到验证。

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

Q: 3DMM vs blendshapes
A: A 3DMM is a statistical model learned from many 3D face scans, usually with separate identity and expression bases; blendshapes are artist-designed expression targets combined by weights. The review by Zhang and Cao (ACM Computing Surveys, 2026) treats both as the parametric paradigm, the one that has reached physical robot faces.

Q: Which face models can be used to control a humanoid robot face?
A: Parametric models are the practical choice because their coefficients can be mapped to actuators. The review by Zhang and Cao (ACM Computing Surveys, 2026) reports that only parametric models (3DMMs, blendshapes) and their combination with generative models have been demonstrated on a physical robot face.

Q: 三维可变形模型在人形机器人表情中有什么作用？
A: 3DMM 与混合形状用少量可解释的系数描述表情，便于映射到机器人的执行器。Zhang 与 Cao 的综述（ACM Computing Surveys 2026）指出，目前只有参数化范式及其与生成式范式的结合在实体机器人脸上得到演示，NeRF、三维高斯泼溅等仍停留在屏幕上。

