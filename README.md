# Chest X-Ray ETL Pipeline

This project implements a scalable, cloud-style **Extract, Transform, Load (ETL)** pipeline for processing medical imaging data. Using **PySpark** and **OpenCV**, it transforms thousands of raw chest X-ray images into a structured, augmented, and validated dataset stored in **Parquet** format.

## 1. Introduction & Motivation
Medical imaging is a critical area where data-driven solutions significantly impact healthcare. This pipeline simulates a real-world cloud-style ETL process using local tools to demonstrate how raw image data can be systematically ingested, cleaned, transformed, and stored for downstream machine learning tasks.

### Core Goals:
* **Scalability**: Design a system that can handle thousands of images efficiently using distributed computation principles.
* **Reproducibility**: Ensure that preprocessing steps are consistent and can be rerun easily.
* **Quality Assurance**: Enrich the dataset through augmentation and validate it with pixel statistics.

## 2. Technologies Used
* **PySpark**: Core data processing framework for distributed computation.
* **OpenCV**: Used for fast image reading, resizing, and manipulation.
* **Parquet**: Optimized columnar storage format for efficient analytics.
* **Python**: Primary programming language for pipeline development.
* **Anaconda/VSCode**: Development environment used for stability and memory management.

## 3. Dataset Information
* **Source**: [Chest X-Ray Images (Pneumonia) by Paul Mooney (Kaggle)](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia).
* **Total Images**: 5,863 labeled images.
* **Classes**: `NORMAL` and `PNEUMONIA`.
* **Structure**: The data is split into `train/`, `test/`, and `val/` directories.

## 4. Pipeline Architecture (ETL)

### **Extract** (`chest_xray_etl.py`)
* Automatically walks through dataset folders to collect metadata including file paths, splits (train/test/val), and labels.
* Converts unstructured files into a structured Spark DataFrame with a defined schema, allowing for easy SQL-like querying.

### **Transform** (`chest_xray_augment_and_stats.py`)
1.  **Preprocessing**: Images are converted to grayscale, resized to $128\times128$ pixels, normalized to the [0, 1] range, and flattened into numeric feature arrays.
2.  **Augmentation**: Horizontal flipping is applied specifically to the training set to increase diversity and improve model generalization without distorting medical meaning.
3.  **Statistical Analysis**: Computes pixel mean (brightness) and standard deviation (contrast) for every image to enable automated quality checks and class comparisons.

### **Load**
* The enriched and transformed dataset is saved in **Parquet format**, ensuring it is preserved in a reliable, high-performance format ready for model training.

## 5. Repository Structure
* `chest_xray_etl.py`: Data extraction and initial metadata structuring.
* `chest_xray_augment_and_stats.py`: Image preprocessing, augmentation, and statistical computation.
* `chest_xray_report.py`: Reporting interface used to validate class distributions and aggregate statistics.

## 6. Challenges & Lessons Learned
* **Environment Stability**: Heavy Spark pipelines are more stable when run as `.py` scripts in a terminal rather than within Jupyter Lab, which often faced memory issues.
* **Lazy Evaluation**: Spark transformations only execute once an action (like `count()` or `show()`) is triggered.
* **Schema Definition**: Explicitly defining schemas is necessary to prevent mismatches during data reloading.

## 7. Contributors
* **Sayali Pawar**: Dataset indexing and image preprocessing (grayscale, resize, normalize, flatten).
* **Vaibhav Thalal**: Spark integration, augmentation, statistics, and reporting outputs.

## 8. Links
* **Video Demonstration**: [Google Drive Link](https://drive.google.com/file/d/1jLiKG2AT2 zy1PA-RoTqt9MBcPOHSizz/view?usp=sharing)
* **Dataset Source**: [Kaggle](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia)
