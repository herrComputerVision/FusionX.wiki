

[![Caution: FusionX needs confocal images taken at the middle plane of the cells, where cell boundaries are clearly distinct from the cytoplasm. Widefield and z-projected images usually fail. If your eyes can't distinguish the cell boundary, FusionX most likely can't either.](https://raw.githubusercontent.com/herrComputerVision/FusionX/main/Images/fusionX_note.png)](https://github.com/herrComputerVision/FusionX/wiki/How-to-Acquire-Your-Data-Suitable-for-FusionX)


**FusionX quantifies fusion between cells automatically, using one standard method across many systems.**


👉 See [How to Acquire Your Data Suitable for FusionX](https://github.com/herrComputerVision/FusionX/wiki/How-to-Acquire-Your-Data-Suitable-for-FusionX) for details.

- FusionX is an image analysis pipeline powered by AI.
- FusionX runs four steps automatically:
  - It detects nuclei.
  - It segments cell boundaries.
  - It assigns each nucleus to a cell.
  - It counts the nuclei in each cell, which gives the fusion index.

Use the links below to install FusionX, and run your first analysis.

## 📖 Documentation

- [How to Acquire Your Data Suitable for FusionX](https://github.com/herrComputerVision/FusionX/wiki/How-to-Acquire-Your-Data-Suitable-for-FusionX)
- [Install](https://github.com/herrComputerVision/FusionX/wiki/Install)
- [Prepare Your Data](https://github.com/herrComputerVision/FusionX/wiki/Prepare-Your-Data)
- [Tutorial](https://github.com/herrComputerVision/FusionX/wiki/Tutorial)

## 📦 Source Code

FusionX is open source and lives on PyPI: https://pypi.org/project/FusionX

To download the package files into a folder, run:

```bash
mkdir FusionX && cd FusionX
pip download FusionX
```

This command pulls FusionX and its dependencies into the current folder as `.whl`/`.tar.gz` files and installs nothing. To get only the FusionX source archive without its dependencies, run:

```bash
pip download FusionX --no-deps --no-binary :all:
```

Then unpack the source to read or edit the code:

```bash
tar -xzf FusionX-*.tar.gz
```