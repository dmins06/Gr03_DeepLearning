# Lab 1 – FashionMNIST Classification with PyTorch

**Deep Learning | Group 03**

## 1. Overview

This lab implements and evaluates Multilayer Perceptron (MLP) and Convolutional Neural Network (CNN) models for classifying fashion images using PyTorch.

**Objectives:**
- Build and train neural networks from scratch.
- Compare model architectures and hyperparameters.
- Evaluate classification performance using Loss and Accuracy.
- Visualize predictions and save the best-performing model.

## 2. Dataset

**Fashion-MNIST** contains 70,000 grayscale images (28 × 28 pixels) across 10 clothing categories.

| Dataset | Images |
|---|---:|
| Training | 54,000 |
| Validation | 6,000 |
| Testing | 10,000 |

**Preprocessing:** Tensor conversion and normalization to [-1, 1].

Source: [Fashion-MNIST – Zalando Research](https://github.com/zalandoresearch/fashion-mnist)

## 3. Technologies

- Python 3.12
- PyTorch & Torchvision
- NumPy & Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

Training supports CUDA GPU with automatic mixed precision (AMP) and CPU fallback.

## 4. Methodology

**Models:**
- **MLP:** Flatten → Linear(128) → ReLU → Linear(64) → ReLU → Output(10).
- **CNN:** Two convolutional blocks with ReLU and MaxPooling, followed by fully connected classification layers.

**Training configuration:**
- Optimizer: Adam
- Loss function: CrossEntropyLoss
- Epochs: 10
- Random seed: 42

### Experiments

| ID | Model | Learning Rate | Batch Size |
|---|---|---|---|
| E1 | MLP | 0.001 | 64 |
| E2 | MLP | 0.01 | 64 |
| E3 | CNN | 0.001 | 64 |
| E4 | CNN | 0.001 | 128 |

The best model is selected using validation accuracy, with validation loss as the tie-breaker.

## 5. Experimental Results

Results recorded from the committed notebook (CPU execution):

| Experiment | Best Validation Accuracy |
|---|---:|
| E1 – MLP | 88.73% |
| E2 – MLP | 86.32% |
| **E3 – CNN** | **91.68%** |
| E4 – CNN | 90.98% |

**Best Model: E3 – CNN**

- Validation Accuracy: **91.68%**
- Test Accuracy: **91.15%**
- Test Loss: **0.2548**

CNN outperformed MLP under the tested configurations. The most frequent confusion was between Shirt and T-shirt/top.

### Training Performance

![Loss Curves](outputs/lab1/loss_curves.png)

![Accuracy Curves](outputs/lab1/accuracy_curves.png)

### Classification Results

![Confusion Matrix](outputs/lab1/confusion_matrix.png)

![Predictions](outputs/lab1/predictions.png)

## 6. Installation & Usage

Clone the repository:

```bash
git clone https://github.com/dmins06/Gr03.Lab1_DeepLearning.git
cd Gr03.Lab1_DeepLearning
```

Install dependencies in an appropriate Python environment:

```bash
python -m pip install torch torchvision numpy pandas matplotlib scikit-learn jupyter ipykernel
```

Launch Jupyter Notebook from the `Lab1` directory:

```bash
cd Lab1
jupyter notebook FashionMNIST.ipynb
```

Select a compatible Python kernel and run all cells sequentially.

The dataset downloads automatically on first execution. Training uses CUDA if available; otherwise, it runs on CPU.

## 7. Directory Structure

```text
Lab1/
├── FashionMNIST.ipynb
├── outputs/
│   └── lab1/
│       ├── E1_history.csv
│       ├── E2_history.csv
│       ├── E3_history.csv
│       ├── E4_history.csv
│       ├── experiment_results.csv
│       ├── loss_curves.png
│       ├── accuracy_curves.png
│       ├── confusion_matrix.png
│       ├── predictions.png
│       ├── best_fashionmnist_model.pt
│       └── short_report.md
└── README.md
```

## 8. Conclusion

This lab demonstrates the complete image classification workflow, including preprocessing, model training, hyperparameter comparison, validation, testing, visualization, and model persistence.

The CNN achieved the highest test accuracy of **91.15%**.

## References

- [Fashion-MNIST Dataset](https://github.com/zalandoresearch/fashion-mnist)
- [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)
- [Torchvision Datasets](https://docs.pytorch.org/vision/stable/datasets.html)
