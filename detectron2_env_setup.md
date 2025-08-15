# Full Setup Guide: WSL Ubuntu + CUDA 12.9 + Conda Detectron2 Environment

## 0) Windows setup (one‑time)

### 1. Update NVIDIA GPU driver (Windows)
- Install the latest Game Ready/Studio driver from NVIDIA.
- Reboot if it asks to.

### 2. Install WSL + Ubuntu
```powershell
wsl --install -d Ubuntu
```
- Create your Linux username/password.


---

## 1) First boot inside Ubuntu
```bash
sudo apt-get update && sudo apt-get -y upgrade
nvidia-smi  # check GPU visibility
```

---

## 2) Install CUDA 12.9 in WSL
```bash
wget https://developer.download.nvidia.com/compute/cuda/repos/wsl-ubuntu/x86_64/cuda-wsl-ubuntu.pin
sudo mv cuda-wsl-ubuntu.pin /etc/apt/preferences.d/cuda-repository-pin-600

wget https://developer.download.nvidia.com/compute/cuda/12.9.0/local_installers/cuda-repo-wsl-ubuntu-12-9-local_12.9.0-1_amd64.deb
sudo dpkg -i cuda-repo-wsl-ubuntu-12-9-local_12.9.0-1_amd64.deb
sudo cp /var/cuda-repo-wsl-ubuntu-12-9-local/cuda-*-keyring.gpg /usr/share/keyrings/
sudo dpkg -i cuda-repo-wsl-ubuntu-12-9-local_12.9.0-1_amd64.deb

sudo apt-get update
sudo apt-get -y install cuda-toolkit-12-9
```

Add CUDA to `PATH`:
```bash
echo 'export PATH=/usr/local/cuda/bin:$PATH' >> ~/.bashrc
echo 'export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc
source ~/.bashrc
nvcc --version
```

---

## 3) Install Conda (Miniconda)
```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O miniconda.sh
bash miniconda.sh
source ~/.bashrc
conda --version
```

---

## 4) Create Detectron2 environment
```bash
conda create -n detectron2 python=3.10 -y
conda activate detectron2

# PyTorch + CUDA 12.9
pip install --index-url https://download.pytorch.org/whl/cu129 torch torchvision

# Detectron2
pip install --no-build-isolation 'git+https://github.com/facebookresearch/detectron2.git'

# Extras
pip install opencv-python transformers pycocotools matplotlib tqdm jupyterlab
```

---

## Troubleshooting
- **No `nvidia-smi`**: Update Windows NVIDIA driver.
- **No `nvcc`**: Add `/usr/local/cuda/bin` to `PATH`.
- **Conda TOS error**: Accept TOS or use `-c conda-forge`.
- **Detectron2 build slow**: Use `--no-build-isolation`.
