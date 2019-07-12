Comandos:

sudo apt-get install cmake gcc-avr avr-libc avrdude

cd

wget -c http://releases.llvm.org/8.0.0/llvm-8.0.0.src.tar.xz

tar xf llvm-8.0.0.src.tar.xz

cd llvm-8.0.0.src

mkdir build

cd build

cmake .. -DCMAKE_INSTALL_PREFIX=$HOME/local -DCMAKE_PREFIX_PATH=$HOME/local -DCMAKE_BUILD_TYPE=Release -DLLVM_TARGETS_TO_BUILD=X86 -DLLVM_EXPERIMENTAL_TARGETS_TO_BUILD="AVR" -DLLVM_ENABLE_LIBXML2=OFF

make -j2

make install

wget -c http://releases.llvm.org/8.0.0/cfe-8.0.0.src.tar.xz

tar xf cfe-8.0.0.src.tar.xz

cd cfe-8.0.0.src

mkdir build

cd build

cmake .. -DCMAKE_INSTALL_PREFIX=$HOME/local -DCMAKE_PREFIX_PATH=$HOME/local -DCMAKE_BUILD_TYPE=Release -DLLVM_TARGETS_TO_BUILD=X86 -DLLVM_EXPERIMENTAL_TARGETS_TO_BUILD="AVR" -DLLVM_ENABLE_LIBXML2=OFF

make -j2

make install
