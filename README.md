# Deep Learning for Cancer Detection

Academic computer vision project comparing convolutional neural network optimization, data augmentation and transfer-learning ensembles for **lung histopathological image classification**.

Developed for COMP-4740 at the University of Windsor (Winter 2025).

## Overview

The project uses the lung image subset of the [Lung and Colon Cancer Histopathological Images dataset](https://www.kaggle.com/datasets/andrewmvd/lung-and-colon-cancer-histopathological-images) to explore three approaches:

- Training a custom CNN as a baseline and optimizing its hyperparameters using grid, random and Bayesian search.
- Evaluating image augmentation techniques, including RandAugment, MixUp and CutMix.
- Combining ResNet50, VGG16 and DenseNet121 in a transfer-learning ensemble.

## Results

The saved outputs in the notebooks report the following test accuracies for selected experiments.

| Experiment | Saved test accuracy |
| --- | ---: |
| Manual baseline CNN | 85.53% |
| Bayesian hyperparameter search | 94.23% |
| Grid search | 95.70% |
| Transfer-learning ensemble | 99.83% |

These are historical notebook results, not newly reproduced measurements. The notebooks use their own data splitting and training procedures, so the figures are not necessarily a controlled head-to-head benchmark. The dataset contains augmented histopathology images; image-level splits may include correlated samples. An independent, patient-level validation would be needed before making clinical performance claims.

See the [project report](COMP_4740_CNN_Project.pdf) and notebooks for the experimental details.

## Notebook guide

| File | Purpose |
| --- | --- |
| [Ensemble.ipynb](Ensemble.ipynb) | Transfer learning with ResNet50, VGG16 and DenseNet121; ensemble predictions and evaluation |
| [Data_Augmentation.ipynb](Data_Augmentation.ipynb) | Augmentation experiments and model evaluation |
| [Lung-Cancer-Manual-v2.ipynb](Lung-Cancer-Manual-v2.ipynb) | Custom CNN baseline |
| [Lung-Cancer-Manual-v3-grid-search.ipynb](Lung-Cancer-Manual-v3-grid-search.ipynb) | Grid search |
| [Lung-Cancer-Manual-v3-random-search.ipynb](Lung-Cancer-Manual-v3-random-search.ipynb) | Random search |
| [Lung-Cancer-Manual-v3-bayesian-optimization.ipynb](Lung-Cancer-Manual-v3-bayesian-optimization.ipynb) | Bayesian optimization |

## Getting started

The notebooks were developed using Python and TensorFlow/Keras with NumPy, scikit-learn, Matplotlib and additional image-processing utilities. The original environment is not locked.

```bash
python -m venv .venv
# Activate the environment for your operating system.
python -m pip install jupyter tensorflow keras numpy pandas scikit-learn matplotlib seaborn pillow opencv-python kagglehub bayesian-optimization
python -m jupyter notebook
```

1. Obtain the dataset from the linked Kaggle source under its terms.
2. The ensemble and manual CNN notebooks use KaggleHub to obtain the dataset. Confirm the downloaded directory matches the layout expected by the notebook.
3. For the augmentation notebook, place the extracted lung image folders under `Data/lung_image_sets/` or adjust its Windows-style local path for your environment.
4. Open the desired notebook and execute its cells in order. Training can require significant compute; a compatible GPU is recommended. Review the current TensorFlow/Keras and optimizer versions if an older notebook API is no longer supported.

## My contribution

Matthew Muscedere focused on the ensemble modeling, including the ensemble notebook and the associated methodology, results and conclusion in the report.

## Scope and attribution

This is collaborative academic research, not a clinically validated diagnostic tool. It is not intended for patient care.

No repository-wide software license has been declared. Consult the original dataset terms and obtain any necessary contributor permission before reusing or redistributing the code, models or data.
