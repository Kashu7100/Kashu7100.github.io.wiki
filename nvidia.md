## Nvidia NVML Driver/library version mismatch
This tells us the Nvidia driver kernel module (kmod) have the wrong version, so we should unload this driver, and then load the correct version of kmod.

First, we should know which drivers are loaded.
```bash
$ lsmod | grep nvidia
nvidia_uvm            634880  8
nvidia_drm             53248  0
nvidia_modeset        790528  1 nvidia_drm
nvidia              12312576  86 nvidia_modeset,nvidia_uvm
```

Our final goal is to unload `nvidia` mod, so we should unload the module depend on nvidia:
```bash
sudo rmmod nvidia_uvm
sudo rmmod nvidia_drm
sudo rmmod nvidia_modeset
sudo rmmod nvidia
```

If you get an error like `rmmod: ERROR: Module nvidia is in use`, which indicates that the kernel module is in use, you should kill the process that using the kmod:
```bash
sudo lsof /dev/nvidia*
```

If you get an error like `lsof: WARNING: can't stat() fuse.gvfsd-fuse`, the display manager might be using the nvidia drivers. Use the following command to disable the graphical target, which is what keeps the display manager running:
```bash
sudo systemctl isolate multi-user.target
```

## NVIDIA-SMI has failed because it couldn't communicate with the NVIDIA driver.
We can try to clean up by:

```bash 
sudo apt purge 'libnvidia*' 'nvidia*'
```

Look for files blacklisting the nvidia driver, and delete them if found:
```bash
grep -r -e "blacklist.*nvidia$" /etc/modprobe.d /lib/modprobe.d
```

Run 
```bash
sudo apt install nvidia-driver-495 #(or nvidia-driver-470)
```

Check the dkms for success (should say "installed"):
```bash
dkms status | grep nvidia
```

Then run 
```bash
sudo prime-select nvidia
sudo reboot
```



