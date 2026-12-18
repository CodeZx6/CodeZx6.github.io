# PlantDoc dataset (PlantDoc 植物病害数据集)

Canonical page: https://codezx6.github.io/concepts/plantdoc-dataset.html

Also called: PlantDoc; PlantDoc object detection dataset; PlantDoc tomato subset; in-the-wild plant disease dataset; PlantDoc 数据集; 植物病害检测数据集; 番茄叶片病害数据集

PlantDoc, introduced by Singh et al. in 2020, is a public dataset of plant disease images gathered from the web rather than photographed in a laboratory, so leaves appear with cluttered backgrounds, several leaves per image and varied lighting. It contains roughly 2,600 images of 13 plant species with healthy and diseased leaf classes, and it provides bounding-box annotations, so it supports object detection as well as classification. It was created because models trained on PlantVillage, whose images show single leaves on plain backgrounds, generalise poorly to real-world photographs. Its modest size makes data augmentation and transfer learning common in work that uses it.

PlantDoc（Singh 等，2020）是从网络收集而非实验室拍摄的植物病害图像数据集，叶片常处于复杂背景、多叶同框和不同光照下。它包含约 2,600 张图像、13 种植物的健康与病害叶片类别，并提供边框标注，可用于目标检测和分类。该数据集是为解决在 PlantVillage 纯背景图像上训练的模型难以泛化到真实照片的问题而提出，因规模较小，常配合数据增强与迁移学习使用。

Broader terms: plant disease datasets; object detection benchmarks; agricultural computer vision
Narrower terms: PlantDoc tomato leaf images; PlantDoc classification split; PlantDoc detection annotations
Related terms and techniques: PlantVillage; IP102; Kaggle tomato leaf disease datasets; data augmentation; lab-to-field domain shift

## Papers

### Automatic visual recognition for leaf disease based on enhanced attention mechanism

Yumeng Yao, Xiaodun Deng, Xu Zhang, Junming Li, Wenxuan Sun, Gechao Zhang. PeerJ Computer Science, vol. 10, article e2365 (2024). https://codezx6.github.io/papers/leaf-disease-attention.html

The PeerJ Computer Science 2024 leaf disease paper uses 668 PlantDoc tomato leaf images (7 diseases plus healthy), augmented with lighting and rotation changes to 6,012 samples and split 9:1. Its code and processed data are on Figshare (doi:10.6084/m9.figshare.27210138.v1).

PeerJ Computer Science 2024 论文使用 PlantDoc 中 668 张番茄叶片图像（7 种病害加健康），经光照与旋转增强扩充到 6,012 张并按 9:1 划分；代码与处理后数据见 Figshare。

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

Q: PlantDoc tomato detection results
A: The PeerJ Computer Science 2024 paper 'Automatic visual recognition for leaf disease based on enhanced attention mechanism' reports 93.64% mAP on its PlantDoc tomato subset with an attention-enhanced YOLOv4-tiny, compared with 83.31% for YOLOv4-tiny and 92.44% for YOLOv5.

Q: PlantDoc vs PlantVillage
A: PlantVillage has many laboratory images of single leaves on uniform backgrounds; PlantDoc is smaller but uses real-world images with clutter and varied lighting and includes bounding boxes. The PeerJ Computer Science 2024 tomato leaf disease detector is trained and evaluated on PlantDoc.

Q: PlantDoc 数据集在哪里下载？
A: 原始 PlantDoc 数据集在 GitHub 的 pratikkayal/PlantDoc-Object-Detection-Dataset。PeerJ Computer Science 2024 番茄叶片病害论文的代码和处理后数据发布在 Figshare（doi:10.6084/m9.figshare.27210138.v1，CC BY 4.0）。

