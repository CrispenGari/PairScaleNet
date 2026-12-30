### PairScaleNet

PairScaleNet is a lightweight convolutional neural network for **224 × 224 RGB images**, implemented in PyTorch. Its core building block learns how much local detail and wider context to use in each feature channel.

### Notebooks

| Notebook                                                            | Research question or Description                                                                                                                                                                                                                                                                                               |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [Pneumonia classification benchmark](comparison/PairScaleNet.ipynb) | How do PairScaleNet-Small and PairScaleNet-Large compare with 4 established classifiers in accuracy, speed and model size?                                                                                                                                                                                                     |
| [Medical image pretraining](weights/PairScaleNet.ipynb)             | How can we train both variants on diverse medical images and reuse their learned features for other classification tasks?                                                                                                                                                                                                      |
| [MedicalAtlas Dataset](datasets/PairScaleNet_Medical_Atlas.ipynb)   | This notebook contains the images acquired from medical public repositories on Kaggle which will be used to train the model weights of `PairScaleNet`. The dataset will not be in this repository, it will be made available on Kaggle. Read the [ACKNOWLEDGEMENTS.md](datasets/MedicalAtlas/datasets/v1/ACKNOWLEDGEMENTS.md). |

Open either notebook in Jupyter with a PyTorch and torchvision environment. For the benchmark, configure Kaggle access before running the download cells. For medical pretraining, point the data path to the prepared image folders.

### Architecture

Both variants use a convolutional stem, four stages of PairScaleBlocks, global average pooling, dropout and a linear classifier. Each stage halves the spatial resolution, producing feature maps of 56 × 56, 28 × 28, 14 × 14 and 7 × 7.

| Variant            | Channels per stage | Blocks per stage | Pooled features | Dropout | Parameters¹ |
| ------------------ | ------------------ | ---------------- | --------------: | ------: | ----------: |
| PairScaleNet-Small | 16, 32, 64, 128    | 1, 2, 3, 2       |             512 |    0.20 |     427,793 |
| PairScaleNet-Large | 32, 56, 112, 224   | 1, 2, 5, 3       |             768 |    0.30 |   1,797,353 |

¹ Counts include the single-output classifier used for binary pneumonia classification. Each additional output adds 513 parameters to Small and 769 to Large.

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

![PairScaleBlock showing the two depthwise convolutions, channel gate, fusion and residual connection](architecture/PairScale%20Block_page-0001.jpg)

#### PairScaleNet-Small

![PairScaleNet-Small from the RGB input through four stages to the classifier](architecture/PairScaleNet-Small_page-0001.jpg)

#### PairScaleNet-Large

![PairScaleNet-Large from the RGB input through four stages to the classifier](architecture/PairScaleNet%20-%20Large_page-0001.jpg)

### Pneumonia classification benchmark

The benchmark trains all 21 models from scratch. The baselines span MobileNet, EfficientNet, ResNet, DenseNet, AlexNet, VGG, GoogLeNet and Inception v3.

| Setting              | Protocol                                                                                                 |
| -------------------- | -------------------------------------------------------------------------------------------------------- |
| Training             | 6 epochs per run with AdamW and binary cross-entropy with logits                                         |
| Random seeds         | 7, 23 and 42, giving 18 planned runs                                                                     |
| Checkpoint selection | Lowest validation loss on the primary dataset                                                            |
| Evaluation           | Primary test set and two external datasets, using the same checkpoint                                    |
| Accuracy             | 95% Wilson confidence interval per run and dataset, plus mean and sample standard deviation across seeds |
| Efficiency           | Parameters, MACs, estimated FLOPs, checkpoint size, training time and single-image inference latency     |
| Visualisation        | Grad-CAM for both PairScaleNet variants                                                                  |

The [primary dataset](https://www.kaggle.com/datasets/yusufmurtaza01/chest-xray-pneumonia-balanced-dataset) supplies the training, validation and test images. [External I](https://www.kaggle.com/datasets/yusufmurtaza01/pediatric-chest-xray-pneumonia-balanced-dataset) and [External II](https://www.kaggle.com/datasets/maestroalert/pneumonia) are reserved for evaluation.

### Reading the results

Start with the comparison table in the benchmark notebook. The notebook exports the following files to `PairScaleNet_results/`.

| File                                           | Contents                                                                      |
| ---------------------------------------------- | ----------------------------------------------------------------------------- |
| `comparison_summary.csv`                       | Accuracy across seeds alongside computational cost for each model             |
| `accuracy_wilson_95.csv`                       | Accuracy and confidence intervals for each model, seed and evaluation dataset |
| `model_efficiency.csv`                         | Computational cost, checkpoint size and timing measurements                   |
| `training_summary.csv` and `epoch_history.csv` | Run summaries and learning curves                                             |

### Medical image pretraining

The second notebook trains both variants on a multiclass collection spanning radiography, CT, MRI, ultrasound, retinal imaging, endoscopy and microscopy. Labels can describe findings, anatomical views or tissue and cell types.

To use the prepared dataset, select the `broad` or `balanced` ImageFolder directory. Each contains `train`, `val` and `test` folders. The two views share images, so use one view per experiment. Set the classifier size from the selected training folder’s class mapping.

For transfer learning, load the checkpoint into the matching variant and replace its final linear layer. Use 512 input features for Small or 768 for Large. Set one output for binary classification with `BCEWithLogitsLoss`, or one output per class for multiclass classification with `CrossEntropyLoss`. Keep the original class mapping and normalisation statistics with the checkpoint.

### Research use

The pneumonia benchmark and medical pretraining are separate experiments. When evaluating a pretrained checkpoint, check for overlap with the pretraining collection and reserve an independent test cohort. Performance on the mixed medical dataset alone cannot establish clinical validity.

Please credit the original dataset contributors and follow each collection’s reuse terms. Keep Kaggle credentials and patient-level records out of the repository.
