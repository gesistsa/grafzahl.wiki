For any reason the provided `setup_grafzahl` did't work, you can always setup the miniconda environment manually. It is particular useful for the cases when you want to have CUDA support but `detect_cuda()` returns `FALSE`. If you don't need cuda but want to diagnose what went wrong, jump to [here](#Noncuda).

# Checking for CUDA

If you want to have cuda support, you must have CUDA-capable GPU(s). Make sure the proprietary Nvidia driver is functioning (if not, [see here](https://help.ubuntu.com/community/NvidiaDriversInstallation); or basically: `‪sudo ubuntu-drivers install --gpgpu` on a Ubuntu machine). 

```bash
nvidia-smi
```

Make sure that you have miniconda installed (if not, [see here](https://docs.conda.io/projects/conda/en/latest/user-guide/install/linux.html)).

```bash
conda --version
```

# Installation

Remove existing `grafzahl_condaenv_cuda` environment (if exists)

```bash
conda env remove -n grafzahl_condaenv_cuda
```

Download the yaml file from us

```bash
wget https://github.com/chainsawriot/grafzahl/blob/v0.1/inst/grafzahl_gpu.yml
```

Setup the barebone environment and activate it

```bash
conda env create -f grafzahl_gpu.yml -n grafzahl_condaenv_cuda
conda activate grafzahl_condaenv_cuda
```

Install cuda and cuda-enabled pytorch

```bash
## use the matching cuda version
conda install -n grafzahl_condaenv_cuda pytorch pytorch-cuda cudatoolkit=11.4 -c pytorch -c nvidia -y
```

At this point, you can check whether the cuda support is available or not (If it returns True you are good to go further; If it returns False, I don't know what to do).

```bash
python -c "import torch; print(torch.cuda.is_available())"
```

Further step and deactivate the conda environment

```bash
python -m pip install simpletransformers
python pip install simpletransformers==0.63.11 "transformers==4.30.2" "scipy==1.10.1"
conda deactivate
```

At this point, you can also check whether grafzahl's cuda support is working

```bash
Rscript -e "grafzahl::detect_cuda()"
```

# Noncuda

```bash
conda env remove -n grafzahl_condaenv
wget https://raw.githubusercontent.com/chainsawriot/grafzahl/v0.0/inst/grafzahl.yml
conda env create -f grafzahl.yml -n grafzahl_condaenv python=3.10
conda activate grafzahl_condaenv
## This should be FALSE; but with no errors
Rscript -e "grafzahl::detect_cuda()"
```
