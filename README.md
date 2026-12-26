# Edge AI-Based Traffic Violation Detection and Evidence Generation Using Raspberry Pi

An M.Tech research project that investigates computer vision and edge computing for detecting suspected traffic violations involving two-wheelers and generating structured evidence for human review.

**Project status:** Major Project–I completed (software prototype); Raspberry Pi inference and real-time field validation are planned for Major Project–II.

## Overview

A portable camera-based traffic observation system can complement fixed surveillance infrastructure by processing traffic scenes locally. This project uses a lightweight YOLOv8n object detector and rule-based reasoning to identify two types of suspected violations:

- Riding a two-wheeler without a helmet.
- More than two riders on a single two-wheeler.

When a suspected violation is detected, the system generates an annotated image and structured event metadata. It is intended as a decision-support prototype, not an automatic challan or enforcement system.

## Features

| Feature | Status |
| --- | --- |
| Dataset inspection, filtering and class remapping | Implemented |
| Six-class YOLOv8n object detection | Implemented and evaluated on laptop |
| Rider-to-two-wheeler association | Preliminary implementation |
| No-helmet violation detection | Preliminary implementation |
| More-than-two-riders detection | Preliminary implementation |
| Annotated evidence images, JSON records and CSV summary | Implemented |
| Raspberry Pi setup and USB camera capture | Verified |
| Real-time inference on Raspberry Pi | Planned |
| Object tracking and multi-frame confirmation | Planned |
| License plate text extraction (OCR) | Planned |
| GPS integration | Planned |

## System Architecture

```mermaid
flowchart TD
    A[Traffic image / camera frame] --> B[Frame acquisition]
    B --> C[YOLOv8n object detection]
    C --> D[Rider-to-two-wheeler association]
    D --> E[Violation rule checks]
    E --> F{Suspected violation?}
    F -->|Yes| G[Generate annotated evidence image]
    G --> H[Save event metadata in JSON and CSV]
    F -->|No| I[Continue processing]
```

The current prototype processes traffic images on a laptop. Continuous video processing and deployment on the Raspberry Pi are future work.

## Hardware and Software

### Target edge device

| Component | Specification |
| --- | --- |
| Computing device | Raspberry Pi 4 Model B |
| CPU | Quad-core ARM Cortex-A72 |
| RAM | 8 GB |
| Storage | 32 GB microSD card |
| Camera | Logitech C270 USB webcam |
| Operating system | Raspberry Pi Linux environment |

### Development and training environment

- Windows 10
- NVIDIA GeForce RTX 3050 Laptop GPU (4 GB VRAM)
- Python 3.11.9
- PyTorch 2.9.1 + CUDA 12.8
- Ultralytics 8.4.222
- OpenCV
- Visual Studio Code

The NVIDIA GPU is used for training and laptop evaluation. Raspberry Pi deployment will use a separately validated CPU-compatible inference environment.

## Dataset

The project uses the **Indian Multi-Violation Traffic Dataset (IMVTD)**.

