## Connecting to a Compute Node

```bash
ssh -X -J babel <user>@babel-X-XX
```

## Conda

```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
```

## Interactive Job
for debug and environment setup purpose

```bash
srun --gres=gpu:A6000:1 --mem=10GB --time=5:00:00 --partition=debug --pty bash -i -l
```

```bash
alias gpu="python /opt/cluster_tools/babel_contrib/tir_tool/gpu.py"
function run {
    local _gpu=${1:-"A6000"}
    shift  # Shift the arguments so $@ only contains additional options
    echo "Executing: srun --gres=gpu:${_gpu}:1 --mem=10GB --time=5:00:00 --partition=debug --pty bash -i -l"
    srun --gres=gpu:${_gpu}:1 --mem=10GB --time=5:00:00 --partition=debug --pty bash -i -l "$@"
}
```

## Singularity

```bash
# Pull the image from docker hub
singularity pull docker://tensorflow/tensorflow:latest-gpu
# Run the image
singularity run --nv tensorflow_latest-gpu.sif
```

## Setup
### Conda

```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
```