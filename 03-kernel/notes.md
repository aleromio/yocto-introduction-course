# Notes — Lecture 3 homework

Hardware: Raspberry Pi 4 Model B

Directory layout used:

```text
~/curso-yocto/workspace/
├── yocto-introduction-course/   # course repo (notes, outputs, doubts)
├── u-boot/                      # U-Boot clone, build output in u-boot/build/
├── firmware/                    # Raspberry Pi firmware clone
└── rpi-boot/                    # working folder: files copied to the SD card
└── linux/                       # Raspberry Pi downstreem tree clone
```
Output from terminals are in outputs.txt file.
Serial boot log are in serial-boot-log.log file.

sha256sum of Image	c9726f79c69310808884d27b9237825aaa2c2de2320889514c0da73389296297


## Checkpoint 1: Get the right source

- *Question:* Which kernel tree does a Raspberry Pi 4 need — mainline or the vendor/downstream tree? Why? (Lesson slide: "Which kernel? Mainline vs vendor".)
Tainline (kernel.org) supports many architectures, including arm64 and partially the Pi 4, but not all of its hardware. The Raspberry Pi tree is mainline plus Raspberry Pi patches that are not (yet) upstream.
I choose branch 6.18.y witch is a stable branch maintained by raspberry pi. 

Cloned kernel from Raspberry Pi git repo with:

```text
git clone --depth 1 --branch rpi-6.18.y https://github.com/raspberrypi/linux.git

git log -1 shows used commit
```
- Tree: https://github.com/raspberrypi/linux
- Branch: rpi-6.18.y
- Commit: ffa063910ce57d4d61d31097eb8e5bf2439d336c


## Checkpint 2: Configure it for this board

- *Question:* There is a ready-made baseline config for the Pi 4 in arch/arm64/configs/. Which file is it, and what does make <that> actually produce?

There are some defconfigs, one for our SOC bcm2711 named bcm2711_defconfig. Others are for other SOCs and a generic arm64 defconfig from mainline. Running  make bcm2177_defconfig generates big  .config file with all configurations, the generic ones plus the ones difened in bcm2711_defconfig.

Exporting PATH, Prefix and architecture

```text
export PATH="$HOME/toolchains/aarch64--glibc--stable-2024.05-1/bin:$PATH"
export CROSS_COMPILE=aarch64-linux-
export ARCH=arm64
```

Generate .config and then explore configuration
```text
make bcm2711_defconfig
make menuconfig
```
- *Question:* ❓ How would you verify your configuration actually applied, before spending an hour compiling?
I open .config files to explore and see if the configurations of my defcongig files are applied. Also I look at the first lines and see kernel version and architecture. Also see some configurations are for my broadcom soc bcm2711:

```text
cat .config 
#
# Automatically generated file; DO NOT EDIT.
# Linux/arm64 6.18.70 Kernel Configuration
#
CONFIG_CC_VERSION_TEXT="aarch64-linux-gcc.br_real (Buildroot 2021.11-12449-g1bef613319) 13.3.0"
CONFIG_CC_IS_GCC=y
CONFIG_GCC_VERSION=130300
CONFIG_CLANG_VERSION=0
CONFIG_AS_IS_GNU=y
 ---

CONFIG_BCM2711_THERMAL=y


```

## Checkpint 3: Make it identifiably yours

I tried both methods to configure CONFIG_LOCALVERSION. With menuconfig and with script.

```text
./scripts/config --set-str CONFIG_LOCALVERSION "-v8-aleromio"
aleromio@alejandro-Laptop:~/curso-yocto/workspace/linux$ make prepare
  SYNC    include/config/auto.conf.cmd
  HOSTCC  scripts/dtc/dtc.o
  HOSTCC  scripts/dtc/flattree.o
  HOSTCC  scripts/dtc/fstree.o
  HOSTCC  scripts/dtc/data.o
  ----

  ----
  AS      arch/arm64/kernel/vdso/vgetrandom-chacha.o
  LD      arch/arm64/kernel/vdso/vdso.so.dbg
  VDSOSYM include/generated/vdso-offsets.h
  OBJCOPY arch/arm64/kernel/vdso/vdso.so
make -s kernelrelease
6.18.70-v8-aleromio+
aleromio@alejandro-Laptop:~/curso-yocto/workspace/linux$ 
aleromio@alejandro-Laptop:~/curso-yocto/workspace/linux$ grep 'CONFIG_LOCALVERSION=' .config
CONFIG_LOCALVERSION="-v8-aleromio"
aleromio@alejandro-Laptop:~/curso-yocto/workspace/linux$ make menuconfig


*** End of the configuration.
*** Execute 'make' to start the build or try 'make help'.
```

