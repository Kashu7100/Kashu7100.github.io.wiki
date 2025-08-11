On Babel, you don't have sudo access, you need to manually set up dependencies in your user environment. 

```bash
conda create -n luisa_render python=3.11
conda activate luisa_render
```

load cuda
```
module avail # check for available module
module load cuda-12.1
```

* GCC and G++ Installation
```bash
mkdir -p $HOME/local
cd $HOME/local
wget http://ftp.gnu.org/gnu/gcc/gcc-11.2.0/gcc-11.2.0.tar.gz
tar -xvzf gcc-11.2.0.tar.gz
cd gcc-11.2.0
./contrib/download_prerequisites
mkdir build
cd build
../configure --prefix=$HOME/local/gcc-11.2.0 --enable-languages=c,c++ --disable-multilib
make -j$(nproc)
make install

export PATH=$HOME/local/gcc-11.2.0/bin:$PATH
export LD_LIBRARY_PATH=$HOME/local/gcc-11.2.0/lib64:$LD_LIBRARY_PATH
```

* CMake Installation
```bash
mkdir -p $HOME/local
cd $HOME/local
wget https://github.com/Kitware/CMake/releases/download/v3.31.0-rc2/cmake-3.31.0-rc2-linux-x86_64.sh
chmod +x cmake-3.31.0-rc2-linux-x86_64.sh
./cmake-3.31.0-rc2-linux-x86_64.sh --skip-license --prefix=$HOME/local/cmake
export PATH=$HOME/local/cmake/bin:$PATH
```

* Rust Installation
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
export PATH=$HOME/.cargo/bin:$PATH

rustup default stable
```

* Install Python Dependencies
```bash
pip install --user "pybind11[global]"
```

* Install libuuid
```bash
mkdir -p $HOME/local/src
cd $HOME/local/src
https://www.kernel.org/pub/linux/utils/util-linux/v2.36/util-linux-2.36.2.tar.gz
tar -xzf util-linux-2.36.2.tar.gz
cd util-linux-2.36.2

./configure --prefix=$HOME/local --disable-all-programs --enable-libuuid
make -j$(nproc)
make install

export LD_LIBRARY_PATH=$HOME/local/lib:$LD_LIBRARY_PATH
export PKG_CONFIG_PATH=$HOME/local/lib/pkgconfig:$PKG_CONFIG_PATH
export C_INCLUDE_PATH=$HOME/local/include:$C_INCLUDE_PATH
```

* Download and Install patchelf
```bash
mkdir -p $HOME/local/src
cd $HOME/local/src
wget https://github.com/NixOS/patchelf/releases/download/0.17.2/patchelf-0.17.2.tar.bz2
tar -xjf patchelf-0.17.2.tar.bz2
cd patchelf-0.17.2

./configure --prefix=$HOME/local
make -j$(nproc)
make install

export PATH=$HOME/local/bin:$PATH
```

```bash
export CPLUS_INCLUDE_PATH=/usr/include/vulkan:$CPLUS_INCLUDE_PATH
export LIBRARY_PATH=/usr/lib64:$LIBRARY_PATH
export LD_LIBRARY_PATH=/usr/lib64:$LD_LIBRARY_PATH
```

* build LuisaRender

```bash
cd $HOME
git clone https://github.com/Genesis-Embodied-AI/Genesis.git
cd Genesis
git submodule update --init --recursive

cd genesis/ext/LuisaRender
git submodule update --init --recursive
mkdir -p build

cmake -S .. -B . \
 -D CMAKE_BUILD_TYPE=Release \
 -D PYTHON_VERSIONS=3.11 \
 -D LUISA_COMPUTE_DOWNLOAD_NVCOMP=ON \
 -D LUISA_COMPUTE_DOWNLOAD_OIDN=ON \
 -D LUISA_COMPUTE_ENABLE_GUI=OFF \
 -D LUISA_COMPUTE_ENABLE_CUDA=ON \
 -D pybind11_DIR=$(python3 -c "import pybind11; print(pybind11.get_cmake_dir())") \
 -D LibUUID_LIBRARY=$HOME/local/lib/libuuid.so \
 -D LibUUID_INCLUDE_DIR=$HOME/local/include \
 -DVulkan_INCLUDE_DIR=/usr/include \
 -DVulkan_LIBRARY=/usr/lib64/libvulkan.so

cmake --build . -j$(nproc)
```