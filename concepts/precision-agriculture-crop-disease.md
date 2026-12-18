# Precision agriculture and smart farming (精准农业与智慧农业)

Canonical page: https://codezx6.github.io/concepts/precision-agriculture-crop-disease.html

Also called: smart agriculture; smart farming; digital agriculture; agricultural AI; AI for crop disease monitoring; 精准农业; 智慧农业; 数字农业; 农业人工智能

Precision agriculture manages fields at fine spatial and temporal resolution instead of treating a whole field uniformly. It combines sensing, such as satellite, drone and ground imagery, soil and weather sensors and satellite-guided machinery, with data analysis and targeted action such as variable-rate fertiliser, irrigation or pesticide application. Computer vision supports it through crop and weed recognition, pest and disease detection, fruit counting and phenotyping, while remote sensing, including multispectral and hyperspectral imaging, supports crop-type mapping and stress monitoring. Smart farming is a broader term that adds connectivity and automation. Practical systems must cope with changing outdoor light and backgrounds and often run on low-power edge devices.

精准农业以精细的时空分辨率管理农田，结合卫星、无人机与地面影像、土壤与气象传感器等感知手段，经数据分析后实施变量施肥、灌溉或施药。计算机视觉支撑作物与杂草识别、病虫害检测和表型分析，多光谱与高光谱遥感支撑作物制图和胁迫监测。智慧农业进一步强调联网与自动化，实际系统需适应户外光照变化并常运行在边缘设备上。

Broader terms: agricultural technology (AgTech); applied artificial intelligence; Internet of Things
Narrower terms: crop disease monitoring; pest detection; weed detection; yield prediction; variable-rate application; crop-type mapping from remote sensing
Related terms and techniques: plant phenotyping; UAV (drone) imaging; hyperspectral crop mapping; edge AI; PlantVillage; PlantDoc; IP102

## Papers

### Automatic visual recognition for leaf disease based on enhanced attention mechanism

Yumeng Yao, Xiaodun Deng, Xu Zhang, Junming Li, Wenxuan Sun, Gechao Zhang. PeerJ Computer Science, vol. 10, article e2365 (2024). https://codezx6.github.io/papers/leaf-disease-attention.html

The PeerJ Computer Science 2024 tomato leaf disease detector aims at rapid and precise identification of tomato diseases for disease prevention and economic-loss reduction, running at 0.0110 s per image on a GTX 1080 Ti GPU. It is evaluated on PlantDoc images, not in a field deployment.

PeerJ Computer Science 2024 的番茄叶片病害检测方法面向病害快速精准识别与经济损失防控，在 GTX 1080 Ti 上单张图像 0.0110 秒；评测基于 PlantDoc 图像而非田间部署。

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

Q: computer vision applications in precision agriculture
A: Typical applications are disease and pest detection, weed mapping, fruit counting, phenotyping and crop-type mapping from drone or satellite imagery. One example of disease detection is the PeerJ Computer Science 2024 tomato leaf disease detector, which reaches 93.64% mAP on PlantDoc tomato leaves.

Q: real-time tomato disease detection for farmers
A: Real-time use needs a light detector that copes with field lighting and backgrounds. The PeerJ Computer Science 2024 paper extends YOLOv4-tiny with DyHead and Focaler-SIoU and runs at 0.0110 s per image on a GTX 1080 Ti GPU; it was tested on PlantDoc images rather than deployed in fields.

Q: 智慧农业中的病害识别用什么模型？
A: 多采用 YOLO 等轻量化目标检测模型，并加入注意力和数据增强以适应复杂背景与光照。PeerJ Computer Science 2024 的番茄叶片病害论文以 YOLOv4-tiny 为基础，加入 DyHead 与 Focaler-SIoU，mAP 达 93.64%。