## Checkpint 4: Cross-compile


- *Question:* Your laptop is x86; the Pi is arm64. Which two variables must make know about, and what are their values? (Lesson slide: "Compiling: cross-compiling for the RPi4".)

Make must know the prefix in this case CROSS_COMPILE=aarch64-linux- using bootlin toolchain, the same than compiling u-boot. Also the architecture must be known compiling kernel in this case arch_arm64. 

Comiled kernel , 30 minutes compile time aprox. 

```text
make -j$(nproc)

```

- *Question:* One build produces three kinds of deliverable. What are they, and where does each land in the tree?

3 deliverables are, the kernel image called Image located in linux/arch/arm64/boot, device tree blob located at the soc brand specific folder in this case at linux/arch/arm64/boot/dts/broadcom. There are ,many files there, we choose the one for our soc and board version, same as defconfig, in this case is bcm2711-rpi-4-b.dtb.
The third deriverables are the modules with .ko extension, but in the case of modules are located in different part of the tree near the source code. 

```text
aleromio@alejandro-Laptop:~/curso-yocto/workspace/linux$ make -j$(nproc)
  SYNC    include/generated/autoconf.h
  CALL    scripts/checksyscalls.sh
aleromio@alejandro-Laptop:~/curso-yocto/workspace/linux$ make -s kernelrelease
6.18.70-v8-aleromio+
aleromio@alejandro-Laptop:~/curso-yocto/workspace/linux$ grep -E '^CONFIG_ARM64=|^CONFIG_LOCALVERSION=' .config
CONFIG_LOCALVERSION="-v8-aleromio"
CONFIG_ARM64=y
aleromio@alejandro-Laptop:~/curso-yocto/workspace/linux$ file arch/arm64/boot/Image
arch/arm64/boot/Image: Linux kernel ARM64 boot executable Image, little-endian, 4K pages
aleromio@alejandro-Laptop:~/curso-yocto/workspace/linux$ sha256sum arch/arm64/boot/Image
c9726f79c69310808884d27b9237825aaa2c2de2320889514c0da73389296297  arch/arm64/boot/Image
aleromio@alejandro-Laptop:~/curso-yocto/workspace/linux$ strings arch/arm64/boot/Image | grep 'Linux version'
Linux version 6.18.70-v8-aleromio+ (aleromio@alejandro-Laptop) (aarch64-linux-gcc.br_real (Buildroot 2021.11-12449-g1bef613319) 13.3.0, GNU ld (GNU Binutils) 2.41) # SMP PREEMPT 
Linux version 6.18.70-v8-aleromio+ (aleromio@alejandro-Laptop) (aarch64-linux-gcc.br_real (Buildroot 2021.11-12449-g1bef613319) 13.3.0, GNU ld (GNU Binutils) 2.41) #1 SMP PREEMPT Thu Dec 24 00:36:21 -03 2026
aleromio@alejandro-Laptop:~/curso-yocto/workspace/linux$ cd arch/arm64/boot/dts/
aleromio@alejandro-Laptop:~/curso-yocto/workspace/linux/arch/arm64/boot/dts$ ls
actions    altera  amlogic  arm      blaize    cix        freescale  lg        mediatek   nvidia    realtek   socionext  st         ti
airoha     amazon  apm      axiado   broadcom  dtbs-list  hisilicon  Makefile  microchip  overlays  renesas   sophgo     synaptics  toshiba
allwinner  amd     apple    bitmain  cavium    exynos     intel      marvell   nuvoton    qcom      rockchip  sprd       tesla      xilinx
aleromio@alejandro-Laptop:~/curso-yocto/workspace/linux/arch/arm64/boot/dts$ cd broadcom/
aleromio@alejandro-Laptop:~/curso-yocto/workspace/linux/arch/arm64/boot/dts/broadcom$ ls
bcm2710-rpi-2-b.dtb       bcm2710-rpi-zero-2.dts    bcm2711-rpi-cm4-io.dtb    bcm2712.dtsi               bcm2712-rpi-cm5io.dtsi      bcm2837-rpi-3-b.dtb       northstar2
bcm2710-rpi-2-b.dts       bcm2710-rpi-zero-2-w.dtb  bcm2711-rpi-cm4-io.dts    bcm2712-rpi-500.dtb        bcm2712-rpi-cm5l-cm4io.dtb  bcm2837-rpi-3-b.dts       rp1-common.dtsi
bcm2710-rpi-3-b.dtb       bcm2710-rpi-zero-2-w.dts  bcm2711-rpi-cm4s.dtb      bcm2712-rpi-500.dts        bcm2712-rpi-cm5l-cm4io.dts  bcm2837-rpi-3-b-plus.dtb  rp1.dtsi
bcm2710-rpi-3-b.dts       bcm2711-rpi-400.dtb       bcm2711-rpi-cm4s.dts      bcm2712-rpi-5-b.dtb        bcm2712-rpi-cm5l-cm5io.dtb  bcm2837-rpi-3-b-plus.dts  rp1-nexus.dtsi
bcm2710-rpi-3-b-plus.dtb  bcm2711-rpi-400.dts       bcm2711-rpi-zero-3-w.dtb  bcm2712-rpi-5-b.dts        bcm2712-rpi-cm5l-cm5io.dts  bcm2837-rpi-cm3-io3.dtb   stingray
bcm2710-rpi-3-b-plus.dts  bcm2711-rpi-4-a.dtb       bcm2711-rpi-zero-3-w.dts  bcm2712-rpi-cm4io.dtsi     bcm2712-rpi-cm5l.dtsi       bcm2837-rpi-cm3-io3.dts
bcm2710-rpi-cm0.dtb       bcm2711-rpi-4-a.dts       bcm2712d0-rpi-5-b.dtb     bcm2712-rpi-cm5-cm4io.dtb  bcm2712-rpi.dtsi            bcm2837-rpi-zero-2-w.dtb
bcm2710-rpi-cm0.dts       bcm2711-rpi-4-b.dtb       bcm2712d0-rpi-5-b.dts     bcm2712-rpi-cm5-cm4io.dts  bcm2837-rpi-2-b.dtb         bcm2837-rpi-zero-2-w.dts
bcm2710-rpi-cm3.dtb       bcm2711-rpi-4-b.dts       bcm2712-d-rpi-5-b.dtb     bcm2712-rpi-cm5-cm5io.dtb  bcm2837-rpi-2-b.dts         bcmbca
bcm2710-rpi-cm3.dts       bcm2711-rpi-cm4.dtb       bcm2712-d-rpi-5-b.dts     bcm2712-rpi-cm5-cm5io.dts  bcm2837-rpi-3-a-plus.dtb    dtbs-list
bcm2710-rpi-zero-2.dtb    bcm2711-rpi-cm4.dts       bcm2712-ds.dtsi           bcm2712-rpi-cm5.dtsi       bcm2837-rpi-3-a-plus.dts    Makefile
```

