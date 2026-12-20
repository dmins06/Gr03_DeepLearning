# Contributing Guide – Group 03 Deep Learning

This guide explains how Group 03 team members should set up their local environment, organize lab assignments, work with Jupyter Notebooks, and submit changes via Pull Requests.

---

## 1. Local Setup

1. **Clone the repository** (first time only):

   ```bash
   git clone https://github.com/dmins06/Gr03.Lab1_DeepLearning.git
   cd Gr03.Lab1_DeepLearning
   ```

2. **Create and activate a Python 3.10+ virtual or Conda environment**, then install dependencies:

   ```bash
   python -m pip install torch torchvision numpy pandas matplotlib scikit-learn jupyter ipykernel
   ```

3. **Always run Jupyter from inside the target lab folder** so relative `./data` and `./outputs` paths stay inside that lab directory:

   ```bash
   cd lab2
   jupyter notebook
   ```

---

## 2. Lab Directory Standard

Use [`Lab1/`](Lab1/README.md) as the reference layout when building `lab2/`, `lab3/`, or new labs:

```text
lab<N>/
├── <NotebookName>.ipynb          # Main experiment notebook(s)
├── README.md                     # Lab-specific report, configuration, and plots
├── data/                         # Auto-downloaded dataset (IGNORED by Git)
└── outputs/
    └── lab<N>/
        ├── *_history.csv         # Per-epoch training/validation metrics
        ├── experiment_results.csv# Summary comparison table across runs
        ├── *.png                 # Learning curves, confusion matrix, predictions
        ├── best_*_model.pt       # Best model checkpoint (if lightweight)
        └── short_report.md       # Brief takeaway / experiment summary
```

### File Rules

- **Never commit raw datasets (`data/`):** `.gitignore` already excludes `data/` at any depth. If a lab downloads files into a differently named folder (e.g., `datasets/` or `raw/`), add it to `.gitignore` before staging.
- **Large model weights:** Only commit lightweight checkpoints (a few MBs, such as `Lab1`'s ~420 KB `.pt` file). Do **not** commit checkpoints larger than **50 MB** directly to Git (GitHub warns at 50 MB and blocks files > 100 MB); use external storage links in the lab `README.md` if weights are large.
- **Placeholder files:** Remove `.gitkeep` inside `lab2/` or `lab3/` once real lab files are added to that directory.

---

## 3. Jupyter Notebook Guidelines

- **Reproducibility:** Fix random seeds (`seed = 42` across `random`, `numpy`, and `torch`) at the top of every notebook.
- **Hardware compatibility:** Always auto-detect CUDA with a CPU fallback so every teammate can execute the notebook regardless of GPU availability:
  ```python
  device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
  ```
- **Clean execution before committing:** Run **Kernel → Restart & Run All** from top to bottom and verify that every cell executes sequentially without errors before opening a Pull Request.
- **Avoid notebook merge conflicts:** `.ipynb` files are JSON documents and are difficult to merge when edited concurrently. Coordinate task splits in advance (e.g., separate branches/files per model experiment, or sequential handoffs on a shared notebook).

---

## 4. Git Branching & Pull Request Workflow

Do **not** push feature work directly to `main`. Follow this workflow for every task:

### Step 1: Sync `main` and create a branch

```bash
git checkout main
git pull origin main
git checkout -b feat/lab2-baseline-cnn
```

**Branch naming convention:** `<type>/lab<N>-<short-description>`
- `feat/lab2-resnet-experiments` – new lab notebooks, models, or experiments
- `fix/lab2-dataloader-bug` – bug fixes in code or notebooks
- `docs/lab2-readme-results` – documentation or report updates
- `chore/repo-gitignore` – tooling or repository maintenance

### Step 2: Inspect changes and commit atomically

Check `git status` before staging to ensure no temporary files, checkpoints caches, or raw datasets are included:

```bash
git status
git add lab2/ README.md AI_USAGE.md
```

Use **Conventional Commits** (`<type>(<scope>): <imperative summary>`):

```bash
git commit -m "feat(lab2): implement baseline model and evaluation pipeline"
```

Common types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`.

### Step 3: Push your branch and open a Pull Request

```bash
git push -u origin feat/lab2-baseline-cnn
```

1. Open a **Pull Request (PR)** targeting `main` on GitHub.
2. Briefly summarize what experiments/changes were added and attach key validation/test metrics.
3. Request review from at least one teammate before merging into `main`.

---

## 5. Pre-PR Checklist

Before submitting your Pull Request, verify all items below:

- [ ] Notebook runs cleanly end-to-end via **Restart & Run All** with no missing imports or broken paths.
- [ ] `git status` confirms no raw dataset files (`data/`), secrets/API keys, or oversized binaries (> 50 MB) are staged.
- [ ] Lab-specific `README.md` (e.g., `lab2/README.md`) documents objectives, dataset, configurations, metrics, plots, and run commands.
- [ ] Root [`README.md`](README.md) status table is updated (e.g., `Planned` → `In Progress` or `Completed`).
- [ ] Any AI assistance used during coding, debugging, or writing is transparently logged in [`AI_USAGE.md`](AI_USAGE.md).
