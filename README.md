# Chest-X-Ray-Images-ETL-Pipeline

# Chest X-Ray ETL Pipeline

This project implements a scalable, cloud-style **Extract, Transform, Load (ETL)** pipeline for processing medical imaging data. Using **PySpark** and **OpenCV**, it transforms thousands of raw chest X-ray images into a structured, augmented, and validated dataset stored in **Parquet** format.

## 1. Introduction & Motivation
[cite_start]Medical imaging is a critical area where data-driven solutions significantly impact healthcare[cite: 569]. [cite_start]This pipeline simulates a real-world cloud-style ETL process using local tools to demonstrate how raw image data can be systematically ingested, cleaned, and stored for downstream machine learning tasks[cite: 572, 573].

### Core Goals:
* [cite_start]**Scalability**: Handle thousands of images efficiently using distributed computation principles[cite: 583].
* [cite_start]**Reproducibility**: Ensure consistent and repeatable preprocessing steps[cite: 584].
* [cite_start]**Quality Assurance**: Enrich the dataset through augmentation and validate it with pixel statistics[cite: 585].

## 2. Technologies Used
* [cite_start]**PySpark**: Core data processing framework for distributed computation[cite: 575].
* [cite_start]**OpenCV**: Used for fast image reading, resizing, and manipulation[cite: 578].
* [cite_start]**Parquet**: Optimized columnar storage format for efficient analytics[cite: 579].
* [cite_start]**Python**: Primary programming language for pipeline development[cite: 573].
* [cite_start]**Anaconda/VSCode**: Development environment used for stability and memory management[cite: 721, 523].

## 3. Dataset Information
* [cite_start]**Source**: [Chest X-Ray Images (Pneumonia) by Paul Mooney (Kaggle)](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia)[cite: 619, 620].
* [cite_start]**Total Images**: 5,863 labeled images[cite: 621].
* [cite_start]**Classes**: `NORMAL` and `PNEUMONIA`[cite: 621].
* [cite_start]**Structure**: The data is split into `train/`, `test/`, and `val/` directories [cite: 622-625].

## 4. Pipeline Architecture (ETL)

### **Extract** (`chest_xray_etl.py`)
* [cite_start]Walks through dataset folders to collect metadata: file paths, splits (train/test/val), and labels [cite: 649-653].
* [cite_start]Converts unstructured files into a structured Spark DataFrame with a defined schema[cite: 654, 716].

### **Transform** (`chest_xray_augment_and_stats.py`)
1.  [cite_start]**Preprocessing**: Images are converted to grayscale, resized to $128\times128$ pixels, normalized to the [0, 1] range, and flattened into numeric feature arrays [cite: 668-674].
2.  [cite_start]**Augmentation**: Horizontal flipping is applied only to the training set to increase diversity and improve model generalization [cite: 679-682].
3.  [cite_start]**Statistical Analysis**: Computes pixel mean (brightness) and standard deviation (contrast) for every image to enable automated quality checks [cite: 686-690].

### **Load**
* [cite_start]The enriched dataset is saved in **Parquet format**, ensuring it is ready for high-performance downstream analysis or model training[cite: 718, 551].

## 5. Repository Structure
* [cite_start]`chest_xray_etl.py`: Initial data extraction and metadata structuring[cite: 713].
* [cite_start]`chest_xray_augment_and_stats.py`: Image preprocessing, augmentation, and statistical computation[cite: 747].
* [cite_start]`chest_xray_report.py`: Reporting interface used to validate class distributions and aggregate statistics[cite: 802].

## 6. Challenges & Lessons Learned
* [cite_start]**Environment Stability**: Found that heavy Spark pipelines are more stable when run as `.py` scripts in a terminal compared to Jupyter Lab, which faced memory issues [cite: 520-523].
* [cite_start]**Lazy Evaluation**: Spark transformations only execute once an action (like `count()` or `show()`) is triggered [cite: 529-531].
* [cite_start]**Schema Definition**: Explicitly defining schemas is necessary to prevent mismatches during Parquet reloading[cite: 526, 527].

## 7. Contributors
* [cite_start]**Sayali Pawar**: Dataset indexing and image preprocessing (grayscale, resize, normalize, flatten)[cite: 556].
* [cite_start]**Vaibhav Thalal**: Spark integration, augmentation, statistics, and reporting outputs[cite: 556].

## 8. Links
* [cite_start]**Video Demonstration**: [Google Drive Link](https://drive.google.com/file/d/1jLiKG2AT2 zy1PA-RoTqt9MBcPOHSizz/view?usp=sharing)[cite: 567].
* [cite_start]**Dataset**: [Kaggle Link](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia)[cite: 563].
