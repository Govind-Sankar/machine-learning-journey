# Day 23: CIFAR-10 CNN Recognition

* PyTorch Plain CNN 
* PyTorch ResNet-style CNN
* Data Augmentation, Cross-Entropy Loss & Adam

**Dataset:** CIFAR-10 (`torchvision.datasets.CIFAR10`) – https://www.cs.toronto.edu/~kriz/cifar.html

## Outputs

| Model | Epochs | Final Avg Train Loss | Test Accuracy |
| --- | --- | --- | --- |
| Plain CNN | 15 | 0.8500 | 74.80% |
| ResNet CNN | 15 | 0.6147 | 80.10% |

## Images

![CIFAR-10 Sample Images](./figs/cifar10-samples.png)

![Training Loss Comparison](./figs/comparison.png)

![Confusion Matrix Comparison](./figs/cm-comparison.png)
