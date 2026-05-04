# Metric-Semantic 3D Reconstruction of a Desktop Scene

## Overview

A full metric-semantic reconstruction workflow that recovers **3D Oriented Bounding Boxes (OBBs)** for small components on a desktop scene from multi-view RGB imagery.

Rather than leaning on large deep-learning detectors, the project takes a **geometry-first route** — combining multi-view triangulation with classical computer vision to produce accurate 3D localisation while keeping the stack lightweight.

---

## Problem Statement

**Inputs**

* 16 posed RGB frames at 2560 × 1440 resolution
* Camera intrinsic matrix and camera-to-world pose for each frame

**Targets**

* Estimate 3D OBBs for:
  * `ethernet_socket`
  * `power_socket`
* Use `vga_socket` (ground truth supplied) as the validation benchmark

---

## Approach

The pipeline runs in five stages:

1. **Manual 2D Annotation**
   * Tight bounding boxes drawn on two carefully chosen frames

2. **Multi-View Triangulation**
   * Grid-sampled point correspondences within each bounding box
   * 3D points recovered via the Direct Linear Transform (DLT)

3. **Outlier Rejection**
   * Robust filtering using Median Absolute Deviation (MAD)

4. **OBB Fitting**
   * Orientation extracted by Principal Component Analysis
   * A physical depth prior compensates for the near-planar point spread

5. **Result Export**
   * Final output written in the prescribed `answers.json` schema

---

## Key Features

* Free of any dependency on object-detection backbones (no GroundingDINO, no SAM)
* Compact and quick — the whole pipeline runs end-to-end on Google Colab
* Cleanly modular Python codebase
* Handles small-object targets reliably
* Validation reaches **sub-5 cm centre error**

---

## Repository Structure

```
project/
├── src/
│   ├── config.py
│   ├── data_loader.py
│   ├── semantic.py
│   ├── pose_estimation.py
│   ├── reconstruction.py
│   ├── utils.py
│   └── run_pipeline.py
│
├── notebook/
│   └── final_pipeline.ipynb
│
├── outputs/
│   ├── answers.json
│   └── transforms.json
│
├── report/
│   └── report.pdf
│
├── requirements.txt
└── README.md
```

---

## How to Run

### Option 1: Google Colab (recommended)

Launch the notebook at:

```
notebook/final_pipeline.ipynb
```

and execute the cells in order.

---

### Option 2: Local Execution

```bash
pip install -r requirements.txt
python src/run_pipeline.py
```

---

## Results

* Accurate 3D recovery of all targeted connector ports
* VGA socket ground truth confirms the pipeline behaves as intended
* Centre accuracy reaches the sub-centimetre regime

### Output Schema

```json
{
  "entity": "ethernet_socket",
  "obb": {
    "center": [cx, cy, cz],
    "extent": [ex, ey, ez],
    "rotation": [
      [r00, r01, r02],
      [r10, r11, r12],
      [r20, r21, r22]
    ]
  }
}
```

---

## Dependencies

* open3d==0.19.0
* numpy
* opencv-python
* scipy
* matplotlib
* tqdm

---

## Notes

* Image data is omitted from the repo due to its size
* Per-frame poses are stored in `poses.json`
* All connector types share a 6 mm depth prior

---

## Future Improvements

* Replace manual 2D annotation with a segmentation-driven step
* Strengthen robustness by triangulating across more than two frames
* Scale the pipeline up to reconstruct the entire scene

---

## Authors

Panth Satish Kumar, Thotapalli Naveen
CP260 — Robotic Perception (2026)
