# FusionX Wiki

**Automated, standardized quantification of cell-to-cell fusion across diverse systems.**

FusionX is an AI-powered image-analysis pipeline that detects nuclei, segments cell boundaries, assigns nuclei to cells, and reports the distribution of nuclei per cell — the basis of the fusion index. It is designed to replace slow, subjective manual scoring of fusion assays (viral fusogen–induced syncytia, myoblast fusion, and similar systems) with a fast, reproducible, automated workflow.

This wiki is the entry point. Use the navigation below to install FusionX, run your first analysis, prepare your images, and interpret the results.

## 📖 Documentation

- **[How to Acquire Your Data Suitable for FusionX](Acquiring-Data)**
- **[Prepare Your Data](Preparing-Data)**
- **[Install](Installation)**
- **[Quick Start](Quick-Start)**
- **[Outputs Explained](Outputs-Explained)**

## 📦 Source Code

FusionX is open source and published on PyPI: https://pypi.org/project/FusionX

To download the package files into a folder on your machine:

```bash
mkdir FusionX && cd FusionX
pip download FusionX
```

This pulls FusionX and its dependencies into the current folder as `.whl`/`.tar.gz` files without installing them. To get just the FusionX source archive (no dependencies):

```bash
pip download FusionX --no-deps --no-binary :all:
```

Then unpack the source to inspect or edit the code:

```bash
tar -xzf FusionX-*.tar.gz
```