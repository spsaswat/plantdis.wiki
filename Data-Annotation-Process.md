# Data Annotation Process

This page documents the full workflow our team follows to annotate plant leaf images for segmentation model training. This process supports **Milestone 1 – Data Annotation and Collection** and lays the foundation for **Milestone 3 – Segmentation Model**.

---

## Purpose

The goal of this annotation task is to generate high-quality segmentation masks of plant leaves in images. These masks are used to train and evaluate our SAM-based segmentation model, which plays a critical role in the PlantDis system’s disease recognition pipeline.

---

## System Access & Setup

### Step 1: Log into the system
- Access the target machine locally.
- Use the designated username and password.

### Step 2: Open the annotation tool directory
```bash
cd ~/Downloads/APPF_FLIR-main/SensorCommunication/label_SAM
```

### Step 3: Launch the Jupyter Lab environment

```bash
jupyter lab
```

- A browser window will open showing the Jupyter Notebook interface.

---

## Annotation Workflow

### 1. Open the notebook
Open the appropriate Python notebook file inside the `label_SAM` folder.

### 2. Prepare CUDA and environment
Run the notebook cells from top to bottom until CUDA is initialized successfully.

### 3. Set the image path
In the specified code cell, replace the image path:
```python
image_path = "your_image_filename.jpg"
```
Ensure the image file is located in the appropriate folder or update the relative path.

### 4. Annotate with bounding boxes
Once the image loads:
- Draw **bounding boxes** around **each visible leaf** using the provided interface.
- Follow on-screen instructions to confirm the annotation.

### 5. Generate and save segmentation mask
The system automatically creates a **mask file** and saves it to the predefined output directory.

---

## Output

Each image produces a corresponding **segmentation mask** file that is stored locally and used in segmentation model development.

---

## Best Practices

- Ensure CUDA is initialized (GPU is available).
- Double-check file paths to prevent file-not-found errors.
- Accurately label **all leaves** in the image.