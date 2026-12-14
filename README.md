# Galaxy10 final report

[galaxy10_final_report.ipynb](galaxy10_final_report.ipynb) compares a five-stage reference CNN and two 34-layer variants on Galaxy10 DECaLS. The report uses seeds 42, 43 and 44 on the same coordinate-grouped split. Each selected checkpoint is evaluated on the original view and with eight-view D4 probability averaging.

## 1. Clone the repository

Install Git and 64-bit CPython 3.12. Run these commands in PowerShell on Windows or a terminal on Linux or macOS. Keep the repository root as your working directory for the remaining steps.

```sh
git clone https://github.com/dodoyu0516/Galaxy10_Final_Report.git
cd Galaxy10_Final_Report
```

The repository supplies the notebook, `final_report_checkpoints/split_indices.npz`, `report_scores.json` in the same folder, and nine run directories with `best.pt` and `history.csv`. The dataset is a separate download of about 2.7 GB. For CUDA evaluation or training, leave room for an additional 3.25 GiB image cache and the larger PyTorch installation.

## 2. Create the Python environment

### Windows PowerShell

Use the virtual environment's Python directly. If your Python installation has no `py` launcher, replace `py -3.12` with `python` after confirming that `python --version` reports 3.12.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install numpy==1.26.4 h5py==3.11.0 pandas==2.2.2 matplotlib==3.9.1.post1 jupyterlab==4.0.11 ipykernel==6.28.0
```

Choose one PyTorch build. The CPU build runs the entire notebook and displays the archived evaluation. For an NVIDIA GPU with a CUDA 12.6-compatible driver, use the CUDA build to recompute predictions or train.

```powershell
# CPU
.\.venv\Scripts\python.exe -m pip install torch==2.8.0 --index-url https://download.pytorch.org/whl/cpu

# NVIDIA CUDA 12.6
.\.venv\Scripts\python.exe -m pip install torch==2.8.0 --index-url https://download.pytorch.org/whl/cu126
```

### Linux and macOS

```sh
python3.12 -m venv .venv
./.venv/bin/python -m pip install --upgrade pip
./.venv/bin/python -m pip install numpy==1.26.4 h5py==3.11.0 pandas==2.2.2 matplotlib==3.9.1 jupyterlab==4.0.11 ipykernel==6.28.0
```

Choose one build below. Use `uname -m` on macOS to check for `arm64` (Apple Silicon) or `x86_64` (Intel). Both macOS builds use the archived evaluation in this notebook.

```sh
# Linux CPU
./.venv/bin/python -m pip install torch==2.8.0 --index-url https://download.pytorch.org/whl/cpu

# Linux with NVIDIA CUDA 12.6
./.venv/bin/python -m pip install torch==2.8.0 --index-url https://download.pytorch.org/whl/cu126

# Apple Silicon macOS, using arm64 Python
./.venv/bin/python -m pip install torch==2.8.0