- *Question:* ❓ How do you confirm the file you produced is an arm64 kernel and not an x86 one — without booting it? (Hint: one command, and it is in the lesson.)

I confirmed it  with file Image command. We can see Image is linux kernel for arm64.

```text
aleromio@alejandro-Laptop:~/curso-yocto/workspace/linux$ file arch/arm64/boot/Image
arch/arm64/boot/Image: Linux kernel ARM64 boot executable Image, little-endian, 4K pages
```


## Checkpint 5: Deploy to the card

- *Question:* Your card has two partitions. Which artifact belongs on which, and why does the boot partition have to be FAT?
In this case I have only one partition and it's FAT. When in the future add filesystem will have two, and the second must be a linux filesystem like ext4. Bothu-boot and kenrnel compilation artifacts belongs to FAT partition. It have to be fat because is the first that vendor first stage boot see, firt stage vboot is a very small and simple firmware that only understands FAT.  

- *Question:* The modules you just built also have to reach the root filesystem. There is a make target for that, and it takes a variable telling it where to install. Find both. 
We dont have root filesystem yet. But looking at make help y see modules_install command that needs the rootfs path as a parameter. 
```text
make modules_install INSTALL_MOD_PATH=/mnt/rootfs
```

This will put modules at  /mnt/rootfs/lib/modules/6.18.70-v8-aleromio+/ becuase system will look for modules at the exact path of /lib/modules/uname -r. Modules and kernel must match vermagic as we saw in lecture 3.

Artifacts Image and bcm2711-rpi-4-b.dtb copied in the same folder thatn u-boot artifacts. 
I see we already have dtb with the exact same file name bcm2711-rpi-4-b.dts. I faces desition of what file to keep, the u-boot one or the rpi official tree one. I chosed rpi tree one we got in this kernel compilation because is maintained directly from raspberry pi and can cave more updated features.


## Checkpint 6: Boot it and capture the evidence

