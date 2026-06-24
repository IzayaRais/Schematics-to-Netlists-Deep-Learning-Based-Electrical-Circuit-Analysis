# From Schematics to Netlists: Deep Learning Based Electrical Circuit Analysis

[![Conference](https://img.shields.io/badge/IEEE-QPAIN_2026-blue.svg)](https://ieeexplore.ieee.org/document/11545525)
[![DOI](https://img.shields.io/badge/DOI-10.1109%2FQPAIN69676.2026.11545525-darkgreen.svg)](https://doi.org/10.1109/QPAIN69676.2026.11545525)
[![ResearchGate Publication](https://img.shields.io/badge/ResearchGate-Publication-brightgreen.svg)](https://www.researchgate.net/publication/403952116_From_Schematics_to_Netlists_Deep_Learning_Based_Electrical_Circuit_Analysis)
[![ResearchGate Profile](https://img.shields.io/badge/ResearchGate-Md._Raisul_Ratul-blue.svg)](https://www.researchgate.net/profile/Md-Raisul-Ratul)
[![Framework](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Model](https://img.shields.io/badge/YOLO-v8%20%7C%20v9-yellow.svg)](https://github.com/ultralytics/ultralytics)

Official repository for the paper: **"From Schematics to Netlists: Deep Learning Based Electrical Circuit Analysis"**, presented at the **2026 IEEE 2nd International Conference on Quantum Photonics, Artificial Intelligence, and Networking (QPAIN)**, Chittagong, Bangladesh.

---

## 👥 Authors
* **Md. Mahidul Haque** ([mahidulhaque18@gmail.com](mailto:mahidulhaque18@gmail.com))
* **Md. Mozahidul Islam**\* ([mozahidulsabbir@gmail.com](mailto:mozahidulsabbir@gmail.com)) *(Corresponding Author)*
* **Fariha Zaman** ([farihazaman7@gmail.com](mailto:farihazaman7@gmail.com))
* **Anindya Chanda Tirtha** ([anindyatirtha5@gmail.com](mailto:anindyatirtha5@gmail.com))
* **Md. Raisul Islam Ratul** ([ratulraisul3@gmail.com](mailto:ratulraisul3@gmail.com)) - [ResearchGate Profile](https://www.researchgate.net/profile/Md-Raisul-Ratul)

*Department of Electrical, Electronic and Communication Engineering, Military Institute of Science and Technology, Dhaka, Bangladesh.*

---

## 📌 Citation & Publications
If you use this work or findings in your research, please cite our paper:
```bibtex
@INPROCEEDINGS{11545525,
  author={Haque, Md. Mahidul and Islam, Md. Mozahidul and Zaman, Fariha and Tirtha, Anindya Chanda and Ratul, Md Raisul Islam},
  booktitle={2026 IEEE 2nd International Conference on Quantum Photonics, Artificial Intelligence, and Networking (QPAIN)}, 
  title={From Schematics to Netlists: Deep Learning Based Electrical Circuit Analysis}, 
  year={2026},
  volume={},
  number={},
  pages={1-6},
  keywords={YOLOv8;YOLOv9;Netlist Generator;resistors;capacitors;diodes;transistors;component detection},
  doi={10.1109/QPAIN69676.2026.11545525}
}
```

* **IEEE Xplore:** [From Schematics to Netlists (Document 11545525)](https://ieeexplore.ieee.org/document/11545525)
* **ResearchGate Article:** [Read & Discuss on ResearchGate](https://www.researchgate.net/publication/403952116_From_Schematics_to_Netlists_Deep_Learning_Based_Electrical_Circuit_Analysis)
* **DOI Link:** [https://doi.org/10.1109/QPAIN69676.2026.11545525](https://doi.org/10.1109/QPAIN69676.2026.11545525)

---

## 📖 Abstract
Netlists are crucial in electronic design for representing component connections, but manually converting schematic diagrams into netlists is time-consuming and prone to errors. This paper proposes a deep learning-based approach using **YOLOv8** and **YOLOv9** to automatically convert electrical schematics into machine-readable netlists. Our method detects components like resistors, capacitors, and diodes, and extracts circuit connections and text data. Results show that YOLOv9 outperforms YOLOv8, achieving a precision of **0.961** for *Current Source* and a mAP of **0.904** for *DC Source*, while YOLOv8 reaches a precision of **0.95** for *Diode* and a mAP of **0.970** for *MOSFET*. This method streamlines netlist generation and validation, enhancing circuit design automation and efficiency.

---

## ⚙️ Processing Pipeline
The proposed framework converts schematic bitmap images into SPICE-compatible netlists via a multi-stage offline/online processing pipeline:

![Processing Pipeline](images/fig1_pipeline.png)
*Fig 1: Processing pipeline consisting of three parallel stages (Components, Lines, Text) fused into a JSON intermediate representation, followed by connection inference and netlist export.*

### Core Stages:
1. **Component Detection & Classification**: Localization of component bounding boxes (using YOLOv8x or YOLOv9e) and identification of pin configurations based on bounding box midpoints.
2. **Text Extraction & Value Association**: OCR detects text strings (labels/values) in the schematic, which are linked to the closest component using Euclidean distance.
3. **Connectivity Inference**: Traces circuit wires and spatial overlaps to construct logical nets.
4. **JSON Fusion & Export**: Generates a structured JSON file mapping component properties, pins, and connected nets, which is then formatted into standard SPICE (`.cir`) or HSPICE netlists.

---

## 📋 Algorithm Flow

### Algorithm 1: YOLO Object Detection and Netlist Generation
* **Input**: Input image $I \in \mathbb{R}^{H \times W \times 3}$, Confidence Threshold $\theta_{\text{conf}}$, Pre-trained Model Weights $W_{\text{model}}$
* **Ensure**: Detected bounding boxes, class labels, and a SPICE-format netlist.

| Step | Action | Details |
| :--- | :--- | :--- |
| **1** | **Preprocess Image** | Resize image $I$ to $(640, 640)$ and normalize pixels to $[0, 1]$. |
| **2** | **Forward Pass** | Pass preprocessed image through YOLO network loaded with $W_{\text{model}}$ to extract features and predict bounding boxes, objectness scores $o$, and class probabilities $p_c$. |
| **3** | **Post-process** | Apply Non-Maximum Suppression (NMS) with threshold $\theta_{\text{nms}}$ to eliminate duplicates; retain boxes where confidence $\ge \theta_{\text{conf}}$ and rescale back to original dimensions. |
| **4** | **Class Mapping & Pins**| Map bounding boxes to class labels. Identify midpoints to determine pin positions (e.g. left/right midpoints for 2-pin components; inverting, non-inverting, and output pins for Op-Amps). |
| **5** | **Netlist Assembly** | For each component, assign a reference designator (e.g. `R1`, `C1`), map pins to inferred connection nets (e.g. `N1`, `N2`), and assign OCR-derived value (e.g. `1kohm`). |
| **6** | **Write Output** | Export SPICE-format netlist. |

---

## 📊 Dataset Description
The model was evaluated using the **NetlistGenerator Dataset** (created by Ahmet Emre), containing **1,486 annotated schematic images** in YOLO detection format.
* **Subset Splits**: 70% Training, 20% Validation, 10% Testing (partitioned at the image level to prevent data leakage).
* **Target Classes**: Resistor, Capacitor, Ground, BJT, Diode, DC Source, Inductor, Current Source, MOSFET, Battery, AC Source, and Voltage Source.

![Dataset Distribution Chart](images/fig2_dataset_chart.png)
*Fig 2: Class instances distribution showing dataset imbalance, with Resistors being the heavily dominant element (over 4,000 instances).*

---

## 💻 Workstation & Training Setup
* **GPU**: NVIDIA GeForce RTX 5090 (CUDA-enabled PyTorch environment)
* **Input Resolution**: $640 \times 640$ pixels
* **Epochs**: Max 1,000 epochs (early stopping patient trigger, typically converging between 200 and 400 epochs)
* **Models Compared**:
  * **YOLOv8x**: Extra-large model architecture initialized via `yolov8x.pt`
  * **YOLOv9e**: Largest YOLOv9 variant utilizing Programmable Gradient Information (PGI) and Generalized Efficient Layer Aggregation Network (GELAN) initialized via its official weights

---

## 📈 Performance & Results

### Class-Wise Metric Comparison (YOLOv8 vs YOLOv9)

Table I lists the precision, recall, and mean Average Precision (mAP) at IoU 0.5 for each component class:

| Component Class | YOLOv9 Precision | YOLOv9 Recall | YOLOv9 mAP | YOLOv8 Precision | YOLOv8 Recall | YOLOv8 mAP |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **AC Source** | 0.790 | 0.917 | 0.881 | 0.831 | 0.737 | 0.769 |
| **BJT** | 0.748 | 0.704 | 0.651 | 0.758 | 0.682 | 0.652 |
| **Battery** | 0.543 | 0.727 | 0.718 | 0.626 | 0.689 | 0.687 |
| **Capacitor** | 0.830 | 0.730 | 0.731 | 0.845 | 0.775 | 0.724 |
| **Current Source**| 0.961 | 0.875 | 0.935 | 0.862 | 0.773 | 0.889 |
| **DC Source** | 0.882 | 0.786 | 0.904 | 0.888 | 0.773 | 0.824 |
| **Diode** | 0.716 | 0.840 | 0.702 | 0.950 | 1.000 | 0.970 |
| **Ground** | 0.785 | 0.838 | 0.816 | 0.748 | 0.770 | 0.724 |
| **Inductor** | 0.973 | 0.650 | 0.698 | 0.770 | 0.757 | 0.770 |
| **MOSFET** | 0.972 | 0.885 | 0.962 | 0.916 | 0.805 | 0.970 |
| **Resistor** | 0.905 | 0.785 | 0.844 | 0.913 | 0.805 | 0.864 |
| **Voltage Source**| 0.892 | 0.523 | 0.689 | 0.828 | 0.582 | 0.700 |

### Summary of Performance Charts

| YOLOv8 | YOLOv9 |
| :---: | :---: |
| ![YOLOv8 Confusion Matrix](images/fig3_confusion_matrix_yolov8.png)<br>*Fig 3: Confusion Matrix of YOLOv8* | ![YOLOv9 Confusion Matrix](images/fig4_confusion_matrix_yolov9.png)<br>*Fig 4: Confusion Matrix of YOLOv9* |
| ![YOLOv8 Performance Curves](images/fig7_confidence_curve_yolov8.png)<br>*Fig 7: Performance curves (Precision/Recall/F1) vs Confidence for YOLOv8* | ![YOLOv9 Performance Curves](images/fig5_confidence_curve_yolov9.png)<br>*Fig 5: Performance curves (Precision/Recall/F1) vs Confidence for YOLOv9* |
| — | ![YOLOv9 Training Results](images/fig6_results_yolov9.png)<br>*Fig 6: Convergence metrics and training/validation loss curves for YOLOv9* |

### Comparative Insights
As visualized below in the overall comparison chart, YOLOv9 consistently shows superior Precision and mean Average Precision (mAP) across most classes, proving highly reliable for automated circuit analysis. On the other hand, YOLOv8 displays excellent recall on classes like Diodes, making it effective at not missing component instances at the expense of slight precision.

![YOLOv8 vs YOLOv9 Metrics Comparison](images/fig8_comparison_metrics.png)
*Fig 8: Class-wise performance comparison bar chart between YOLOv8 and YOLOv9.*

---

## 🔌 Inference & Netlist Generation Examples

### 1. YOLOv8 Detections and SPICE Output

![YOLOv8 Component Detections](images/fig9_yolov8_detection.jpg)
*Fig 9: Component detections overlaid on schematic diagram using YOLOv8.*

**Generated SPICE Netlist (`.cir`):**
```spice
* Auto-generated from YOLOv8 detections
X1 N007 N006 1 ; BJT
D1 N007 N007 D1N4148 ; Diode
R1 N002 N002 1k ; Resistor
X2 N002 N003 1 ; BJT
D2 N004 N004 D1N4148 ; Diode
.end
```

### 2. YOLOv9 Detections and SPICE Output

![YOLOv9 Component Detections](images/fig10_yolov9_detection.jpg)
*Fig 10: Component detections overlaid on schematic diagram using YOLOv9.*

**Generated SPICE Netlist (`.cir`):**
```spice
* Auto-generated from YOLOv9 detections
D1 N025 N009 D1N4148 ; Diode
D2 N017 N017 D1N4148 ; Diode
L1 N005 N005 1m ; Inductor
D3 N018 N018 D1N4148 ; Diode
L2 N007 N005 1m ; Inductor
C1 N025 N025 1u ; Capacitor
C2 N020 N020 1u ; Capacitor
C3 N018 N018 1u ; Capacitor
C4 N017 N016 1u ; Capacitor
R1 N002 N033 1k ; Resistor
L3 N025 N044 1m ; Inductor
D4 N002 N002 D1N4148 ; Diode
D5 N002 N038 D1N4148 ; Diode
D6 N020 N020 D1N4148 ; Diode
D7 N006 N042 D1N4148 ; Diode
D8 N042 N042 D1N4148 ; Diode
C5 N002 N002 1u ; Capacitor
.end
```

---

## 🔮 Future Directions
1. **Adopting SOTA Models**: Benchmarking newer YOLO iterations (YOLOv10, YOLOv11, YOLOv12) to evaluate detection speed and accuracy gains.
2. **Graph-Based Reconstruction**: Transitioning from midpoint heuristic wire-tracing to deep graph neural networks (GNNs) or topological tracing for highly complex and dense circuit paths.
3. **Advanced OCR Integration**: Enhancing text localization and reading capabilities to robustly extract non-standard or small component labels.
4. **Generalization to Hand-drawn Schematics**: Expanding dataset variety to improve recognition of rough, hand-drawn or blurred low-resolution blueprint scans.
