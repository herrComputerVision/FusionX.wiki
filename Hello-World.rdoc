<b>FusionX quantifies fusion between cells automatically, using one standard method across many systems.</b>

* FusionX is an image analysis pipeline powered by AI.
* FusionX runs four steps automatically:
  * It detects nuclei.
  * It segments cell boundaries.
  * It assigns each nucleus to a cell.
  * It counts the nuclei in each cell, which gives the fusion index.


Use the links below to install FusionX, and run your first analysis.

== 📖 Documentation

* {Install}[https://github.com/herrComputerVision/FusionX/wiki/Install]
* {How to Acquire Your Data Suitable for FusionX}[https://github.com/herrComputerVision/FusionX/wiki/Acquiring-Data]
* {Prepare Your Data}[https://github.com/herrComputerVision/FusionX/wiki/Prepare-Your-Data]
* {Tutorial}[https://github.com/herrComputerVision/FusionX/wiki/Tutorial]

== 📦 Source Code

FusionX is open source and lives on PyPI: https://pypi.org/project/FusionX

To download the package files into a folder, run:

  mkdir FusionX && cd FusionX
  pip download FusionX

This command pulls FusionX and its dependencies into the current folder as <tt>.whl</tt>/<tt>.tar.gz</tt> files and installs nothing. To get only the FusionX source archive without its dependencies, run:

  pip download FusionX --no-deps --no-binary :all:

Then unpack the source to read or edit the code:

  tar -xzf FusionX-*.tar.gz