- Dataset reference: [IMVTD on Zenodo](https://doi.org/10.5281/zenodo.19144726)
- Original downloaded images: 6,337
- Images with empty annotations: 6,086
- Retained images with non-empty annotations: 241

The dataset was filtered to exclude unreliable empty-label samples, retain six relevant classes, remap class IDs and convert polygon annotations to bounding boxes.

| Split | Retained images | Annotated objects |
| --- | ---: | ---: |
| Training | 176 | 1,259 |
| Validation | 44 | 318 |
| Testing | 21 | 164 |
| **Total** | **241** | **1,741** |

### Detection classes

1. `two_wheeler`
2. `driver`
3. `pillion`
4. `helmet`
5. `no_helmet`
6. `license_plate`

Actual numeric class IDs must match the processed dataset's `data.yaml`. The license plate class detects plate locations; it does not yet recognize plate text.

## Model and Violation Detection

### YOLOv8n object detection

YOLOv8n was selected as a lightweight baseline for eventual edge deployment. Pretrained weights were fine-tuned on the processed six-class dataset using transfer learning.

For each image, the detector produces bounding boxes, class predictions and confidence scores.

### No-helmet detection

1. Detect a two-wheeler and its associated rider.
2. Associate helmet or no-helmet detections with that rider.
3. Flag a suspected no-helmet event when the rule is satisfied.
4. Save an annotated image and event metadata.

### More-than-two-riders detection

1. Detect motorcycles and nearby driver/pillion objects.
2. Associate riders using spatial proximity, overlap and horizontal alignment.
3. Count riders assigned to each individual two-wheeler.
4. Flag a suspected violation when the associated rider count exceeds two.

These are preliminary single-image heuristics. Incorrect associations, occlusions and missed detections can cause false positives or false negatives.

## Project Structure

The following is a working layout based on the Major Project–I prototype. Adjust it if your local repository uses different filenames or output directories.

```text
traffic-violation-ai/
├── README.md
├── train_model.py
├── generate_evidence.py
├── src/
│   └── violation_detector.py
├── datasets/
│   ├── IMVTD/
│   └── IMVTD_processed/
│       ├── data.yaml
│       ├── train/
│       ├── val/
│       └── test/
└── models/
    └── imvtd_yolov8n_best.pt
```

Dataset files, trained weights and generated evidence should be stored locally or distributed only when their licenses and privacy requirements permit.

## Getting Started

### 1. Set up the development environment

From the project root on Windows PowerShell:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install ultralytics opencv-python
```

To reproduce GPU training, install a PyTorch build compatible with the NVIDIA driver and the documented CUDA environment. See the [PyTorch installation guide](https://pytorch.org/get-started/locally/). Verify CUDA availability:

```powershell
python -c "import torch; print(torch.__version__); print(torch.cuda.is_available())"
```

### 2. Prepare the dataset

Download the IMVTD dataset from its source, inspect the annotations, prepare the six-class split, and ensure that `datasets/IMVTD_processed/data.yaml` points to the correct image and label directories.

### 3. Train the model

After checking the dataset path and training configuration in the existing script:

```powershell
python train_model.py
```

### 4. Evaluate the trained checkpoint

On the CUDA-enabled development laptop:

```powershell
yolo detect val model=models/imvtd_yolov8n_best.pt data=datasets/IMVTD_processed/data.yaml split=test device=0
```

For CPU evaluation, use `device=cpu` instead.

### 5. Generate violation evidence

Check the input paths, model path and output location in the evidence script, then run:

```powershell
python generate_evidence.py
```

The prototype produces annotated evidence images, individual JSON event records and a CSV summary. Exact output filenames depend on the script configuration.

## Experimental Results

The following values are from the Major Project–I laptop experiments, presented on 1 December 2026.

### Training summary

| Metric | Result |
| --- | ---: |
| Completed training epochs | 47 |
| Best checkpoint | Epoch 37 |
| Validation mAP@50 | 67.70% |

### Test-set object detection

| Metric | Result |
| --- | ---: |
| Precision | 65.70% |
| Recall | 63.51% |
| mAP@50 | 63.03% |
| mAP@50–95 | 33.17% |

### Class-wise test AP@50

| Class | Test objects | AP@50 |
| --- | ---: | ---: |
| Two-wheeler | 41 | 70.62% |
| Driver | 35 | 74.48% |
| Pillion | 2 | 31.07% |
| Helmet | 22 | 70.26% |
| No helmet | 33 | 56.91% |
| License plate | 31 | 74.90% |

### Evidence generation

The prototype produced 16 suspected events on 21 test images: 15 no-helmet events and one more-than-two-riders event. A preliminary visual review supported 13 no-helmet events and found three false positives across the generated events.

These results are **object-detection metrics and preliminary event observations**, not a complete violation-level accuracy estimate. They do not establish real-time inference performance on Raspberry Pi.

## Limitations

- Small and imbalanced dataset, particularly the pillion class.
- Possible similarity between dataset splits.
- Incorrect rider-to-motorcycle association in crowded scenes.
- Sensitivity to occlusion, distant objects and motion blur.
- No persistent tracking or temporal verification yet.
- No validated Raspberry Pi inference latency, FPS or resource measurements yet.
- Four-wheelers and automatic legal penalties are outside the project's scope.

## Roadmap: Major Project–II

- [ ] Improve annotation quality, class balance and independently separated test data.
- [ ] Improve rider-to-two-wheeler association and evaluate violation-level precision and recall.
- [ ] Integrate object tracking and multi-frame confirmation.
- [ ] Add license plate OCR and optional GPS metadata.
- [ ] Export and optimize the model for the Raspberry Pi 4.
- [ ] Implement continuous camera input and local evidence storage.
- [ ] Benchmark FPS, inference latency, CPU/RAM usage, temperature and resource consumption.
- [ ] Validate performance in varied lighting, traffic density, viewing angles and motion conditions.

## Privacy and Responsible Use

The system is intended for academic research and human verification. It should be evaluated on lawfully obtained footage. Restrict access to stored evidence, avoid publishing personally identifiable traffic images or number plates without appropriate authorization, and use human review before acting on any suspected violation.

## References

- [YOLO: Unified, Real-Time Object Detection (CVPR 2016)](https://arxiv.org/abs/1506.02640)
- [Ultralytics YOLOv8](https://docs.ultralytics.com/models/yolov8/)
- [Indian Multi-Violation Traffic Dataset](https://doi.org/10.5281/zenodo.19144726)
- [Raspberry Pi 4 Model B](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/)
- [PyTorch](https://pytorch.org/)
- [OpenCV](https://opencv.org/)

Project-specific experimental figures are taken from the Major Project–I final review presentation.

## Author

**Manan Dharia**  
M.Tech in Computer Science and Engineering  
Institute of Technology, Nirma University, Ahmedabad, India

**Faculty guide:** Dr. Sharada Valiveti

## License

No project-specific open-source license has been confirmed. Check the applicable dataset and software licenses before redistributing the code, model weights, datasets or generated evidence.
