# FPGA & RISC-V Development Environment Setup

Install Yosys, nextpnr, Icarus Verilog and RISC-V GCC on **Arch Linux** for **Lattice iCE40 development**.

## 1. Install OSS CAD Suite
 
```bash
cd ~
curl -LO https://github.com/YosysHQ/oss-cad-suite-build/releases/download/2026-12-25/oss-cad-suite-linux-x64-20261225.tgz
tar -xzf oss-cad-suite-linux-x64-20261225.tgz
echo 'export PATH="$HOME/oss-cad-suite/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```


 
## 2. Install RISC-V GCC

 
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
## 4. Build the FM Kit

Run from the project's main folder.

```bash
cd fm_kit
make check-tools
make hardware
```
Tools:
<img width="977" height="32" alt="image" src="https://github.com/user-attachments/assets/cce80da2-1199-4cce-829a-f7323b9e7886" />

When it finishes, you should see `FPGA design ready`.

<img width="1641" height="145" alt="image" src="https://github.com/user-attachments/assets/ad45ed3f-51ed-4c15-94d5-426e41be3117" />

## 5. General Build 

Run from the project's main folder.

```bash
make check-tools
make build
```



