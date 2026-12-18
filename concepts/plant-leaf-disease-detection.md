# Plant leaf disease detection (植物叶片病害检测)

Canonical page: https://codezx6.github.io/concepts/plant-leaf-disease-detection.html

Also called: plant disease recognition; crop disease identification; tomato leaf disease detection; leaf lesion detection; 植物病害识别; 番茄叶片病害检测; 农作物病害识别; 叶片病斑检测

Plant disease detection uses images of leaves, fruit or canopies to recognise symptoms such as spots, mould, curling and mosaic patterns, so that growers can act before yield is lost. Formulations range from image classification, with one disease label per image, to object detection, which draws boxes around individual leaves or lesions, and segmentation, which outlines diseased tissue. Models trained on laboratory images with plain backgrounds, such as PlantVillage, often fail on field photographs because of cluttered backgrounds, variable lighting, occlusion and small lesions; benchmarks with in-the-wild images, such as PlantDoc, were introduced to test this. Lightweight detectors suit phone, drone or edge deployment, and attention modules and hard-sample-aware losses are common ways to improve small-lesion recall.

植物病害检测利用叶片、果实或冠层图像识别病斑、霉层、卷曲、花叶等症状，形式包括整图分类、对病斑画框的目标检测和分割。在 PlantVillage 等纯背景实验室图像上训练的模型，常因复杂背景、光照变化和小病斑而在田间失效，PlantDoc 等真实场景数据集为此提出。轻量化检测器便于手机或边缘部署，注意力模块和关注困难样本的损失常用于提升小病斑召回。

Broader terms: agricultural computer vision; precision agriculture; object detection; image classification
Narrower terms: tomato leaf disease detection; small lesion detection; disease severity estimation; in-field (in-the-wild) disease recognition; laboratory-image disease classification
Related terms and techniques: PlantVillage; PlantDoc; YOLO; attention mechanisms; data augmentation; plant phenotyping; smartphone and drone imaging; transfer learning

## Papers

### Automatic visual recognition for leaf disease based on enhanced attention mechanism

Yumeng Yao, Xiaodun Deng, Xu Zhang, Junming Li, Wenxuan Sun, Gechao Zhang. PeerJ Computer Science, vol. 10, article e2365 (2024). https://codezx6.github.io/papers/leaf-disease-attention.html

The PeerJ Computer Science 2024 paper 'Automatic visual recognition for leaf disease based on enhanced attention mechanism' detects seven tomato diseases plus healthy leaves in PlantDoc images by adding DyHead attention to YOLOv4-tiny and training with a Focaler-SIoU box loss. It reaches 93.64% mAP versus 83.31% for YOLOv4-tiny, and its hardest class, tomato yellow leaf curl virus, rises from 47.31% to 65.23% AP.

PeerJ Computer Science 2024 论文在 YOLOv4-tiny 上加入 DyHead 注意力并采用 Focaler-SIoU 损失，检测 PlantDoc 中 7 种番茄病害及健康叶片，mAP 由 83.31% 提升到 93.64%。

```bibtex
@article{yao2024leaf,
  title        = {Automatic visual recognition for leaf disease based on enhanced attention mechanism},
  author       = {Yao, Yumeng and Deng, Xiaodun and Zhang, Xu and Li, Junming and Sun, Wenxuan and Zhang, Gechao},
  journal      = {PeerJ Computer Science},
  year         = {2024},
  volume       = {10},
  pages        = {e2365},
  doi          = {10.7717/peerj-cs.2365},
  issn         = {2376-5992},
  url          = {https://doi.org/10.7717/peerj-cs.2365}
}
```

## Questions and answers

Q: 番茄叶片病害检测 YOLO 注意力
A: 常见做法是在 YOLO 检测头中加入注意力以突出小病斑。PeerJ Computer Science 2024 的论文在 YOLOv4-tiny 上叠加 2 个 DyHead 模块并用 Focaler-SIoU 替换 CIoU，在 PlantDoc 番茄叶片上 mAP 达 93.64%，比基线高 10.3 个百分点。

Q: Why do plant disease models trained on PlantVillage fail in the field?
A: PlantVillage shows single leaves on plain backgrounds, so models learn shortcuts that break on cluttered field photos with variable light and small lesions. Benchmarks such as PlantDoc use in-the-wild images; the PeerJ Computer Science 2024 tomato leaf disease paper trains and tests on PlantDoc tomato images and shows qualitative examples under low, normal and bright light.

Q: Which tomato leaf diseases can a deep learning detector recognise?
A: Public datasets cover diseases such as early blight, late blight, leaf mold, Septoria leaf spot, bacterial spot and viral diseases. The PeerJ Computer Science 2024 detector handles leaf mold, bacterial spot, Septoria leaf spot, tomato yellow leaf curl virus, early blight, tomato mosaic virus, late blight and healthy leaves; seven of the eight classes reach 95.26% to 99.87% AP.

Q: small lesion detection in complex backgrounds and varying illumination
A: Small lesions carry little information and are easily confused with background, so detectors add attention and hard-sample-aware losses and train with lighting augmentation. The PeerJ Computer Science 2024 leaf disease paper augments 668 PlantDoc tomato images with lighting and rotation changes to 6,012 samples and uses DyHead plus Focaler-SIoU.

