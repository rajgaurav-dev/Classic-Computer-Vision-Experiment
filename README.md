# Classical Computer Vision – Notebook Experiments 🖼️

This repository contains **classical computer vision experiments** implemented entirely in **Jupyter notebooks**.

The goal is to clearly understand:
- How image filters work internally (manual implementation)
- How the same filters are implemented efficiently using OpenCV (`cv2`)
- Visual comparison between manual and OpenCV-based results

---

## 📘 Notebooks Overview

### 1️⃣ `01_manual_filters.ipynb`
- Box Filter (Averaging Filter)
- Gaussian Filter
- Median Filter
- Sobel Edge Detection
- Laplacian Filter

All filters are implemented **from scratch using NumPy**, without relying on OpenCV’s built-in filtering functions.

### 2️⃣ `02_opencv_filters.ipynb`
- Box Filter using `cv2.blur` and `cv2.boxFilter`
- Gaussian Filter using `cv2.GaussianBlur`
- Median Filter using `cv2.medianBlur`
- Edge Detection using `cv2.Sobel` and `cv2.Canny`
- Laplacian using `cv2.Laplacian`

---

## 🛠️ Setup

```bash
uv venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
uv pip install -r requirements.txt

