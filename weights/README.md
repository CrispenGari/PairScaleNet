## PairScaleNet medical weights

[PairScaleNet](../README.md) · [Training notebook](PairScaleNet.ipynb) · [Medical Atlas on Kaggle](https://www.kaggle.com/datasets/crispen5gar/pairscalenet-medical-atlas/data) · [Saved training results](PairScaleNet_medical_results/v1_broad_seed42/)

We trained **PairScaleNet-Small** and **PairScaleNet-Large** from scratch on 233 classes from the [PairScaleNet Medical Atlas](https://www.kaggle.com/datasets/crispen5gar/pairscalenet-medical-atlas/data). The aim was to learn features that researchers can reuse for other medical image classification tasks. Both checkpoints use the `broad` view of version 1 and a single random seed of **42**.

## Checkpoints and accuracy

Download the state dictionary for the matching architecture and keep [settings.json](PairScaleNet_medical_results/v1_broad_seed42/settings.json) with it. The settings preserve the output indices, class names and RGB normalisation statistics.

| Checkpoint                                                                                      | Best epoch | Validation loss | Training accuracy | Validation accuracy | Test accuracy |     Size |
| ----------------------------------------------------------------------------------------------- | ---------: | --------------: | ----------------: | ------------------: | ------------: | -------: |
| [PairScaleNet-Small](PairScaleNet_medical_results/v1_broad_seed42/pairscalenet_small_seed42.pt) |         17 |          1.1591 |            70.77% |              68.73% |    **69.22%** | 2.21 MiB |
| [PairScaleNet-Large](PairScaleNet_medical_results/v1_broad_seed42/pairscalenet_large_seed42.pt) |         11 |          1.1645 |            70.14% |              68.50% |    **68.77%** | 7.73 MiB |

We selected each checkpoint by its lowest validation loss over 30 epochs. Training accuracy comes from the augmented training batches at the selected epoch. The restored Small checkpoint classified 18,781 of 27,131 test images correctly. Large classified 18,658 correctly. The difference of 0.45 percentage points describes this single run.

[Accuracy table](PairScaleNet_medical_results/v1_broad_seed42/accuracy.csv) · [Small training log](PairScaleNet_medical_results/v1_broad_seed42/pairscalenet_small_seed42.json) · [Large training log](PairScaleNet_medical_results/v1_broad_seed42/pairscalenet_large_seed42.json)

## Training data

The [dataset creation notebook](../datasets/PairScaleNet_Medical_Atlas.ipynb) combines publicly available collections into folders compatible with `torchvision.datasets.ImageFolder`. The [class distribution](PairScaleNet_medical_results/v1_broad_seed42/class_distribution.csv) records the image count for each class in each split.

| Split      |      Images | Classes | Minimum images per class | Maximum images per class |
| ---------- | ----------: | ------: | -----------------------: | -----------------------: |
| Training   |      90,433 |     233 |                        1 |                    1,000 |
| Validation |      45,189 |     233 |                        1 |                      500 |
| Testing    |      27,131 |     233 |                        1 |                      300 |
| **Total**  | **162,753** | **233** |                          |                          |

The broad and balanced views share images. We used the broad view alone. Some classes have only one training example, so overall accuracy gives limited information about performance on those classes.

## Architectures for 233 classes

### PairScaleNet-Small

A 16-channel stem processes each 224 × 224 RGB image. Four stages contain 1, 2, 3 and 2 PairScaleBlocks. The final projection and global average pooling produce 512 features. Dropout at 0.20 precedes the linear layer that outputs 233 logits.

![PairScaleNet-Small with eight PairScaleBlocks, 512 pooled features and 233 output logits](architecture/PairScaleNet_223-small_page-0001.jpg)

### PairScaleNet-Large

A 24-channel stem feeds four stages with 1, 2, 5 and 3 PairScaleBlocks. The last stage has 224 channels. The projection and pooling layers produce 768 features, followed by dropout at 0.30 and a 768-to-233 linear layer.

![PairScaleNet-Large with eleven PairScaleBlocks, 768 pooled features and 233 output logits](architecture/PairScaleNet_223-large_page-0001.jpg)

### PairScaleBlock

Both models use two successive 3 × 3 depthwise convolutions. The first captures local features and the second adds wider spatial context. A learned channel gate blends the two responses. Pointwise convolutions then mix the channels before the residual connection adds the input.

![PairScaleBlock showing the two convolution scales, adaptive gate, feature fusion and residual path](architecture/PairScaleNet_223-Block_pages-to-jpg-0001.jpg)

## Training procedure

The [training notebook](PairScaleNet.ipynb) computes channel statistics from the training split and applies the same normalisation to all three splits. Pixel values are scaled to the range [0, 1] before normalisation.

| Channel |     Mean | Standard deviation |
| ------- | -------: | -----------------: |
| Red     | 0.475377 |           0.334134 |
| Green   | 0.401577 |           0.303497 |
| Blue    | 0.455680 |           0.317542 |

| Setting                | Value                                                                                                                       |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Input                  | 224 × 224 RGB                                                                                                               |
| Epochs                 | 30 per model                                                                                                                |
| Seed                   | 42                                                                                                                          |
| Batch size             | 32                                                                                                                          |
| Optimiser              | AdamW with PyTorch defaults                                                                                                 |
| Loss                   | Class-weighted cross-entropy                                                                                                |
| Training augmentation  | Rotation up to 5°, translation up to 2%, scaling from 0.95 to 1.05, and brightness and contrast jitter with probability 0.5 |
| Validation and testing | Tensor conversion and normalisation of the prepared images                                                                  |
| Checkpoint selection   | Lowest validation loss                                                                                                      |
| Precision              | CUDA mixed precision during training                                                                                        |

### Class weighting

The notebook calculates each class weight from the training split alone. With $N$ training images, $K$ classes and $n_i$ examples of class $i$, we use the following weighting rule.

```math
w_i = \left(\frac{N}{K \times n_i}\right)^{\alpha}, \qquad \alpha = 0.5
```

The square root increases the contribution of rare classes while moderating extreme weights. The notebook passes these values to `nn.CrossEntropyLoss(weight=class_weights)`.

### Learning curves

The curves show how training and validation loss and accuracy changed over 30 epochs. The [epoch history](PairScaleNet_medical_results/v1_broad_seed42/epoch_history.csv) contains the values used to draw them.

![Training and validation loss and accuracy over 30 epochs for PairScaleNet-Small and PairScaleNet-Large](PairScaleNet_medical_results/v1_broad_seed42/learning_curves.png)

## Computational requirements

The [efficiency measurements](PairScaleNet_medical_results/v1_broad_seed42/model_efficiency.csv) come from an NVIDIA RTX 3000 Ada Generation Laptop GPU running PyTorch 2.9.0+cu126 with two data-loading workers.

| Model | Parameters |  MMACs | GFLOPs | Peak GPU allocation |   Training time | Median latency per image |
| ----- | ---------: | -----: | -----: | ------------------: | --------------: | -----------------------: |
| Small |    546,809 |  56.78 |  0.114 |           295.1 MiB | 5 h 15 min 36 s |                19.630 ms |
| Large |  1,975,761 | 205.28 |  0.411 |           558.1 MiB | 5 h 13 min 25 s |                 8.232 ms |

The notebook estimates two floating-point operations per multiply–accumulate. It measures median inference time on one image already on the GPU over 50 synchronised passes after 10 warm-up passes. Small used fewer operations and less memory. Large recorded lower latency on this GPU. Repeat the timing on the intended deployment hardware.

## External chest X-ray evaluation

After training, we evaluated both checkpoints on 7,927 images from [External II](https://www.kaggle.com/datasets/maestroalert/pneumonia). The notebook combines five Atlas logits into two scores using `logsumexp` within each group. The normal group contains two labels and the pneumonia group contains three. The remaining 228 logits are excluded from this decision.

| Model | Correct predictions | Two-label accuracy |
| ----- | ------------------: | -----------------: |
| Small |       7,639 / 7,927 |             96.37% |
| Large |       7,603 / 7,927 |             95.91% |

These [external results](PairScaleNet_medical_results/v1_broad_seed42/external_2_accuracy.csv) measure a different task from the 233-class test. Exact-pixel screening cannot exclude shared patients or different versions of a scan.

## Reproduce the training

1. Install compatible versions of [PyTorch and torchvision](https://pytorch.org/get-started/locally/), then install the notebook dependencies with `python -m pip install jupyterlab numpy pandas matplotlib pillow tabulate ptflops pigmenta kaggle`.
2. Download the [Medical Atlas from Kaggle](https://www.kaggle.com/datasets/crispen5gar/pairscalenet-medical-atlas/data) or run the [preprocessing notebook](../datasets/PairScaleNet_Medical_Atlas.ipynb). Set `atlas_dir` to the directory containing `broad/`, `broad_class_to_idx.json` and the manifest. The `broad/` folder should contain `train/`, `val/` and `test/`.
3. Open [PairScaleNet.ipynb](PairScaleNet.ipynb) with `weights/` as the working directory. Confirm that the three splits share the same 233 labels. Keep `BUILD = "v1"`, `VIEW = "broad"` and `SEED = 42`.
4. Use a fresh `RESULTS_DIR` for a new experiment. The notebook can reuse completed runs. Keep the original [seed-42 results](PairScaleNet_medical_results/v1_broad_seed42/) intact.
5. For the optional external evaluation, configure Kaggle access or provide the extracted `External2/` directory.

The supplied preparation manifest and training records agree on the class map and all per-class split counts. The saved training identifier differs from the preparation manifest checksum. The notebook can derive an identifier from local file metadata when the manifest is absent. Retain the exact manifest used for each future run.

## Load a checkpoint for transfer learning

Run the model definition cells in [PairScaleNet.ipynb](PairScaleNet.ipynb) first. From the `weights/` directory, load the complete 233-class state dictionary before replacing the final layer.

```python
from pathlib import Path
import json

import torch
import torch.nn as nn

run = Path("PairScaleNet_medical_results/v1_broad_seed42")
settings = json.loads((run / "settings.json").read_text(encoding="utf-8"))

def load_medical_model(variant):
    variants = {"small": PairScaleNetSmall, "large": PairScaleNetLarge}
    model = variants[variant](output_dim=settings["output_dim"])
    path = run / f"pairscalenet_{variant}_seed42.pt"
    state = torch.load(path, map_location="cpu", weights_only=True)
    model.load_state_dict(state, strict=True)
    return model.eval()

model = load_medical_model("small")  # Use "large" for PairScaleNet-Large.
```

For the original task, preserve `settings["class_to_idx"]` and use the RGB values in `settings["mean"]` and `settings["std"]`. For a new task, replace the classifier and create the optimiser after the replacement.

```python
num_classes = 11  # Replace with the number of classes in your dataset.
model.classifier[1] = nn.Linear(model.classifier[1].in_features, num_classes)
model.train()

criterion = nn.CrossEntropyLoss()
optimizer = torch.optim.AdamW(model.parameters())
```

## Acknowledgements

Please cite the [PairScaleNet Medical Atlas](https://www.kaggle.com/datasets/crispen5gar/pairscalenet-medical-atlas/data) and acknowledge the [original dataset contributors](../datasets/MedicalAtlas/datasets/v1/ACKNOWLEDGEMENTS.md). Review the [source-specific reuse terms](../datasets/MedicalAtlas/datasets/v1/sources.csv) before redistributing data or weights. Independent evaluation is required before any clinical use.
