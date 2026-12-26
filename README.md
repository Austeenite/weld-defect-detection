# Weld Defect Detection with YOLO11

A personal demo that detects Good Weld, Bad Weld and Defect regions in weld images.

## Method
- Data: [Welding Defect - Object Detection](https://www.kaggle.com/datasets/sukmaadhiwijaya/welding-defect-object-detection?resource=download) by Sukma Adhi Wijaya (Kaggle, listed as CC0: Public Domain). The full dataset is not redistributed here.
- Model: YOLO11n, transfer learning from COCO weights, 640 px, up to 50 epochs with early stopping.
- Version: v2 of the dataset (2,028 images: 1,619 training, 283 validation, 126 test). Exact copies of held-out images are removed from training.
- Evaluation: held-out test split.

## Results (v2 test set, 126 images)
| Class | Precision | Recall | mAP50 | mAP50-95 |
|---|---|---|---|---|
| Bad Weld | 0.70 | 0.81 | 0.80 | 0.52 |
| Good Weld | 0.56 | 0.76 | 0.72 | 0.45 |
| Defect | 0.31 | 0.37 | 0.29 | 0.13 |
| **All** | **0.52** | **0.65** | **0.61** | **0.37** |

Trained for 50 epochs. Defect detection is weak, so the model is not suitable for unsupervised inspection.

![Example predictions](predictions.png)

## Limitations
- Small public dataset; not validated on site images, lighting or cameras.
- The accept/reject rule is illustrative and is not a welding acceptance standard.

## Next steps
- Review the Defect labels, then try larger input images and longer training (the best epoch was the last one).
- Test on images from the intended camera and site.

## How to run
Open `weld_defect_detection_kaggle.ipynb` in Google Colab, select a T4 GPU and run all cells.

Built with Ultralytics YOLO (AGPL-3.0).
