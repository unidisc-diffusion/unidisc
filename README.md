<div align="center">
<br>
<img src="docs/images/banner.webp" width="1000">
<h3>Unified Multimodal Discrete Diffusion</h3>
<br>

</div>

## Getting Started

To install the dependencies, run:
```bash
git submodule update --init --recursive
uv sync --no-group dev
uv sync
```

For a more detailed installation guide, please refer to [INSTALL.md](docs/INSTALL.md).

## Data

See [DATA.md](docs/DATA.md) for details on how to download and preprocess the datasets. We provide processing scripts and instructions for all of the used datasets.

## Training

See [TRAIN.md](docs/TRAIN.md) for training commands.

## Evaluation

See [EVAL.md](docs/EVAL.md) for details.

## Credits

This repository is built on top of the following repositories:

- [MDLM](https://github.com/kuleshov-group/mdlm)
- [Lumina-T2X](https://github.com/Alpha-VLLM/Lumina-T2X)
