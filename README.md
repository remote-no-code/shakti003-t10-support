# FPGA & RISC-V Development Environment Setup

Install Yosys, nextpnr, Icarus Verilog and RISC-V GCC on **Arch Linux** for **Lattice iCE40 development**.

## 1. Packages

```bash
sudo pacman -Syu --needed yosys iverilog riscv64-elf-gcc riscv64-elf-binutils \
  base-devel cmake git python libftdi boost eigen
```

## 2. IceStorm (required by nextpnr)

```bash
git clone https://github.com/YosysHQ/icestorm.git
cd icestorm
make -j$(nproc) && sudo make install
cd ..
```

## 3. nextpnr (from source)

```bash
git clone --recursive https://github.com/YosysHQ/nextpnr.git
cd nextpnr
cmake -B build -DARCH=ice40 -DICESTORM_INSTALL_PREFIX=/usr/local
cmake --build build -j$(nproc)    # use -j2 if low on RAM
sudo cmake --install build
cd ..
```

## 4. Verify

```bash
yosys -V
iverilog -V | head -n 1
nextpnr-ice40 --version
riscv64-elf-gcc --version | head -n 1
```
