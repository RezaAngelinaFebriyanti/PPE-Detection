# PPE Detection
Repository ini berisi implementasi dan pengujian model
YOLOv11s dan Faster R-CNN  untuk deteksi APD
menggunakan CHVG Dataset.
## Environment
### YOLOv11 :
- Ultralytics 8.4.157
- Python 3.10.12
- PyTorch 2.14.0+cpu

#### Faster R-CNN :
- Python 3.10.6
- PyTorch 2.4.1
- Torchvision 0.19.1
- Torch-DirectML 0.2.5.dev240914 
- Numpy 2.2.6

## Dataset
- Data Training 70% (1.189 gambar)
- Data Validation 10% (170 gambar)
- Data Test 20% (340 gambar)
- 🔗 https://doi.org/10.6084/m9.figshare.19625166

## Konfigurasi Pengujian
- Batch size = 1
- Confidence Threshold = 0.4
- IoU = 0.7 (YOLO) | 0.5 (Faster R-CNN) ~ merupakan bawaan model

## Hasil Pengujian

### Training

| Model | Training | Precision | Recall | F1-Score |
|---:|---:|---:|---:|---:|
| Faster R-CNN | Epoch 5 | 81.77% | 91.49% | 86.36% |
| Faster R-CNN | Epoch 10 | 85.67% | 89.35% | 87.47% |
| YOLOv11s | Epoch 5 | 87.43% | 52.66% | 65.73% |
| YOLOv11s | Epoch 10 | 82.97% | 75.51% | 79.07% |

Checkpoint terbaik = Epoch 10 untuk YOLO & Faster R-CNN


### Testing

### Confusion Matrix
| Model | Training | TP | FP | FN | Precision | Recall | F1-Score | mAP50 | mAP50-95 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Faster R-CNN | Epoch 10 | 2090 | 246 | 295 | 86,15% | 89,22% | 87,66% | 88.82% | 52.77% |
| YOLOv11s | Epoch 10 | 1752 | 14 | 206 | 86.44% | 68.52% | 76.18% | 66.36% | 42.11% |

### Kecepatan Deteksi
| Model | Preprocess (ms) | Inference (ms) | Postprocess (ms) | Total (ms) | FPS |
|---:|---:|---:|---:|---:|---:|
| Faster R-CNN | 29.225 | 687.812 | 0.388 | 717.425 | 1.396 |
| YOLOv11s | 1.112 | 360.876 | 1.199 | 363.188 | 2.753 |

### Size Model
| Model | Size Model (MB) |
|---:|---:|
| Faster R-CNN | 315.03 |
| YOLOv11s | 18.29 |