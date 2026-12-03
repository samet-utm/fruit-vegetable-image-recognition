# Fruit and Vegetable Image Recognition — Baseline CNN

Exploratory computer vision project, added to the academic portfolio in December 2026. This is a work in progress: the archived baseline training run is complete, but independent test evaluation is not recorded.

## Dataset

[Kaggle Fruit and Vegetable Image Recognition](https://www.kaggle.com/datasets/kritikseth/fruit-and-vegetable-image-recognition), downloaded through KaggleHub (archived run: version 8). The dataset is not redistributed. Verify its licensing and usage terms before downloading or redistributing images.

| Split | Images |
|---|---:|
| Training | 3,115 |
| Validation | 351 |
| Test | 359 |
| Total | 3,825 |

All three splits contain 36 classes. PIL image verification reported zero corrupt files; this does not establish label accuracy or absence of duplicates.

## Baseline methodology

- RGB images resized to 224 × 224; batch size 32; seed 42 for TensorFlow and NumPy.
- Random flip, rotation, zoom, translation and contrast augmentation; pixel rescaling.
- Four convolutional blocks (32, 64, 128, 256 filters), batch normalization, max pooling, global average pooling, dense layer and dropout (0.40).
- 427,876 total parameters (426,916 trainable).
- Adam (initial learning rate 0.001), sparse categorical cross-entropy, 20 epochs; checkpointing by validation accuracy, early stopping and learning-rate reduction by validation loss.

## Archived results

| Metric | Value |
|---|---:|
| Final training accuracy | 57.62% |
| Final validation accuracy | 68.09% |
| Best recorded validation accuracy (epoch 17) | 69.23% |
| Final validation loss | 1.0626 |
| Independent test accuracy | Not recorded |

`training_history.csv` transcribes the 20 recorded epoch summaries. These are existing outputs, not new experimental results. The checkpoint selected by validation accuracy and the weights restored by the early-stopping callback (validation loss, epoch 18) are not necessarily identical.

## Running

Open the notebook in Google Colab, mount your own Google Drive and execute the cells in order. A GPU is recommended; the archived run reported no GPU. KaggleHub downloads the dataset (the notebook currently uses the default dataset version; check version 8 for historical reproduction). Outputs are written under `MyDrive/Fruit_Vegetable_Project`. Install dependencies from `requirements.txt` if required. The original run used TensorFlow 2.20.0; other versions were not fully recorded.

## Limitations and next steps

The original test cells referenced undefined variables and had no outputs. In this portfolio edition they are replaced by an explicitly unexecuted optional evaluation cell that loads the best-validation-accuracy checkpoint and evaluates the test split. Sample-image and widget outputs were removed; the archived training logs and dataset-distribution plot are retained. The model checkpoint and dataset are not included. Future work should assess duplicate images across splits, per-class precision/recall/F1, confusion matrices, and compare with transfer-learning models. No independent test or robustness results are claimed. This portfolio edition has not been rerun.
