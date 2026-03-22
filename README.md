# 🚦 Traffic Light Detection using YOLOv8

![Demo](results/traffic_demo.gif)

> Real-time traffic light detection trained on a custom-annotated dataset using YOLOv8 and CVAT.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vishvambhar03kulkarni/Tuned/blob/main/notebooks/Tuned.ipynb)
![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![YOLOv8](https://img.shields.io/badge/YOLOv8-Ultralytics-purple)

---

## 📊 Results

| Metric | Score |
|--------|-------|
| mAP@50 | **47.1%** |
| mAP@50-95 | **24%** |
| Precision | **60.91%** |
| Recall | **45.1%** |

---

## 🗂️ Project Structure

```
Traffic Light Sign Detection
├── 📁 Data/
│   ├── Dataset/
|   |--           
│   └── dataset.yaml             
│
├── 📁 notebooks/
│   └── Tuned.ipynb, Traffic_light_sign_detection_1

│
├── 📁 results/
│   ├── Demo_FineTuned.mp4,Demo1.mp4        
│   ├── results.png              
│   ├── confusion_matrix.png
│   └── PR_curve.png
│
├── detect.py                    
├── requirements.txt
└── README.md
```

---

## 📂 Dataset

- **Total images:** 221 (train: 80% / val: 20% )
- **Annotated with:** [CVAT](https://app.cvat.ai)
- **Classes:** `Traffic Light` · `Road Sign` 
- **Export format:** YOLO 1.1 (`.txt` bounding boxes)
- **Image conditions:** daylight, night,partial occlusion


## 🚀 Quickstart

### Option 1 — Run in Google Colab

Click the Colab badge above. No local setup needed.

### Option 2 — Run locally

**1. Clone and install:**
```bash
git clone https://github.com/vishvambhar03kulkarni/Tuned.ipynb
pip install -r requirements.txt
```

**  Run inference:**
```bash
# On an image
python detect.py --source path/to/image.jpg

# On a video
python detect.py --source path/to/video.mp4

# Webcam
python detect.py --source 0

# Adjust confidence threshold
python detect.py --source path/to/video.mp4 --conf 0.5
```

---

## 🏋️ Train Your Own Model

**1. Prepare your dataset in YOLO format:**
```
dataset/
├── images/
│   ├── train/   ← .jpg files
│   ├── val/
│   └── test/
├── labels/
│   ├── train/   ← .txt annotation files (one per image)
│   ├── val/
│   └── test/
└── dataset.yaml
```

**2. Label format (one line per object in each `.txt` file):**
```
class_id  cx  cy  width  height     ← all values normalized 0-1
0 0.512 0.347 0.045 0.089
```

**3. `dataset.yaml`:**
```yaml
path: /path/to/traffic_dataset
train: images/train
val: images/val
test: images/test
nc: 2
names: ['Traffic Light', 'Road Sign']
```

**4. Train:**
```python
from ultralytics import YOLO
model = YOLO('yolov8s.pt')
model.train(data='data/dataset.yaml', epochs=100, imgsz=640)
```

Or use the full Colab notebook for a guided, step-by-step experience.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| [YOLOv8](https://github.com/ultralytics/ultralytics) | Object detection architecture |
| [CVAT](https://app.cvat.ai) | Data annotation |
| [Google Colab](https://colab.research.google.com) | GPU training environment |
| [OpenCV](https://opencv.org) | Image & video processing |
| [Python 3.10+](https://python.org) | Core language |

---

## 📋 requirements.txt contents

```
ultralytics>=8.0.0
opencv-python>=4.8.0
torch>=2.0.0
torchvision>=0.15.0
matplotlib>=3.7.0
numpy>=1.24.0
PyYAML>=6.0
```

---

## 📈 Training Details

| Parameter | Value |
|-----------|-------|
| Base model | YOLOv8s (pretrained COCO) |
| Epochs | 75 |
| Image size | 640×640 |
| Batch size | 16 |
| Optimizer | Auto (AdamW) |
| Early stopping | patience=30 |
| Hardware | Google Colab T4 GPU |
| Training time | ~43.1 minutes |

---

## 🔮 Future Improvements

- [ ] Add more night / rainy condition images
- [ ] Explore other YOLO models for faster and accurate inferencing
- [ ] Add more traffic sign examples.



## 🙌 Acknowledgements

- [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) for the detection framework
- [CVAT](https://github.com/opencv/cvat) for the annotation tool
- [Roboflow](https://roboflow.com) for dataset format references

---

*Made with ❤️ | Connect on [LinkedIn](www.linkedin.com/in/vishvambhar-kulkarni)*