# Intel macOS, using x86_64 Python
./.venv/bin/python -m pip install torch==2.2.2
```

The original CUDA runs used Python 3.12.3 and PyTorch 2.8.0 with CUDA 12.6. For other NVIDIA configurations, choose a wheel compatible with your driver and GPU. [PyTorch 2.8 installation commands](https://pytorch.org/get-started/previous-versions/#v280) · [Intel macOS wheels](https://pypi.org/project/torch/2.2.2/#files)

## 3. Download and check the dataset

Download `Galaxy10_DECals.h5` (the release with all 17,736 rows) into `data/`. The fixed split refers to row numbers in this exact file. You can also download the file in a browser and place it at `data/Galaxy10_DECals.h5`. [Galaxy10 DECaLS on Zenodo](https://zenodo.org/records/10845026)

Windows PowerShell

```powershell
New-Item -ItemType Directory -Force data | Out-Null
curl.exe --fail --location --retry 3 --output data/Galaxy10_DECals.h5 'https://zenodo.org/records/10845026/files/Galaxy10_DECals.h5?download=1'
Get-FileHash -Algorithm SHA256 data/Galaxy10_DECals.h5 | Select-Object -ExpandProperty Hash
```

Linux or macOS

```sh
mkdir -p data
curl --fail --location --retry 3 --output data/Galaxy10_DECals.h5 'https://zenodo.org/records/10845026/files/Galaxy10_DECals.h5?download=1'
./.venv/bin/python -c "import hashlib; f = open('data/Galaxy10_DECals.h5', 'rb'); print(hashlib.file_digest(f, 'sha256').hexdigest()); f.close()"
```

Compare the printed SHA-256 to the value below. If it differs, download the file again before running the notebook.

```text
19aefc477c41bb7f77ff07599a6b82a038dc042f889a111b0d4d98bb755c1571
```

If Zenodo is slow, the University of Toronto copy has the same SHA-256. On Linux or macOS, the following command can resume a partial download. [astroNN dataset documentation](https://astronn.readthedocs.io/en/stable/galaxy10.html#download-galaxy10-decals)

```sh
mkdir -p data
curl --fail --location --retry 3 --continue-at - --output data/Galaxy10_DECals.h5 'https://www.astro.utoronto.ca/~hleung/shared/Galaxy10/Galaxy10_DECals.h5'
```

On Linux with `aria2c` installed, you can also download or resume the same file using multiple connections. Run the SHA-256 check above after either command completes.

```sh
mkdir -p data
aria2c --continue=true --max-connection-per-server=8 --split=8 --dir=data --out=Galaxy10_DECals.h5 'https://www.astro.utoronto.ca/~hleung/shared/Galaxy10/Galaxy10_DECals.h5'
```

## 4. Select the kernel and run all cells

Register the virtual environment as a kernel and launch JupyterLab from the repository root.

Windows PowerShell

```powershell
.\.venv\Scripts\python.exe -m ipykernel install --sys-prefix --name galaxy10-final-report --display-name 'Python (Galaxy10 Final Report)'
.\.venv\Scripts\python.exe -m jupyterlab
```

Linux or macOS

```sh
./.venv/bin/python -m ipykernel install --sys-prefix --name galaxy10-final-report --display-name 'Python (Galaxy10 Final Report)'
./.venv/bin/python -m jupyterlab
```

1. Open `galaxy10_final_report.ipynb` in JupyterLab. Choose **Kernel → Change Kernel → Python (Galaxy10 Final Report)**, then **Kernel → Restart Kernel and Run All Cells**.
2. In VS Code, open the repository folder, install the Python and Jupyter extensions, and open the notebook. Use **Select Kernel → Python Environments** to pick `.venv\Scripts\python.exe` on Windows or `.venv/bin/python` on Linux and macOS. Click **Run All**.
3. Verify that the dataset summary shows 17,736 images, with 12,422 train, 2,658 validation and 2,656 test images. The expected three-seed mean D4 test accuracies are **83.43%** for the baseline, **84.73%** for 34 layers without shortcuts and **85.66%** for 34 layers with shortcuts. In a fresh clone, the final plot also exports `training_loss_d4_accuracy_34.pdf` in the repository root.

The default configuration loads all nine checkpoints and their histories. With CUDA, it builds or reuses `data/cache/`, recomputes the validation and test predictions, and checks all 36 confusion matrices against `report_scores.json`. On CPU or macOS, it loads the weights on CPU and builds the result tables from those archived confusion matrices. For the archived results on a CUDA machine, set `VERIFY_ARCHIVED_ON_CUDA = False` in the cell defining `train_one`, then rerun. This also lets you complete the notebook if another CUDA environment produces slightly different predictions.

If a CUDA installation appears to use the archived results, check `import torch; print(torch.__version__, torch.version.cuda, torch.cuda.is_available())` in a notebook cell. CUDA evaluation and training expect `True` as the last value. For a dataset path error, verify `data/Galaxy10_DECals.h5` and check that `Path.cwd()` points to the repository root.

## 5. Train from scratch with the original settings

On a CUDA machine, change the assignments at the bottom of the cell defining `train_one` and run all cells in a fresh kernel.

```python
RUN_ROOT = Path("retrained")
TRAIN_FROM_SCRATCH = True
VERIFY_ARCHIVED_ON_CUDA = True
```

`RUN_ROOT` must be a new directory. The notebook randomly initializes each model after setting seed 42, 43 or 44, trains all nine model/seed pairs for 150 epochs and writes their own `best.pt` and `history.csv` files to `retrained/<model>_<seed>/`. Evaluation uses those new weights and derives the metrics from new predictions. The original `split_indices.npz` is still required to reproduce the experiment split. Expect a long GPU run. The cell prints progress every five epochs. To evaluate those runs again, keep `RUN_ROOT` and set `TRAIN_FROM_SCRATCH = False`. If training stops partway through, choose a new output directory for a fresh start.

The notebook follows the checkpoint-generation protocol with 128 × 128 full-field inputs, batches of 128, random rotation, flip, zoom and shear, and mixed-precision AdamW (initial learning rate `0.001`, weight decay `0.01`, cosine decay to `0.00001`). Checkpoint selection maximizes single-view validation accuracy, then minimizes validation NLL to break ties. The 34-layer models log D4 validation accuracy and NLL every epoch for seeds 43 and 44. The notebook then computes single-view and D4 metrics on the selected weights for validation and test.

The training code and original checkpoint-generation scripts use the same model initialization, data order, training and selection protocol. Exact weights or scores from a fresh run can vary with CUDA kernels, GPU hardware and library versions. Use the packaged checkpoints and archived evaluation for the published numbers. [PyTorch reproducibility notes](https://docs.pytorch.org/docs/stable/notes/randomness.html)
