# Installation Guide

This guide will walk you through installing FusionX on your system.

## Prerequisites

Before installing FusionX, ensure you have:
- A computer running Windows, Linux, or MacOS
- Internet connection for downloading packages
- Administrator/sudo privileges for software installation
- At least 5GB of free disk space

## Step 1: Install Miniconda

Miniconda is a lightweight package manager that helps manage Python environments.

### Skip This Step If:
- You already have Miniconda or Anaconda installed
- You prefer to use another environment manager (like venv or virtualenv)

### Download Miniconda

Visit the official Anaconda download page:  
**https://www.anaconda.com/download**

Choose the installer for your operating system and follow the installation wizard.

### Initialize Conda

**For Windows:**
1. After installation completes, search for "Anaconda Prompt" in the Windows search bar
2. Open Anaconda Prompt
3. You're ready to proceed to Step 2

**For Linux and MacOS:**
1. Open your terminal
2. Run the following command:
   ```
   conda init
   ```
3. Close and reopen your terminal for changes to take effect

## Step 2: Create a Python Environment

Creating a dedicated environment for FusionX helps avoid conflicts with other Python packages.

### Create the Environment

Open your terminal (or Anaconda Prompt on Windows) and run:

```
conda create -n fusionx python=3.10
```

**What this does:**
- Creates a new environment named "fusionx"
- Installs Python version 3.10

### Confirm Installation

When prompted "Proceed ([y]/n)?", type `y` and press Enter.

Wait for the environment creation to complete. This may take a few minutes.

## Step 3: Activate the Environment

Before installing FusionX, you need to activate the environment you just created.

Run the following command:

```
conda activate fusionx
```

**Note:** Your terminal prompt should now show `(fusionx)` at the beginning, indicating the environment is active.

## Step 4: Install FusionX

Now you're ready to install FusionX and all its dependencies.

Run the following command:

```
pip install FusionX
```

**What happens during installation:**
- FusionX package is downloaded and installed
- All required dependencies are automatically installed (this may take 5-10 minutes)
- You'll see progress bars showing the download and installation process

### First-Time Model Download

**Important:** When you run FusionX for the first time, it will automatically download the CellX model to your computer.

- The model is saved to a folder called `.CellX` in your home directory
- This is a one-time download (approximately 2.4 GB)
- Ensure you have a stable internet connection for this initial download
- Subsequent runs will use the cached model

## Verify Installation

To verify that FusionX is installed correctly, run:

```
python -c "import fusionx; print('FusionX installed successfully!')"
```

If you see "FusionX installed successfully!" then the installation is complete.

## Alternative Installation Methods

### Install from Source Code

If you want to install FusionX from the source code (for development or to use the latest version):

1. Clone the repository:
   ```
   git clone https://github.com/yourusername/fusionx.git
   cd fusionx
   ```

2. Create and activate environment:
   ```
   conda create -n fusionx python=3.10
   conda activate fusionx
   ```

3. Install in editable mode:
   ```
   pip install -e .
   ```

### Using Other Environment Managers

If you prefer not to use Conda, you can use Python's built-in venv:

```
python3.10 -m venv fusionx_env
source fusionx_env/bin/activate  # On Windows: fusionx_env\Scripts\activate
pip install FusionX
```

## Updating FusionX

To update to the latest version of FusionX:

```
conda activate fusionx
pip install --upgrade FusionX
```

## Uninstalling FusionX

To remove FusionX:

```
conda activate fusionx
pip uninstall FusionX
```

To completely remove the environment:

```
conda deactivate
conda remove -n fusionx --all
```

## Next Steps

Now that FusionX is installed, proceed to:
- **[Quick Start Guide](Quick-Start)** - Run your first analysis
- **[Tutorial](Tutorial)** - Detailed walkthrough with examples
- **[Image Preparation](Image-Preparation)** - Prepare your images for analysis

## Troubleshooting Installation

If you encounter issues during installation, see the [Troubleshooting](Troubleshooting) page or check the [FAQ](FAQ).