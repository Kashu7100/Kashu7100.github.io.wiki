## Interactive Job
for debug and environment setup purpose

```bash
srun --time=24:00:00 --gres=gpu:A6000:1 --mem=32G --partition=debug --pty bash -i -l
```