## Update CUDA Toolkit

If you are sure that your driver version matches the cuda-toolkit version you are gonna install, only install the cuda toolkit to `/usr/local`, run:

```bash
wget https://developer.download.nvidia.com/compute/cuda/11.3.0/local_installers/cuda_11.3.0_465.19.01_linux.runsudo sh 
sudo sh ./cuda_<version>.<spec>.run --toolkit --silent --override
```

`nvcc` is in the CUDA bin folder - as such check if the CUDA bin folder has been added to your $PATH.

```bash
export PATH=/usr/local/cuda-11.3/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda-11.3/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```