# Step by step guide for running mainline kernel on Debian 13
## Supported hardware
Radxa Orion O6
## Flash latest EDK2 firmware
Flash [latest 1.2.1 EDK2 firmware](https://github.com/radxa-pkg/edk2-cix/releases/tag/1.2.1) according to [Flashing guide from radxa](https://docs.radxa.com/orion/o6/low-level-dev/bios)
## Set necessary options in UEFI
- `Device Manager -> O/S Hardware Description Selection` has to be set to `ACPI`
- Enable `Device Manager -> Platform Configuration -> Compliance Configuratuin -> Enable ACPI SCMI`
## Install Debian 13
Install debian 13 with [official iso](https://cdimage.debian.org/debian-cd/current/arm64/)
## Build mainline kernel with patches from CIX
There is [a guide of building kernel deb packages on arm64 machine](https://github.com/cixtech/cix-linux-main?tab=readme-ov-file#build-kernel)
## Build VPU/NPU dkms package
You can build these two packages on any debian based machine(amd64 is also fine).
- Follow [guide of building VPU dkms package](https://github.com/cixtech/cix_opensource__vpu_driver/tree/cix_mainline_dev?tab=readme-ov-file#dkms-packaging)
- Follow [guide of building NPU dkms package](https://github.com/cixtech/cix_opensource__npu_driver/tree/cix_mainline_dev?tab=readme-ov-file#dkms-packaging)
## Set necessary kernel args
```
echo GRUB_CMDLINE_LINUX=\"clk_ignore_unused\" |sudo tee /etc/default/grub.d/99-cix-kernel.cfg
```
## Install built kernel and dkms packages
```
sudo apt install ./linux-image-*+_*_arm64.deb ./linux-headers-*_arm64.deb

sudo apt install ./cix-npu-driver-dkms_*_all.deb ./cix-vpu-driver-dkms_*_all.deb ./cix-vpu-firmware_*_all.deb
```
## Install mesa and gpu firmware from backports repo
- Edit `/etc/apt/sources.list.d/debian.sources` and add following lines:
```
Types: deb
URIs: http://mirrors.ustc.edu.cn/debian
Suites: trixie-backports
Components: main non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
```
- Update apt repo index via `sudo apt update`
- Install mesa and linux firmware packages from backports repo:
```
sudo apt install firmware-misc-nonfree libgl1-mesa-dri -t trixie-backports
```
## Reboot and select new kernel in grub menu
