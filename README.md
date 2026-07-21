# Motion Analysis Pipeline - Computational Vision Mid-Term Assignment

A complete motion analysis pipeline for detecting and tracking moving objects in fixed-camera video sequences, implemented from scratch as a university assignment.

## Overview

The pipeline is based on **background subtraction**: each frame is compared against a reference background to produce a binary change detection map highlighting pixels that have changed significantly. Detected foreground pixels are grouped into blobs (connected components), cleaned morphologically, and finally linked across frames to produce coherent object trajectories.

The notebook is structured in three parts:
- **Part 1 - Implementation & Experimentation:** builds the full pipeline from scratch and systematically explores the design space (background strategies, threshold selection, morphological parameters, matching strategies).
- **Part 2 - Clean Pipeline:** applies the best-performing configuration identified in Part 1 to a provided indoor video sequence (train station), producing the cleanest result achievable with this approach.
- **Part 3 - Custom Video:** tests the pipeline on a self-acquired outdoor video sequence (coastal road, Priaruggia, Genoa), demonstrating generalisation to a different and more challenging acquisition environment.

---

## Pipeline Stages

### 1. Background Initialization
The reference background $B_0$ is estimated by averaging the first $N$ empty frames of the sequence, cancelling out sensor noise statistically.

### 2. Change Detection
For each frame $I_t$, a binary map $M_t$ is computed by thresholding the absolute difference $|I_t - B_t|$. Three strategies are compared:
- **Static background** - fixed $B_0$, fixed threshold $\tau$
- **Adaptive background** - running average update with learning rate $\alpha$
- **Otsu thresholding** - automatic per-frame threshold selection

### 3. Blob Detection
Connected component labelling groups foreground pixels into discrete regions. Each blob is described by centroid, area, and bounding box.

### 4. Map Cleaning
Two complementary operations remove spurious detections:
- **Morphological closing** - fills holes and smooths blob boundaries
- **Minimum area filtering** - discards blobs too small to be real objects

A spatially adaptive strategy (Part 2) applies different parameters to different scene regions, resolving the trade-off between unifying a distant fragmented person and keeping nearby people separated.

### 5. Blob Matching
Three strategies of increasing sophistication are implemented and compared:

| Strategy | Description |
|---|---|
| **S1 — Nearest Centroid** | Greedy assignment by Euclidean distance |
| **S2 — Weighted Features** | Cost combines distance, area, and intensity | 
| **S3 — Track-based (Hungarian + velocity prediction)** | Explicit tracks with temporal memory and occlusion handling | 

*After applying the clean pipeline from Part 2.

---

## Key Findings

- The data-driven $3\sigma$ threshold underestimated the true variability between frames due to inter-session illumination differences. An empirical $\tau = 30/255$ proved significantly more effective in practice.
- Including images with a partially visible object in the background pool introduced a persistent ghost artifact (backpa. Using a single clean frame for $B_0$ eliminated it at the source.
- Enriching the matching cost function (S2 vs S1) brought no improvement, because the bottleneck was the greedy assignment. Temporal memory (S3) was the only intervention that produced a genuine, measurable improvement.
- Uniform morphological parameters cannot simultaneously handle near and far objects. Spatially adaptive cleaning resolves this trade-off.
- The outdoor sequence required $\tau = 60/255$ (double the indoor value) due to sea motion and natural lighting variability: a concrete demonstration of how acquisition conditions affect every pipeline parameter.

---

## Results Summary

| Sequence | Objects | Final Tracks | Long Tracks |
|---|---|---|---|
| Train station (Part 2) | 4 pedestrians | 6 | 6 |
| Coastal road (Part 3) | 3 scooters + 1 car | 4 | 4 |

---

## Dependencies

```bash
pip install numpy matplotlib scikit-image opencv-python scipy
```

| Library | Usage |
|---|---|
| `numpy` | Array operations, background estimation |
| `opencv-python` | Video loading, frame decoding |
| `scikit-image` | Morphological operations, connected components, Otsu thresholding |
| `matplotlib` | Visualisation |
| `scipy` | Pairwise distances, Hungarian algorithm |

---

## 📂 Repository Structure

```text
.
├──  CV_MidTerm.ipynb      # Main notebook (all three parts)
├──  es1/                  # Provided dataset
│   ├──  Background.jpg
│   ├──  EmptyScene01.jpg
│   ├──  EmptyScene02.jpg
│   └──  video/            # Frame sequence (frame0250.jpg – frame0320.jpg)
└──  my_video.mp4          # Self-acquired outdoor video (Part 3)
```
---

## Usage

Open the notebook in **Google Colab** or a local Jupyter environment and run cells sequentially. Each section is self-contained and includes visualisations of intermediate results.
