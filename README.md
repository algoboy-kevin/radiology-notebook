# Radiology Notebook

A repository for running radiology Python scripts using Jupyter notebooks, featuring PyRadiomics for radiomics feature extraction and nnU-Net v2 for medical image segmentation.

## Features

- **PyRadiomics**: Extract radiomics features from medical images
- **nnU-Net v2**: State-of-the-art medical image segmentation
- **GPU Acceleration**: Support for Apple Silicon (MPS) and NVIDIA CUDA
- **Interactive Development**: Jupyter notebooks for exploration and experimentation

## Quick Start

### Installation

This project uses [uv](https://github.com/astral-sh/uv) for fast, reliable Python package management.

**First, install uv if you haven't already:** Follow the installation guide at [https://docs.astral.sh/uv/getting-started/installation/](https://docs.astral.sh/uv/getting-started/installation/)

```bash
# Clone the repository
git clone <your-repo-url>
cd radiology-notebook

# Install dependencies
uv sync
```

### Running Python from CLI (to test python)

Activate the virtual environment to run Python scripts directly:

```bash
source .venv/bin/activate
python main.py
```

## Environment Setup

nnU-Net requires environment variables to be set. Copy the sample environment file and configure your paths:

```bash
cp .env.sample .env
```

Edit `.env` to set the required nnU-Net directories:

```bash
nnUNet_raw="../data/nnUNet_raw"
nnUNet_preprocessed="../data/nnUNet_preprocessed"
nnUNet_results="../data/nnUNet_results"
```

**Important**: Make sure these directories exist before running nnU-Net operations.

## Project Structure

```
radiology-notebook/
├── notebook/          # Jupyter notebooks (.ipynb files)
│   ├── hello_radiomics.ipynb
│   └── nnunet.ipynb
├── data/              # Data files and nnU-Net datasets
│   ├── nnUNet_raw/
│   ├── nnUNet_preprocessed/
│   └── nnUNet_results/
├── configs/           # Configuration files
│   └── params.yaml    # PyRadiomics parameters
├── .env               # Environment variable template (please copy from sample)
└── main.py            # Entry point for CLI scripts
```

## Usage

### Creating Notebooks

Feel free to create new Jupyter notebooks under the `notebook/` folder.

### Saving Data

Store your medical images, extracted features, and model outputs in the `data/` directory. This directory is git-ignored to prevent committing large files.

### Configuration Files

Place configuration files (YAML, JSON, etc.) in the `configs/` directory for easy management and version control.

## Example Notebooks

- **hello_radiomics.ipynb**: Introduction to PyRadiomics feature extraction
- **nnunet.ipynb**: nnU-Net setup verification and examples

## Contributing

Feel free to clone and use this repository for your radiology research and projects!

## License

MIT
