# Chest X-ray Pneumonia Classification

A convolutional network, trained from scratch, that separates chest X-rays labelled normal from those labelled pneumonia. Much of the work went into checking that the score could be trusted.

## Results

Tested once, on 1,747 images held out until the end.

| | Baseline, one filter | Improved CNN |
| --- | ---: | ---: |
| Balanced accuracy | 92.12% | **95.75%** |
| Accuracy | 92.39% | **95.25%** |
| Specificity | 91.54% | **96.83%** |
| Sensitivity | 92.70% | **94.66%** |
| ROC-AUC | 0.9746 | **0.9918** |
| Trainable parameters | 2,252 | 59,362 |

<img src="figures/confusion_matrices.png" width="760" alt="Test confusion matrices for the baseline and the improved CNN">

## Before training: is the data honest?

- **Duplicates.** 32 redundant copies were removed, leaving 5,824 images.
- **Patients.** Filenames were used to build 4,167 candidate patient groups, and the 50/20/30 split keeps each group in one part. Patient identities can't be confirmed from the public data.
- **A shortcut.** Markings at the image border appeared in 73.5% of resized pneumonia images and 5.2% of normal ones, so a model could have learned the border instead of the lungs. Cropping 0.5% from each side brought both below 0.2%.

## What improved the baseline

Each improvement was tested on the validation set, measured in balanced accuracy.

| Improvement | How it was tested | Gain |
| --- | --- | ---: |
| Three convolutional blocks (16, 32, 64 filters) | Added alone to the baseline | +2.34 points |
| Small rotations, shifts and scaling | Removed from the final model | +1.09 points |
| Batch normalisation | Removed from the final model | +0.48 points |

## Files

- [chest-xray-pneumonia-classification.ipynb](chest-xray-pneumonia-classification.ipynb): the full study, with outputs. Images are compressed so that GitHub can show it.
- [figures/](figures): test set confusion matrices and ROC curves

To run it, set up a [Kaggle API token](https://www.kaggle.com/docs/api). The notebook downloads the [dataset](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia/data) and logs its training runs to Weights & Biases.

## Limits

This is a study on one public dataset, not a diagnostic tool. It was not tested on images from another hospital.

Individual coursework for COMP0188, Deep Representations and Learning, UCL, 2026. The notebook states how generative AI was used.
