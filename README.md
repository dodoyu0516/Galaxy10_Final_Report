# Galaxy10 final report

Open this folder in VS Code, open `59_galaxy10_final_report.ipynb`, and select the local interpreter `.venv\Scripts\python.exe` as the notebook kernel. Run All recomputes the tables and figures from the included Galaxy10 DECaLS data and eight checkpoints. The saved notebook also contains the executed outputs.

## Local environment

The local virtual environment uses Python 3.12.3 and inherits the installed Anaconda packages on this Windows computer, including PyTorch 2.8.0 with CUDA 12.6 and torchvision 0.23.0. The registered environment-local kernel is named **Galaxy10 Final Report**. Moving the project to another computer requires creating a compatible environment there.

## Files

- `data/Galaxy10_DECals.h5` contains the source images and labels. The loader creates the image cache inside `data/cache/`.
- `final_report_checkpoints/` contains the eight model state dictionaries and the shared train, validation and test split.
- The notebook contains the data loading, model definitions, training and inference code. With all checkpoints present, Run All performs inference only.
