# Installation Guide

This guide provides detailed instructions for installing and setting up the AVrC Toolkit, a Python package for downloading and filtering sequences from the Aggregated Gut Viral Catalogue (AVrC).

## System Requirements

- **Operating System**: Linux, macOS
- **Python**: Version 3.9 or higher
- **Disk Space**:
  - Complete dataset: ~10GB
  - High-quality subset: ~5GB
  - Phage subset: ~3GB
- **Memory**: 4-8GB recommended for filtering operations
- **Dependencies**: seqkit (for sequence manipulation)

## Installation Options

### Option 1: Using Conda (Recommended)

Using Conda allows for a clean, isolated environment with all dependencies properly managed.

```bash
# Create and activate a new conda environment
conda create -n avrc python=3.9
conda activate avrc

# Install seqkit
conda install -c bioconda seqkit

# Install AVrC toolkit
pip install git+https://github.com/aponsero/AVrC_toolkit.git
```

### Option 2: Using pip

If you prefer not to use Conda, you can install directly with pip:

```bash
# Install seqkit first
# On Linux/macOS:
curl -fsSL https://github.com/shenwei356/seqkit/releases/download/v2.3.1/seqkit_linux_amd64.tar.gz | tar -xz
sudo mv seqkit /usr/local/bin/

# Install AVrC toolkit
pip install git+https://github.com/aponsero/AVrC_toolkit.git
```

## Verifying Installation

After installation, you can verify that the toolkit is properly installed by running:

```bash
avrc --version
```

You should see the version number of the installed toolkit.

## First Steps

Once installed, you can test the toolkit with a basic command:

```bash
# List available dataset subsets
avrc download --list
```

This should display information about the available dataset subsets that can be downloaded.

## Troubleshooting Common Installation Issues

### Missing Dependencies

If you encounter an error about missing dependencies:

```bash
# Make sure your conda environment is activated
conda activate avrc

# Update pip
pip install --upgrade pip

# Reinstall with all dependencies
pip install --force-reinstall git+https://github.com/aponsero/AVrC_toolkit.git
```

### Permissions Issues

If you encounter permissions errors when installing:

```bash
# Use the --user flag with pip
pip install --user git+https://github.com/aponsero/AVrC_toolkit.git
```

### Command Not Found

If the `avrc` command is not found after installation:

```bash
# Check if the installation directory is in your PATH
python -c "import site; print(site.USER_BASE + '/bin')"

# Add the output directory to your PATH if needed
# For bash:
echo 'export PATH="$PATH:$(python -c "import site; print(site.USER_BASE + \"/bin\")")"' >> ~/.bashrc
source ~/.bashrc
```

## Next Steps

After successful installation, you can proceed to:

- [Download the database or subsets](Command-Reference#download)
- [Filter sequences based on various criteria](Command-Reference#filter)
- [Explore basic tutorials and examples](Tutorials)

For more detailed information about specific commands and their options, please refer to the [Command Reference](Command-Reference) page.