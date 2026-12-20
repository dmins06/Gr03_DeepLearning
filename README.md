# Deep Learning Labs – Group 03

**Coursework Repository | Group 03**

## 1. Overview & Objectives

This repository organizes practical Deep Learning laboratory assignments for **Group 03**, covering neural network design, training pipelines, hyperparameter tuning, performance evaluation, and experiment reproducibility using PyTorch.

## 2. Labs & Development Status

| Folder | Lab Topic | Status | Summary |
|---|---|---|---|
| [`Lab1/`](Lab1/README.md) | Fashion-MNIST Classification (MLP vs. CNN) | Completed | PyTorch MLP & CNN experiments (`E1`–`E4`), best test accuracy **91.15%** (`E3 – CNN`) |
| `lab2/` | Lab 2 | Planned | Directory initialized for upcoming assignment |
| `lab3/` | Lab 3 | Planned | Directory initialized for upcoming assignment |

## 3. Technology Stack

- **Language:** Python 3.12
- **Deep Learning:** PyTorch, Torchvision (CUDA + Automatic Mixed Precision with CPU fallback)
- **Data & Evaluation:** NumPy, Pandas, Scikit-learn
- **Visualization & Interactive Computing:** Matplotlib, Jupyter Notebook (`ipykernel`)

## 4. System Architecture & Workflow

Each lab follows a self-contained experimental pipeline inside its respective directory:

```text
Dataset Download & Preprocessing -> Model Architectures -> Training & Validation Loop -> Metric Curves & Evaluation -> Checkpoint Persistence
```

- **Auto-downloaded datasets** (`data/`) are excluded from Git via `.gitignore` to keep the repository lightweight.
- **Reproducible outputs** (training histories `.csv`, learning curves `.png`, confusion matrices, reports, and best `.pt` checkpoints) are stored under each lab's `outputs/` folder.

## 5. Project Directory Structure

```text
Gr03_DeepLearning/
├── Lab1/
│   ├── FashionMNIST.ipynb
│   ├── README.md
│   └── outputs/
│       └── lab1/
│           ├── E1_history.csv
│           ├── E2_history.csv
│           ├── E3_history.csv
│           ├── E4_history.csv
│           ├── experiment_results.csv
│           ├── loss_curves.png
│           ├── accuracy_curves.png
│           ├── confusion_matrix.png
│           ├── predictions.png
│           ├── best_fashionmnist_model.pt
│           └── short_report.md
├── lab2/
│   └── .gitkeep
├── lab3/
│   └── .gitkeep
├── .gitignore
├── AI_USAGE.md
├── CONTRIBUTING.md
└── README.md
```

## 6. Installation & Configuration

Clone the repository:

```bash
git clone https://github.com/dmins06/Gr03.Lab1_DeepLearning.git
cd Gr03.Lab1_DeepLearning
```

Install dependencies in a Python 3.10+ virtual or Conda environment:

```bash
python -m pip install torch torchvision numpy pandas matplotlib scikit-learn jupyter ipykernel
```

### Environment Variables

No required environment variables or secret keys are needed. Optional runtime behavior (such as `CUDA_VISIBLE_DEVICES`) uses standard PyTorch defaults, automatically selecting CUDA GPU when available and falling back to CPU otherwise.

## 7. Usage Instructions

Navigate into the target lab directory before launching Jupyter so relative `data/` and `outputs/` paths resolve within that lab folder:

```bash
cd Lab1
jupyter notebook FashionMNIST.ipynb
```

See [`Lab1/README.md`](Lab1/README.md) for detailed experiment configurations and visual results.

## 8. Verification & Testing

- Execute all cells in `Lab1/FashionMNIST.ipynb` sequentially (`Restart & Run All`).
- Verify that `Lab1/outputs/lab1/` generates `experiment_results.csv`, training curves, `confusion_matrix.png`, `predictions.png`, and `best_fashionmnist_model.pt`, and that the checkpoint reload assertion in the final evaluation cells completes without error.

## 9. Contributing

Team members working on `lab2/`, `lab3/`, or repository improvements should follow our branch-and-PR workflow, lab directory conventions, and notebook reproducibility checklist:

- Create a dedicated branch from `main` (e.g., `feat/lab2-<topic>`), use **Conventional Commits**, and open a **Pull Request** for teammate review.
- Keep raw datasets excluded (`data/`) and verify notebooks with **Restart & Run All** before committing.
- Update the lab's `README.md`, root status table, and [`AI_USAGE.md`](AI_USAGE.md) prior to opening a PR.

Read the full step-by-step guide in [`CONTRIBUTING.md`](CONTRIBUTING.md).

## 10. Team Members

- **Group 03** – Deep Learning Coursework (`dmins06` and team members; detailed member roster pending).

## 11. Known Limitations

- **Lab 1:** Experiments are evaluated with a single fixed random seed (`42`) and without data augmentation or learning-rate scheduling.
- **Upcoming Labs:** `lab2/` and `lab3/` are currently placeholder directories awaiting future lab implementations.

## 12. License

For academic and educational coursework use only (no formal open-source license specified).
