# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a radiology/medical imaging notebook repository focused on:
- **PyRadiomics**: Extracting radiomics features from medical images
- **nnU-Net v2**: Medical image segmentation with deep learning
- **Interactive Development**: Jupyter notebooks for exploration and experimentation

## Package Management

This project uses **uv** (not pip) for dependency management.

### Common Commands

```bash
# Install/sync dependencies
uv sync

# Run Python scripts
uv run python main.py

# Run Jupyter notebook server
uv run jupyter notebook

# Add a new dependency
uv add <package-name>

# Add a development dependency
uv add --dev <package-name>

# Run linting
uv run ruff check .

# Auto-fix linting issues
uv run ruff check --fix .
```

## Environment Setup

### Required Environment Variables

nnU-Net requires three environment variables set in `.env`:

```bash
nnUNet_raw="../data/nnUNet_raw"
nnUNet_preprocessed="../data/nnUNet_preprocessed"
nnUNet_results="../data/nnUNet_results"
```

Copy `.env.sample` to `.env` and adjust paths as needed. These directories must exist before running nnU-Net operations.

### Verify Setup

Run the nnU-Net setup check in `notebook/nnunet.ipynb` to verify:
- Hardware support (Apple Silicon MPS, NVIDIA CUDA, or CPU)
- Environment variables are set correctly
- Required directories exist
- nnunetv2 imports successfully

## Project Structure

```
├── configs/
│   └── params.yaml         # PyRadiomics feature extraction configuration
├── data/
│   ├── nnUNet_raw/        # Raw nnU-Net datasets (create if missing)
│   ├── nnUNet_preprocessed/ # Preprocessed data (create if missing)
│   ├── nnUNet_results/    # Training results (create if missing)
│   └── logs/              # PyRadiomics log files
├── notebook/
│   ├── hello_radiomics.ipynb  # PyRadiomics tutorial
│   └── nnunet.ipynb          # nnU-Net setup and examples
└── main.py                # Entry point (currently placeholder)
```

## PyRadiomics Configuration

Feature extraction is configured in `configs/params.yaml` (note: case-sensitive filename, may be referenced as `Params.yaml` in notebooks). This file controls:
- Preprocessing settings (binWidth, interpolator, resampling)
- Image types (Original, filters like Wavelet, LoG)
- Feature classes (shape, firstorder, glcm, glrlm, glszm, gldm)

When modifying extraction parameters, edit this YAML file rather than hardcoding settings in notebooks.

## Hardware Acceleration

This project supports GPU acceleration:
- **Apple Silicon**: Automatically uses MPS (Metal Performance Shaders) backend
- **NVIDIA GPU**: Automatically uses CUDA if available
- **CPU**: Fallback option (significantly slower for nnU-Net)

PyTorch will automatically select the best available device. Check hardware status in the nnunet.ipynb setup cell.

## Development Workflow

1. Start with notebooks in `notebook/` for interactive exploration
2. Use PyRadiomics for feature extraction from medical images (hello_radiomics.ipynb)
3. Use nnU-Net for medical image segmentation tasks (nnunet.ipynb)
4. Keep extracted features and model results in `data/` directory (git-ignored)
5. Log radiomics operations to `data/logs/` for debugging

## Dependencies

Key packages:
- `nnunetv2>=2.6.4` - Medical image segmentation framework
- `pyradiomics` - Radiomics feature extraction (from git source)
- `torch>=2.10.0` - Deep learning framework
- `hiddenlayer` - Neural network visualization (from git source)
- `ipykernel>=7.2.0` - Jupyter notebook support
- `ruff` - Python linter (dev dependency)
