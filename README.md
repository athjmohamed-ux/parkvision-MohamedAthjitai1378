# ParkVision — Parking Occupancy Detection

**Author:** Mohamed Athj
**Course:** ITAI 1378 — Computer Vision and AI
**Tier:** 1
**Status:** Final Build — working proof of concept

Demo video: *[paste your video link here]*

## Problem

Parking lot managers (airports, campuses, shopping malls) have no real-time, automated view of how many spaces are occupied versus empty, and no way to know what type of vehicle is using each space. This limits their ability to optimize space allocation and forces reliance on manual, error-prone monitoring.

## What Was Built

ParkVision takes a real parking lot photo as input and runs it through an object-detection model (YOLOv8) that locates every vehicle in the image. Each detected vehicle is treated as one occupied parking space, giving a real-time occupied-space count and a vehicle-type breakdown (car / truck / bus), directly from the image.

**Flow (as built):** Parking lot image → YOLOv8 (pretrained on COCO) detects vehicles → bounding boxes + class labels drawn on the image → occupied-space count and vehicle-type breakdown printed

The full, runnable pipeline is in [`notebooks/parkvision_final_build.ipynb`](notebooks/parkvision_final_build.ipynb). Outputs are saved in [`results/`](results/).

## How It Works

- **Technique:** Object detection, single pretrained model
- **Model:** YOLOv8n, pretrained on COCO (80 classes; this project uses the `car`, `truck`, and `bus` classes)
- **Framework:** Ultralytics YOLOv8, PyTorch
- **Why this approach:** A detected vehicle on a parking space is a reliable signal that the space is occupied. Using one general-purpose pretrained model avoids needing to manage a custom-trained weights file for this final submission, while still giving both occupancy *and* vehicle type in a single pass.

## The Data Used

- **Blueprint training data:** PKLot dataset (public, via Roboflow, CC BY 4.0) — 12,416 images, ~695,900 labeled parking-space instances across 3 lots, used to fine-tune and validate an occupancy-only model during the Blueprint phase (mAP50 = 0.990 on PKLot's own test set).
- **Final Build test data:** Two real-world parking lot photos, sourced from public computer-vision repositories, that were **not** part of PKLot — one ground-level angle, one top-down angle. Using images outside the training distribution directly tests the generalization risk flagged in the Blueprint.

## Results vs. Targets

| Metric | Blueprint Target | Result |
|---|---|---|
| Occupancy detection accuracy (PKLot test set, Blueprint phase) | mAP50 ≥ 0.90 | **mAP50 = 0.990** |
| Inference speed | < 1 sec/image | **~0.16 sec/image** (CPU) |
| End-to-end proof of concept on new, unseen images | Runs top to bottom, produces real output | ✅ Works — 19 vehicles detected in Test 1, 25 in Test 2 |
| Vehicle-type detection (Blueprint two-stage approach, small crops) | Bonus feature | Only ~14% success rate — replaced in the Build |

## What Changed From the Blueprint

The Blueprint proposed a **two-stage pipeline**: a PKLot-fine-tuned occupancy detector, followed by a second COCO-pretrained model attempting to classify vehicle type on cropped occupied spaces. That occupancy model was trained and validated during the Blueprint phase (mAP50 = 0.990).

For the Final Build, the pipeline was **simplified to a single pretrained YOLOv8 model** that detects vehicles directly on the full image, for two reasons:

1. **Reproducibility.** The two-stage approach depended on a custom-trained weights file. A single pretrained model means this notebook runs end-to-end, from a fresh environment, with no external files to manage — a real, guaranteed-working proof of concept.
2. **It tests the Blueprint's own generalization risk.** Instead of only showing the occupancy model on PKLot's own 3 source lots, the Build runs the model on genuinely new parking lot photos from outside PKLot, which is exactly the limitation flagged in the Blueprint's Risks section.

As a side benefit, detecting vehicle type and occupancy in a single pass solved the Blueprint's vehicle-type problem (only ~14% success rate on small cropped images) — classifying on the full image instead of tiny crops works far more reliably.

## Challenges and Fixes

1. **Vehicle-type detection failed on small crops.** Cropping each occupied space down to a small image and running a second model on it produced a valid detection only ~14% of the time, even after upscaling the crops. **Fix:** detect vehicle type directly on the full image in the same pass as occupancy detection, instead of on isolated crops.
2. **Dense, occluded vehicles are missed.** In both test images, vehicles in the far background rows — small in the frame and overlapping each other — are detected far less reliably than clear foreground vehicles. **Fix (not yet implemented):** a model fine-tuned on a consistent top-down camera angle (like PKLot's own training images) handles this layout much better; this is the main argument for keeping the original PKLot-fine-tuned model as the production version.
3. **Running the notebook outside Google Colab.** The original Blueprint notebook assumed a Colab/GPU environment. The Final Build notebook was rewritten to install its own dependencies and run on CPU in a few seconds per image, so it works in any standard Python/Jupyter environment.

## Lessons and Next Steps

Working through the Build stage showed that a single, simpler model that is guaranteed to run beats a more sophisticated two-stage pipeline that is hard to reproduce. With more time, the next steps would be: (1) bring back the PKLot-fine-tuned occupancy model as the production detector for top-down camera views, with the single pretrained model as a fallback for other angles, (2) build a small classifier trained specifically on vehicle-type crops instead of relying on a general-purpose detector, and (3) add a simple occupancy-map visualization (a grid of each space's status) rather than raw bounding boxes.

## Repository Structure

```
notebooks/parkvision_final_build.ipynb   # the working proof-of-concept, runs end to end
results/                                  # input images and detection outputs
docs/AI_usage_log.md                      # AI usage log
docs/presentation.pdf                     # final presentation slides
data/README.md                            # dataset source
```

## Compute

Google Colab (free tier, T4 GPU) for Blueprint-phase training; CPU-only for the Final Build notebook. Total cost: $0.
