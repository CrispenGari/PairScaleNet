## PairScaleNet

[![Version](https://img.shields.io/badge/version-0.1.0-146350)](CHANGELOG.md)
[![Python](https://img.shields.io/badge/python-3.10%2B-245887)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.6%2B-EE4C2C)](https://pytorch.org/)
[![License](https://img.shields.io/badge/license-MIT-146350)](LICENSE)

PairScaleNet is a lightweight convolutional neural network for **224 × 224 RGB images**, implemented in PyTorch. Its core building block learns how much local detail and wider context to use in each feature channel.

This repository covers two experiments. The first compares **PairScaleNet-Small** and **PairScaleNet-Large** with four established classifiers on chest X-rays. The second trains both variants on **233 medical image classes** and saves their weights for transfer learning.

[Medical Atlas on Kaggle](https://www.kaggle.com/datasets/crispen5gar/pairscalenet-medical-atlas/data) · [Training notebook](weights/PairScaleNet.ipynb) · [Medical weights and results](weights/README.md)

## Notebooks

| Notebook                                                                    | Purpose                                                                                                    |
| --------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| [Pneumonia classification benchmark](comparison/PairScaleNet.ipynb)         | Compare accuracy, model size and computational cost across six architectures trained from scratch.         |
| [Medical Atlas dataset creation](datasets/PairScaleNet_Medical_Atlas.ipynb) | Prepare the public medical datasets, assign class labels and create training, validation and test folders. |
| [Medical weights training](weights/PairScaleNet.ipynb)                      | Train Small and Large on the broad view of Medical Atlas v1 and select each checkpoint by validation loss. |

## Medical weights training

We trained both models from scratch on the [PairScaleNet Medical Atlas on Kaggle](https://www.kaggle.com/datasets/crispen5gar/pairscalenet-medical-atlas/data). The `broad` view contains **162,753 images** across 233 classes, including radiographs, CT, MRI, ultrasound, retinal images, endoscopy and microscopy. The labels describe findings, anatomical views, tissues and cell types.

The [training notebook](weights/PairScaleNet.ipynb) used 90,433 training images, 45,189 validation images and 27,131 test images. Both models trained for **30 epochs with seed 42**, a batch size of 32, AdamW and class-weighted cross-entropy. We evaluated the checkpoint with the lowest validation loss for each model.

| Model                                                                                                   | Selected epoch | Training accuracy | Validation accuracy | Test accuracy | Parameters | Checkpoint |
| ------------------------------------------------------------------------------------------------------- | -------------: | ----------------: | ------------------: | ------------: | ---------: | ---------: |
| [PairScaleNet-Small](weights/PairScaleNet_medical_results/v1_broad_seed42/pairscalenet_small_seed42.pt) |             17 |            70.77% |              68.73% |    **69.22%** |    546,809 |   2.21 MiB |
| [PairScaleNet-Large](weights/PairScaleNet_medical_results/v1_broad_seed42/pairscalenet_large_seed42.pt) |             11 |            70.14% |              68.50% |    **68.77%** |  1,975,761 |   7.73 MiB |

Small correctly classified 123 more test images than Large in this single run. The [weights README](weights/README.md) gives the training protocol, learning curves, computational requirements, separate two-label chest X-ray evaluation and instructions for loading either checkpoint.

## Architecture

Both variants use a convolutional stem, four stages of PairScaleBlocks, a pointwise projection, global average pooling, dropout and a linear classifier. Each stage halves the spatial resolution, producing feature maps of 56 × 56, 28 × 28, 14 × 14 and 7 × 7.

| Variant | Channels per stage | Blocks per stage | Pooled features | Dropout | Parameters with 1 output | Parameters with 233 outputs |
| ------- | ------------------ | ---------------- | --------------: | ------: | -----------------------: | --------------------------: |
| Small   | 16, 32, 64, 128    | 1, 2, 3, 2       |             512 |    0.20 |                  427,793 |                     546,809 |
| Large   | 32, 56, 112, 224   | 1, 2, 5, 3       |             768 |    0.30 |                1,797,353 |                   1,975,761 |

### PairScaleNet-Small · 233 classes

The Small model uses eight PairScaleBlocks. Its final projection produces 512 channels. Global average pooling reduces each channel to one value, and a linear layer maps the resulting 512 features to 233 logits.

![PairScaleNet-Small with four stages, eight PairScaleBlocks and a 512-to-233 classifier](weights/architecture/PairScaleNet_223-small_page-0001.jpg)

### PairScaleNet-Large · 233 classes

The Large model uses eleven PairScaleBlocks and wider stages. Its final stage has 224 channels. The projection and pooling layers produce 768 features for the 233-class classifier.

![PairScaleNet-Large with four stages, eleven PairScaleBlocks and a 768-to-233 classifier](weights/architecture/PairScaleNet_223-large_page-0001.jpg)

### PairScaleBlock

Two successive 3 × 3 depthwise convolutions produce a local
feature map $L$ and a wider-context feature map $C$.

#### 1. Adaptive Channel Gating

```math
g = \sigma\left(\mathrm{Conv}_{1 \times 1}\left(\mathrm{GAP}(|C - L|)\right)\right)
```

#### 2. Feature Fusion

```math
F = L + g \odot (C - L)
```

#### 3. Residual Connection

```math
Y = X + \mathrm{Mix}(F)
```

A gate near zero favours local detail. A gate near one favours wider context. The block then mixes channels with pointwise convolutions and adds the original input $X$ through a residual connection.

The diagram labels the fused features $Z$, which correspond to $F$ in the equations.

![PairScaleBlock with two spatial scales, adaptive channel gating, feature fusion and an identity shortcut](weights/architecture/PairScaleNet_223-Block_pages-to-jpg-0001.jpg)

<details>
<summary>Original diagrams for the binary pneumonia benchmark</summary>

![PairScaleBlock showing the two depthwise convolutions, channel gate, fusion and residual connection](architecture/PairScale%20Block_page-0001.jpg)

#### PairScaleNet-Small

![PairScaleNet-Small from the RGB input through four stages to the classifier](architecture/PairScaleNet-Small_page-0001.jpg)

#### PairScaleNet-Large

![PairScaleNet-Large from the RGB input through four stages to the classifier](architecture/PairScaleNet%20-%20Large_page-0001.jpg)

</details>

## Pneumonia classification benchmark

The [benchmark notebook](comparison/PairScaleNet.ipynb) trained PairScaleNet-Small, PairScaleNet-Large, MobileNetV2, MobileNetV3-Small, MobileNetV3-Large and EfficientNet-B0 from scratch. Each model used a single output for the binary task. The medical checkpoints above were trained separately.

| Setting              | Protocol                                                                                                 |
| -------------------- | -------------------------------------------------------------------------------------------------------- |
| Training             | 6 epochs per run with AdamW and binary cross-entropy with logits                                         |
| Random seeds         | 7, 23 and 42, giving 18 runs                                                                             |
| Checkpoint selection | Lowest validation loss on the primary dataset                                                            |
| Evaluation           | Primary test set and two external datasets, using the same checkpoint                                    |
| Accuracy             | 95% Wilson confidence interval per run and dataset, plus mean and sample standard deviation across seeds |
| Efficiency           | Parameters, MACs, estimated FLOPs, checkpoint size, training time and single-image inference latency     |
| Visualisation        | Grad-CAM for both PairScaleNet variants                                                                  |

The [primary dataset](https://www.kaggle.com/datasets/yusufmurtaza01/chest-xray-pneumonia-balanced-dataset) supplies the training, validation and test images. [External I](https://www.kaggle.com/datasets/yusufmurtaza01/pediatric-chest-xray-pneumonia-balanced-dataset) and [External II](https://www.kaggle.com/datasets/maestroalert/pneumonia) were evaluated with the selected checkpoints.

> **Interpreting the benchmark.** The notebook’s overlap check found 10 training images in validation, one in the 30-image primary test set and 6,779 in External I. External II had no exact file matches with the other splits. The overlap limits conclusions about generalisation, and exact file comparison alone cannot establish patient independence.

### Reading the benchmark results

| File                                                                                                                                            | Contents                                                    |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| [Comparison summary](comparison/PairScaleNet_results/comparison_summary.csv)                                                                    | Accuracy across seeds and computational cost for each model |
| [Accuracy and Wilson intervals](comparison/PairScaleNet_results/accuracy_wilson_95.csv)                                                         | Results by model, seed and evaluation dataset               |
| [Model efficiency](comparison/PairScaleNet_results/model_efficiency.csv)                                                                        | Checkpoint size, operations and timing measurements         |
| [Training summary](comparison/PairScaleNet_results/training_summary.csv) and [epoch history](comparison/PairScaleNet_results/epoch_history.csv) | Run summaries and learning curves                           |

## Reusing the medical weights

Load the 233-class checkpoint into the matching variant before replacing its final linear layer. Small accepts 512 input features at the classifier and Large accepts 768. For binary classification, use one output with `BCEWithLogitsLoss`. For multiclass classification, use one output per class with `CrossEntropyLoss`. Keep the [class mapping and normalisation statistics](weights/PairScaleNet_medical_results/v1_broad_seed42/settings.json) with the original checkpoint.

## Research use and acknowledgements

Please acknowledge the [PairScaleNet Medical Atlas](https://www.kaggle.com/datasets/crispen5gar/pairscalenet-medical-atlas/data) and cite the original dataset contributors listed in [ACKNOWLEDGEMENTS.md](datasets/MedicalAtlas/datasets/v1/ACKNOWLEDGEMENTS.md). The [dataset creation notebook](datasets/PairScaleNet_Medical_Atlas.ipynb) describes how the images were organised. Review each collection’s reuse terms before redistributing data or weights.

The [MIT licence](LICENSE) covers the repository code. Check for overlap between pretraining and evaluation data and reserve an independent cohort for validation. These research results do not establish clinical validity.