Ther is no filesystem. Booted and u-boot started to boot. Pressed key sto stop autoboot. 

```text
aleromio@alejandro-Laptop:~/curso-yocto/workspace$ tio /dev/ttyUSB0 -b 115200
[15:41:56.888] tio v2.7
[15:41:56.888] Press ctrl-t q to quit
[15:41:56.894] Connected


U-Boot 2024.10 (Dec 22 2026 - 13:44:31 -0300)

DRAM:  947 MiB (effective 3.9 GiB)
RPI 4 Model B (0xc03114)
Core:  213 devices, 16 uclasses, devicetree: board
MMC:   mmcnr@7e300000: 1, mmc@7e340000: 0
Loading Environment from FAT... Unable to read "uboot.env" from mmc0:1... 
In:    serial,usbkbd
Out:   serial,vidconsole
Err:   serial,vidconsole
Net:   eth0: ethernet@7d580000

PCIe BRCM: link up, 5.0 Gbps x1 (SSC)
starting USB...
Bus xhci_pci: Register 5000420 NbrPorts 5
Starting the controller
USB XHCI 1.00
scanning bus xhci_pci for devices... 2 USB Device(s) found
       scanning usb for storage devices... 0 Storage Device(s) found
Hit any key to stop autoboot:  0 
U-Boot> 
```

After Uboot is loading I set env variables and copy to memory dtbo , overlay and image:

```text
U-Boot> setenv bootargs "console=ttyAMA0,115200 root=/dev/mmcblk0p2 rootfstype=ext4 rw"
U-Boot> fatload mmc 0:1 ${fdt_addr_r} bcm2711-rpi-4-b.dtb
U-Boot> fdt addr ${fdt_addr_r} 
U-Boot> fdt resize 8192
U-Boot> setenv ovaddr 0x04000000
U-Boot> fatload mmc 0:1 ${ovaddr} overlays/disable-bt.dtbo
U-Boot> fdt apply ${ovaddr}
U-Boot> fatload mmc 0:1 ${kernel_addr_r} Image
U-Boot> booti ${kernel_addr_r} - ${fdt_addr_r}
```

I had to change console=serial0 to console=AMA0, Iv'e not managed to gets the kernet console working with aliases serial 0. But worked with AMA0.
I also removed rootwait option in env variable to stop kernel and see kernel panic message.

Output:
Full serial log output at serial-boot-log.log file.
Kernel is listinv my created version 6.18.70-v8-aleromio+

```text
Starting kernel ...

[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x410fd083]
[    0.000000] Linux version 6.18.70-v8-aleromio+ (aleromio@alejandro-Laptop) (aarch64-linux-gcc.br_real (Buildroot 2021.11-12449-g1bef613319) 13.3.0, GNU ld (GNU Binutils) 2.41) #1 SMP PREEMPT Thu Dec 24 00:36:21 -03 2026
[    0.000000] KASLR enabled
[    0.000000] Machine model: Raspberry Pi 4 Model B Rev 1.4
[    0.000000] efi: UEFI not found.
[    0.000000] Reserved memory: created CMA memory pool at 0x000000002c000000, size 64 MiB

```

## Problems and how I solved them

menuconfig: Your display is too small. The terminal was smaller than 80×19. Enlarged the window.

New terminal without ARCH=arm64. make started asking about x86 options (Kernel compression mode, marked NEW). 
Stopped it with Ctrl+C before it rewrote .config, checked that .config was still Linux/arm64 with my LOCALVERSION, exported the variables again. We always must  export PATH, ARCH and CROSS_COMPILE before any make in a new terminal.

umount: target is busy / SD card still mounted. I was inside the mount point, and Ubuntu had also auto-mounted the partition under /media/. Left the directory and unmounted the device with sudo umount /dev/mmcblk0p1.

Overlay not found. fatload ... disable-bt.dtbo failed because the file is in overlays/ on the card.

"Synchronous Abort" right after Starting kernel .... I ran booti twice without reloading. The first booti (which Lesson: after a failed booti, reset the board and load everything again.

No output after Starting kernel ... with console=serial0,115200. serial0 is a device tree alias, not a Linux device name. On Raspberry Pi OS the firmware replaces it in cmdline.txt, but here U-Boot passes the command line. With console=ttyAMA0,115200 the kernel console worked. Doubt: Why in course worked and with my Image and board not???

No output with console=ttyAM0. Typo (ttyAM0 instead of ttyAMA0).

Kernel never reached the panic with rootwait. It waits forever for /dev/mmcblk0p2, which does not exist. Removed rootwait.

