
# Few-Shot Image Classification under Noisy Support Labels

## Project Overview
This project investigates few-shot image classification under noisy support labels using Prototypical Networks.

## Dataset
- CIFAR-100
- 100 image classes
- 80 classes used for meta-training
- 20 unseen classes used for meta-testing
- Images: 32x32 RGB

## Methodology
1. CNN-based feature encoder.
2. Episodic few-shot learning.
3. Prototypical Networks for classification.
4. Support-label noise injection at different rates.
5. Confidence-based prototype refinement.

## Experimental Setup
- 5-way classification
- 5-shot support set
- 10 query images per class
- 500 training episodes
- 100 evaluation episodes per noise level

## Results

| Support Label Noise | Baseline Accuracy | Refinement Accuracy |
|---|---:|---:|
| 0% | 50.90% | 49.04% |
| 20% | 45.14% | 44.16% |
| 40% | 39.06% | 38.72% |
| 60% | 29.10% | 28.56% |

## Key Findings
- Classification accuracy decreases as support-label noise increases.
- Confidence-based prototype refinement did not outperform the baseline.
- The experiments highlight the difficulty of few-shot classification with corrupted support labels.

## Limitations
- Experiments use CIFAR-100 only.
- Evaluation is based on a limited number of episodes.
- The refinement strategy is a simple confidence-based heuristic.
- Results require further validation across multiple random seeds.

## Technologies
Python, PyTorch, Torchvision, NumPy, Matplotlib, Google Colab.

## Project Scope
This is an implementation and experimental investigation of few-shot learning under noisy support labels. It does not claim a novel learning algorithm.
