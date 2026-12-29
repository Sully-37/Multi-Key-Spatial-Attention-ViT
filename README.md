# Multi-Key Spatial Attention for Vision Transformers

**Research:** Thomas O’Sullivan and Dr. David Hart | May 2025  
**Notebook implementation:** Thomas O’Sullivan

## Abstract

Vision Transformers use self-attention to learn relationships between image patches. This exploratory project investigates whether explicit spatial inductive biases can be introduced through multiple key projections, guiding attention toward different directional contexts.

The proposed attention block computes shared queries and values alongside five independently learned key projections. Four directional masks and an identity mask are applied to the resulting attention maps, and the five branch outputs are summed. A standard ViT-S/16 model trained from scratch on Food-101 serves as the intended baseline.

The two notebook configurations explore architectural depth reduction and regularization through data augmentation, label smoothing, dropout, stochastic depth, weight decay, and learning rate scheduling. The research goal is to evaluate how directional spatial priors affect model convergence and generalization in a controlled comparison.

## Notebooks

- [CVR_C_Multi_Key_Attention.ipynb](CVR_C_Multi_Key_Attention.ipynb) — proposed five-key directional attention architecture.
- [CVR_D_Baseline_ViT.ipynb](CVR_D_Baseline_ViT.ipynb) — standard ViT attention baseline.

## Experimental setup

| Setting | Both configurations |
| --- | --- |
| Dataset | Food-101 |
| Backbone | ViT-S/16, randomly initialized |
| Transformer blocks | 10 |
| Image size | 224 × 224 |
| Batch size | 32 |
| Configured training epochs | 60 |
| Dropout / drop path | 0.3 / 0.1 |
| Weight decay | 1e-4 |
| Nominal base / peak learning rate | 1e-5 / 1e-4 |

## Research status and limitations

The supplied notebooks contain implementation and training loops but no saved experimental outputs. They do not establish an improvement in classification accuracy, convergence, or computational efficiency.

The intended comparison uses matching core hyperparameters, but scheduler timing differs: per optimization step for the proposed model versus per epoch for the baseline. Both use the official Food-101 test split as a validation set and for model selection. A controlled benchmark should align learning rate schedules and include an independent final evaluation set. The proposed implementation evaluates five dense attention maps; its masking is not a demonstrated reduction in computation.

The source code is retained in its original experimental form.

## References and dataset rights

1. Bossard, L., Guillaumin, M., & Van Gool, L. (2014). *Food-101 — Mining Discriminative Components with Random Forests*. ECCV. [Dataset and citation](https://data.vision.ee.ethz.ch/cvl/datasets_extra/food-101/).
2. Dosovitskiy, A., et al. (2021). *An Image Is Worth 16×16 Words: Transformers for Image Recognition at Scale*. ICLR. [Paper](https://openreview.net/forum?id=YicbFdNTTy).
3. The model backbone is loaded from [PyTorch Image Models (timm)](https://github.com/huggingface/pytorch-image-models), which is distributed under the Apache-2.0 license. PyTorch and torchvision retain their respective third-party licenses.

Food-101 includes photographs owned by third parties. Its [dataset license notice](https://huggingface.co/datasets/ethz/food101/blob/main/README.md) describes limitations on image use beyond scientific fair use. No dataset images are embedded or distributed in these notebooks. Dataset and third-party rights remain unaffected by any license applied to original project code.
