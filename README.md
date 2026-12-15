# PPE Detection
Repository ini berisi implementasi dan pengujian model
YOLOv11s dan Faster R-CNN  untuk deteksi Alat Pelindung Diri
(APD) menggunakan CHVG Dataset.
## Struktur Repository
### YOLOv11
Berisi notebook untuk:
- Environment dan konfigurasi YOLOv11
- Implementasi dan training YOLOv11
- Pengujian model pada data test
## Requirements
YOLO :
- Ultralytics 8.4.157
- Python 3.10.12
- PyTorch 2.14.0+cpu

Faster R-CNN :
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

## Hasil Pengujian Model

Pengujian dilakukan untuk membandingkan performa tiga model deteksi APD, yaitu Faster R-CNN, YOLOv11s, dan SSD MobileNet.

Evaluasi performa menggunakan metrik Precision, Recall, dan F1-Score dengan IoU 0,5 dan Confidence 0,4

### Hasil Data Evaluasi

| Model | Training | Precision | Recall | F1-Score |
|---|---|---:|---:|---:|
| Faster R-CNN | Epoch 5 | 81,77% | 91,49% | 86,36% |
| Faster R-CNN | Epoch 10 | 85,67% | 89,35% | 87,47% |
| YOLOv11s | Epoch 20 | 84,30% | 79,40% | 81,78% |
| YOLOv11s | Epoch 30 | 86,20% | 81,10% | 83,57% |
| YOLOv11s | Epoch 40 | 86,20% | 82,70% | 84,41% |


### Hasil Data Test

| Model | Training | Precision | Recall | F1-Score | mAP50 | mAP50-95 | Size Model | FPS
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Faster R-CNN | Epoch 10 | 86,15% | 89,22% | 87,66% | 88.82% | 52.77% | 315.03 MB | 1.396
| YOLOv11s | Epoch 40 | 90,64% | 81,97% | 86,09% | 89.2% | 56% | 18.29 MB | 2.724

