# Big Data Mining

This repository contains materials, code, and reports for the Big Data Mining course.

## Project Structure

- `docs/`: Course requirements, reference papers, and related documents.
- `notebooks/`: Jupyter Notebooks containing experiments (e.g., Modality Selection).
- `results/`: LaTeX report files, result tables, and figures from experiments.

## Setup & Execution

The source code is designed to be fully reproducible and runs directly on Google Colab without requiring any local environment setup or code modifications.

### Running the Experiment on Google Colab

The experiments require a GPU to run efficiently. We recommend using a **T4 GPU** on Google Colab.

1. Go to [Google Colab](https://colab.research.google.com/).
2. Click on **File > Upload notebook**.
3. Select the `notebooks/greedy_modality_selection.ipynb` file from this repository and upload it.
4. Once the notebook is open, change the runtime type to use a GPU:
   - Go to **Runtime > Change runtime type** in the top menu.
   - Under **Hardware accelerator**, select **T4 GPU**.
   - Click **Save**.
5. Run the experiment:
   - Go to **Runtime > Run all** (or press `Ctrl+F9`) to execute all cells.

The notebook already includes commands to install all required dependencies (such as `torch`, `torchvision`, `scikit-learn`, `matplotlib`, `pandas`) and download the necessary data automatically.

## Documents

- **Course Requirements**: `docs/requirements.pdf`
- **Reference Paper**: `docs/efficient_modality_selection.pdf`
