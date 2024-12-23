## Update CUDA on Ubuntu
Here's the step-by-step procedure:

1. First, remove the existing CUDA installation:
```bash
sudo apt-get --purge remove "*cuda*"
sudo apt-get autoremove
sudo apt-get clean
```

2. Remove the existing NVIDIA driver (optional - only if you want to reinstall the driver):
```bash
sudo apt-get --purge remove "*nvidia*"
```

3. Check for any remaining CUDA installations:
```bash
whereis cuda
```
If any paths appear, you may need to manually remove them.

4. Download the CUDA 12.4 installer from NVIDIA's website. You can either:

   a. Use wget:
   ```bash
   wget https://developer.download.nvidia.com/compute/cuda/12.4.0/local_installers/cuda_12.4.0_545.23.06_linux.run
   ```
   
   b. Or visit https://developer.nvidia.com/cuda-downloads, select:
   - Operating System: Linux
   - Architecture: x86_64
   - Distribution: Ubuntu
   - Version: your Ubuntu version
   - Installer Type: runfile (local)

5. Make the installer executable:
```bash
chmod +x cuda_12.4.0_545.23.06_linux.run
```

6. Stop your display manager (this will close your GUI session):
```bash
sudo systemctl stop gdm  # for GNOME
# or
sudo systemctl stop lightdm  # for LightDM
```

7. Run the installer:
```bash
sudo ./cuda_12.4.0_545.23.06_linux.run
```
- When prompted, accept the EULA
- If you want to keep your current NVIDIA driver, uncheck the Driver option in the installer
- Select the CUDA toolkit and any additional components you need

8. After installation, add CUDA to your PATH. Edit `~/.bashrc`:
```bash
echo 'export PATH=/usr/local/cuda-12.4/bin${PATH:+:${PATH}}' >> ~/.bashrc
echo 'export LD_LIBRARY_PATH=/usr/local/cuda-12.4/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}' >> ~/.bashrc
```

9. Restart your display manager:
```bash
sudo systemctl start gdm  # for GNOME
# or
sudo systemctl start lightdm  # for LightDM
```

10. Source your bashrc:
```bash
source ~/.bashrc
```

11. Verify the installation:
```bash
nvcc -V
nvidia-smi
```

After completing these steps, you should have CUDA 12.4 installed. Would you like me to clarify any of these steps?

Remember to back up any important data before proceeding with the update, as there's always a small risk when updating system components.