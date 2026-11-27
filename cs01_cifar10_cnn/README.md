# Case Study 01: CIFAR-10 image classification with a CNN

Analytics Solutions Bootcamp #07, Artificial Intelligence Essentials

A convolutional neural network (Keras) that classifies the 10 CIFAR-10 object classes. The notebook loads and normalizes the images, trains a baseline CNN, plots training and validation accuracy and loss, evaluates on the test set, inspects individual predictions, then modifies the architecture and compares the models. It ends with a short reflection.

## Results (test accuracy on 10,000 unseen images)
| Model | Change | Parameters | Test accuracy |
|---|---|---|---|
| Baseline CNN | 32 and 64 filters, Dense 128, Dropout 0.3 | 545,098 | 70.51% |
| Exp A | Third convolutional block (128 filters) | 356,810 | 72.05% |
| Exp D | Dropout 0.5 | 545,098 | 70.71% |
| Exp E | Data augmentation (flip, rotation, zoom) | 545,098 | 69.20% |
| Combined A + E + F | Deeper network, augmentation, early stopping | 356,810 | **75.27%** |

Training took about 65 s for the baseline and 197 s for the combined model on a Colab T4 GPU.

## What I found
- The baseline overfit: training accuracy 82.0% against 72.3% validation, with the lowest validation loss at epoch 7.
- Augmentation alone hurt (69.20%) because the small network under-fit the harder images. Combined with an extra convolutional block and early stopping it gave the best model, +4.76 points over the baseline, with no overfitting (train minus validation gap -0.021 against +0.097).
- The hardest classes were bird (52%), cat (54%) and dog (57%); the easiest were ship and automobile (84%). The most common confusion was dog predicted as cat (198 times).
- All 12 of the most confident mistakes showed 100% confidence, so a high probability is not a guarantee.
- Robustness: the best model fell from 75.27% to 70.49% on darkened images, 66.86% at lower contrast and 56.89% with mild noise.
- One run per setting. Differences below about 0.5 points (for example dropout, +0.2) are within run-to-run noise.

## Run it
1. `pip install -r requirements.txt`
2. Open `07_cs01_cifar10_cnn.ipynb` in Jupyter, Google Colab or Databricks and run all cells.

CIFAR-10 is downloaded automatically by Keras, so no data files are included. A GPU makes training much faster.
