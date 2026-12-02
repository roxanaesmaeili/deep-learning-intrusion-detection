# Network Intrusion Detection Using Deep Learning and BERT

## Project Overview

This project investigates the effectiveness of deep learning architectures and pretrained transformer models in detecting malicious network traffic.

Six model architectures were implemented and evaluated across three cybersecurity datasets to compare classification performance, generalisation and computational trade-offs.

This project was developed as part of the final-year Deep Learning module (M34705) at the University of Portsmouth.

## Models Implemented

- Multi-Layer Perceptron (MLP)
- Deep Neural Network (DNN)
- Convolutional Neural Network (CNN)
- Recurrent Neural Network (RNN)
- Long Short-Term Memory (LSTM)
- Fine-tuned BERT (bert-base-uncased)

## Datasets

| Dataset | Original Records | Records After Preprocessing |
|---|---:|---:|
| N-BaIoT | 311,913 | 192,379 |
| UNSW-NB15 | 2,540,047 | 2,032,395 |
| TON-IoT | 211,043 | 183,549 |

All datasets were used for binary classification of normal and malicious network traffic.

## Methodology

- Data cleaning and duplicate removal
- Feature engineering and selection
- Numerical feature standardisation
- Categorical feature encoding
- Data leakage prevention
- Stratified 70/15/15 train, validation and test splits
- Neural network development using PyTorch
- Model training using the Adam optimiser
- Hyperparameter optimisation
- Transfer learning and BERT fine-tuning
- Class-weighted loss for selected experiments
- Performance evaluation on held-out test data

## Model Performance

Baseline test accuracy (%):

| Model | N-BaIoT | UNSW-NB15 | TON-IoT |
|---|---:|---:|---:|
| MLP | 99.75 | 98.93 | 99.12 |
| DNN | 99.84 | 99.01 | 99.31 |
| CNN | 99.70 | 98.32 | 93.17 |
| RNN | 99.72 | 97.60 | 97.61 |
| LSTM | 99.76 | 98.52 | 77.89 |
| BERT | 99.71 | 98.24 | 99.31 |

## Model Optimisation

The DNN was further optimised through learning-rate adjustments and extended training.

| Dataset | Baseline DNN | DNN with Extended Training |
|---|---:|---:|
| N-BaIoT | 99.8441% | 99.8579% |
| UNSW-NB15 | 99.0061% | 99.0625% |
| TON-IoT | 99.3099% | 99.3789% |

## Key Findings

- The DNN achieved the most consistent classification performance across all three datasets.
- Extended training improved DNN accuracy across all datasets.
- BERT achieved 99.46% attack recall on UNSW-NB15, compared with 85.69% for the baseline DNN, but generated more false positives.
- Recurrent architectures demonstrated limitations when processing tabular features rather than genuine temporal sequences.
- Accuracy alone was insufficient for evaluating performance on imbalanced cybersecurity datasets.

BERT was trained using smaller training subsets and a different feature representation, which limits direct architectural comparisons.

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- Balanced accuracy
- Confusion matrices
- Training and validation loss

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- KaggleHub
- Jupyter Notebook
- Google Colab

## Repository Structure

| Notebook | Description |
|---|---|
| N_BaIoT.ipynb | Neural network training and evaluation on N-BaIoT |
| UNSW_NB15.ipynb | Neural network training and evaluation on UNSW-NB15 |
| TON_IoT.ipynb | Neural network training and evaluation on TON-IoT |
| BERT_N_BaIoT.ipynb | BERT fine-tuning on N-BaIoT |
| BERT_UNSW_NB15.ipynb | BERT fine-tuning on UNSW-NB15 |
| BERT_TON_IoT.ipynb | BERT fine-tuning on TON-IoT |

## Running the Notebooks

The notebooks require Python and the libraries listed above.

UNSW-NB15 and TON-IoT are downloaded using KaggleHub. The N-BaIoT experiments require the original N-BaIoT Dataset-2.csv file separately.

Some notebooks use Google Colab-specific file paths. These may need to be adjusted when running locally.

GPU acceleration is recommended for BERT training.

## Limitations and Future Work

Future improvements include evaluation on independent network environments, repeated experiments with different random seeds and alternative feature representations for recurrent architectures.

## Author

Roxana Esmaeili

BSc (Hons) Data Science and Artificial Intelligence

University of Portsmouth
