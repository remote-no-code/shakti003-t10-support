# FPGA & RISC-V Development Environment Setup

Install Yosys, nextpnr, Icarus Verilog and RISC-V GCC on **Arch Linux** for **Lattice iCE40 development**.

## 1. Install OSS CAD Suite
 
Prebuilt, so there is nothing to compile. The download is about 650 MB.
 
```bash
cd ~
curl -LO https://github.com/YosysHQ/oss-cad-suite-build/releases/download/2026-12-25/oss-cad-suite-linux-x64-20261225.tgz
tar -xzf oss-cad-suite-linux-x64-20261225.tgz
echo 'export PATH="$HOME/oss-cad-suite/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```


 
## 2. Install RISC-V GCC
 
OSS CAD Suite does not include it.
 
```bash
sudo pacman -Syu --needed riscv64-elf-gcc riscv64-elf-binutils
```
 
## 3. Verify
 
```bash
yosys -V
iverilog -V | head -n 1
nextpnr-ice40 --version
riscv64-elf-gcc --version | head -n 1
```
