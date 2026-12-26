# RDD2022 China Subset for RDD-YOLO

This repository provides the China subset of RDD2022 used in the study "RDD-YOLO: A Context-Aware Global–Local Feature Enhancement Framework for Road Damage Detection".

## 1. Dataset Source

Original dataset: RDD2022

https://doi.org/10.6084/m9.figshare.21431547.v1

The China subset contains images captured by drones and motorbikes.

## 2. Dataset Distribution

| Split | Images | Annotated instances |
|---|---:|---:|
| Training | 3,410 | 6,823 |
| Validation | 963 | 1,941 |
| Reserved | 505 | -- |
| Total | 4,878 | 8,764 |

The reserved images include 500 official test images without publicly available annotations and five drone images containing no annotated objects in the original XML files.

These 505 images were excluded from training and quantitative evaluation.

All quantitative experiments conducted in this study were evaluated on the validation set.

## 3. Damage Categories

| Class ID | Category | Description | Instances |
|---|---|---|---:|
| 0 | D00 | Longitudinal crack | 4,104 |
| 1 | D10 | Transverse crack | 2,359 |
| 2 | D20 | Alligator crack | 934 |
| 3 | D40 | Pothole | 321 |
| 4 | Repair | Road repair | 1,046 |

## 4. Annotation Format

The annotations are provided in YOLO format.

Each line represents one object:

class_id x_center y_center width height

All bounding box coordinates are normalized to the image dimensions.

## 5. Data Verification

The per-image annotation counts for the five selected categories were verified against the original RDD2022 XML annotations.

Three instances labeled as Block crack were excluded from the five-category analysis.

## 6. Acknowledgements

We acknowledge the original RDD2022 dataset authors for making the dataset publicly available. Please cite the original dataset when using these data.
