# 🌴 Krishi-Palm — Agricultural Vision AI & Foliar Pathology Diagnostic Engine

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-Computer_Vision-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org/)
[![TensorFlow Lite](https://img.shields.io/badge/TensorFlow-Edge_MobileNetV3-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://www.tensorflow.org/lite)
[![Inference](https://img.shields.io/badge/Latency-%3C45ms%20Edge%20Inference-success?style=for-the-badge)](https://github.com/akashkumarsinghranchi)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

<br/>

> **Engineered by [Akash Kumar Singh](https://github.com/akashkumarsinghranchi)**  
> AI Systems Architect & Software Engineer · Sarala Birla University (SBU), Ranchi · Founder @ [Dilwado.com](https://dilwado.com)

</div>

---

## 🌟 Executive Overview & Agronomic Impact

**Krishi-Palm** is an edge-optimized computer vision system engineered to detect foliar crop diseases, nutrient deficiencies, and pest infestations in palm and arecanut agriculture.

Foliar infections such as *Bud Rot*, *Leaf Spot*, and *Yellow Leaf Disease* spread rapidly across agricultural belts in India, causing devastating crop yield losses before physical symptoms are diagnosed by field extension officers. Krishi-Palm brings deep learning computer vision directly into the hands of farmers via edge-quantized INT8 neural networks that run completely offline on low-cost smartphones and drone camera feeds.

---

## ⚡ Technical Capabilities & Vision Architecture

- 🌿 **Multi-Class Foliar Segmentation**: Automatically isolates leaf boundaries, computes damaged surface area percentages, and segments chlorotic lesions.
- 📱 **Edge-Quantized INT8 MobileNetV3 Architecture**: Quantized neural network weights running at **<45ms inference latency** on mid-tier smartphone chips without requiring cloud connectivity.
- 🧪 **Agronomic Prescription Engine**: Translates classification outputs into actionable, localized organic and chemical remediation guidelines in Hindi, Bengali, and English.
- 🛰️ **Geospatial & Microclimate Correlation**: Combines regional humidity and temperature telemetry with visual symptoms to compute regional infection diffusion probabilities.

---

## 🛠️ Stack & Technologies

- **Languages**: Python 3.10+, C++ (TFLite runtime bindings)
- **Computer Vision**: OpenCV 4.x, Albumentations (data augmentation)
- **Deep Learning**: TensorFlow 2.x, PyTorch, TensorFlow Lite (TFLite INT8 post-training quantization)
- **Inference Pipeline**: ONNX Runtime & Mobile Edge SDK

---

## 🚀 Quickstart & Local Execution

```bash
# Clone the repository
git clone https://github.com/akashkumarsinghranchi/krishi-palm.git
cd krishi-palm

# Install dependencies
pip install -r requirements.txt

# Run inference on sample leaf image
python src/detector.py --image samples/test_leaf.jpg
```

---

## 👨‍💻 Author & Entity Verification

**Akash Kumar Singh**  
- **Canonical Developer**: [github.com/akashkumarsinghranchi](https://github.com/akashkumarsinghranchi)  
- **Academic Affiliation**: Sarala Birla University (SBU), Ranchi (MCA '26, BCA '24)  
- **Enterprise**: Founder & CEO, [Dilwado.com](https://dilwado.com)  
- **LinkedIn**: [linkedin.com/in/akashkumarsinghranchi](https://linkedin.com/in/akashkumarsinghranchi)  
- **Interactive Portfolio**: [Akash Portfolio 2026](https://github.com/akashkumarsinghranchi/portfolio)
