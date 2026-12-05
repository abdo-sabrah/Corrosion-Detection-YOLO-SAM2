# Corrosion Detection and Instance Segmentation using YOLO26n-seg and SAM 2.1

A computer vision project exploring corrosion detection and instance segmentation using a fine-tuned YOLO26n-seg model and SAM 2.1.

## Project Overview

This project investigates deep learning-based corrosion detection and segmentation in images of corroded surfaces.

The main objective is to evaluate a fine-tuned YOLO26n-seg model and investigate whether integrating Segment Anything Model 2.1 (SAM 2.1) can improve segmentation quality.

The project compares both approaches using quantitative evaluation and visual predictions.

## Methodology

The project follows four main stages:

1. **Pretrained YOLO26n-seg baseline:** Evaluate the pretrained model before fine-tuning.
2. **YOLO26n-seg fine-tuning:** Fine-tune the pretrained segmentation model on the corrosion dataset.
3. **SAM 2.1 integration:** Use YOLO-predicted bounding boxes as prompts for SAM 2.1 to generate alternative segmentation masks.
4. **Comparative evaluation:** Compare both approaches using IoU, Dice, and inference time.

SAM 2.1 is used as a prompt-based segmentation model, not as an independent corrosion detector.

## Dataset

**Corrosion Computer Vision Dataset v1**

- Source: [Roboflow Universe](https://universe.roboflow.com/workspace-1-4ckgh/corrosion-mmfrp/dataset/1)
- Task: Instance segmentation
- Classes: 1 — corrosion
- Image size: 640 × 640
- Total cleaned images: 17,314

The dataset was cleaned, validated, and checked for exact duplicate images across splits.

## Models and Technologies

- YOLO26n-seg
- SAM 2.1 Hiera Small
- Python
- PyTorch
- Ultralytics
- OpenCV
- NumPy
- Matplotlib
- Kaggle Notebooks

## Results and Visualizations

The following examples demonstrate the inference pipeline, including the original image, YOLO26n-seg predictions, and SAM 2.1 masks generated using YOLO bounding boxes as prompts.

### Prediction Example 1

![Corrosion Prediction Example 1](images/prediction_1.png)

### Prediction Example 2

![Corrosion Prediction Example 2](images/prediction_2.png)

### Prediction Example 3

![Corrosion Prediction Example 3](images/prediction_3.png)

## Quantitative Results

| Metric | YOLO26n-seg | YOLO26n-seg + SAM 2.1 |
|---|---:|---:|
| Mean IoU | 0.5419 | 0.3446 |
| Mean Dice | 0.6476 | 0.4562 |
| Pooled IoU | 0.5899 | 0.3941 |
| Pooled Dice | 0.7421 | 0.6248 |
| Average inference time | 18.31 ms | 213.26 ms |

YOLO26n-seg achieved better segmentation overlap scores and lower inference time in this experiment. The hybrid approach produced fewer false-positive images on the test set.

## Model Artifacts

The trained model checkpoints and configuration files are provided as a downloadable ZIP archive through GitHub Releases.

**Included files:**

- `best.pt` — Best fine-tuned YOLO26n-seg checkpoint.
- `last.pt` — Final YOLO26n-seg training checkpoint.
- `data.yaml` — Cleaned dataset configuration.
- `sam2.1_hiera_small.pt` — SAM 2.1 Hiera Small checkpoint.

**Download:** [Corrosion Project Artifacts — GitHub Releases]([https://github.com/abdo-sabrah/Corrosion-Detection-YOLO-SAM2/releases](https://github.com/abdo-sabrah/Corrosion-Detection-YOLO-SAM2/releases/download/v1.0.0/Corrosion_Project_Artifacts.zip))

## Conclusion

The experiments show that integrating SAM 2.1 with YOLO-generated prompts did not improve segmentation performance on the evaluated test set.

The results highlight the importance of empirical evaluation when integrating foundation models into existing computer vision pipelines.

## Future Work

- Improve dataset annotation quality and consistency.
- Explore prompt optimization for SAM 2.1.
- Experiment with larger segmentation architectures.
- Improve inference efficiency.
- Investigate deployment options.

## Repository Structure

```text
Corrosion-Detection-YOLO-SAM2/
│
├── README.md
├── requirements.txt
├── notebooks/
│   └── Corrosion_Detection.ipynb
│
└── images/
    ├── prediction_1.png
    ├── prediction_2.png
    └── prediction_3.png
```

## Acknowledgements

Dataset: [Corrosion Computer Vision Dataset v1](https://universe.roboflow.com/workspace-1-4ckgh/corrosion-mmfrp/dataset/1), provided through Roboflow Universe under the CC BY 4.0 license.
