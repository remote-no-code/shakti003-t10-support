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

When it finishes, you should see `FPGA design ready`.

<img width="1641" height="145" alt="image" src="https://github.com/user-attachments/assets/ad45ed3f-51ed-4c15-94d5-426e41be3117" />

## 5. Flash the Board

Connect the board, then run these from the project's main folder.

```bash
cd fm_kit
make flash APP=firmware/main.c
```
<img width="1017" height="585" alt="image" src="https://github.com/user-attachments/assets/77e29083-2f80-4eb9-bf67-02234cc723ee" />

## 6. General Build 

Run from the project's main folder.

```bash
make check-tools
make build
make flash
```



