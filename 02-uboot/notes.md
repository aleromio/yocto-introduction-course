# Notes — Lecture 2 homework

Hardware: Raspberry Pi 4 Model B

Directory layout used:

```text
~/curso-yocto/workspace/
├── yocto-introduction-course/   # course repo (notes, outputs, doubts)
├── u-boot/                      # U-Boot clone, build output in u-boot/build/
├── firmware/                    # Raspberry Pi firmware clone
└── rpi-boot/                    # working folder: files copied to the SD card
```

## Part 1

### Task 1.1

I choose the stable version 2024.10 as suggested. 
In U-boot repo there are many branches, the main branch is not a stable one, is the development branch There are in the repo some tags that are release candidates. The best option is to choose a stable tagged version like 2024.10 or the last stable version 2026.10.  

- *Question:* what is the trade-off between a full clone and a shallow,
  single-branch clone? When would each matter?

- *Answer:* 
When using depth = 1 we just clone the last commit and not the full story of this branch. It saves space and is faster because will not download all chanches and history. 
Full clone downloads full history and brabnches.


### Task 1.2


- Board arquitecrue is 64 bits
- There are 3 defconfigs in the tree.  One for 32 bits usage, one generic 64bits defconfig named rpi_arm64_defconfig
and the other is specific for rpi 4b named rpi_4_defconfig. Both 64 bits defconfigs can be used for this homework, I choose rpi_arm64_defconfig as suggested.
- defconfig name: rpi_arm64_defconfig 

### Task 1.3

Decision: a 32-bit Rpi needs the ARM32 cross toolchain; a 64-bit Rpi needs the ARM64 one. Which does your board need (from Task 1.2)?
My board with the choosed defconfig needs a 64 bits cross compiler. I have already installed bootlin from previoous homework. Prefix is aarch64-linux-.

### Task 1.4  

```text
make O=build rpi_arm64_defconfig
```
Build directory as output. .config file is generated using my small defconfig file and the default ones.

### Task 1.5

I need to export path and prefix of my bootlin cross complier as we learned in lecture 1.

```text
export PATH="$HOME/toolchains/aarch64--glibc--stable-2024.05-1/bin:$PATH"
export CROSS_COMPILE=aarch64-linux-
```

### Task 1.6

```text
cd build/
make -j$(nproc)
```

```text
file u-boot
u-boot: ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), statically linked, with debug_info, not stripped
```

Cross copiler worked and binary is listed for an ARM aarch64 system.


- *Question:* the DTB filename encodes your model. For Rpi 4 it's bcm2711-rpi-4-b.dtb. What is the pattern, and what would the file be called for a Raspberry Pi 2 Model B?

```text
aleromio@alejandro-Laptop:~/curso-yocto/workspace/u-boot/build/arch/arm/dts$ ls
bcm2711-rpi-4-b.dtb  bcm2835-rpi-a-plus.dtb  bcm2835-rpi-b-plus.dtb  bcm2835-rpi-cm1-io1.dtb  bcm2835-rpi-zero-w.dtb  bcm2837-rpi-3-a-plus.dtb  bcm2837-rpi-3-b-plus.dtb
bcm2835-rpi-a.dtb    bcm2835-rpi-b.dtb       bcm2835-rpi-b-rev2.dtb  bcm2835-rpi-zero.dtb     bcm2836-rpi-2-b.dtb     bcm2837-rpi-3-b.dtb       bcm2837-rpi-cm3-io3.dtb
aleromio@alejandro-Laptop:~/curso-yocto/workspace/u-boot/build/arch/arm/dts$ 
```

We can see DTBs for different boards. Pattern is, SOC_NAME-rpi-<NUM>-<LETTER>.dtb SOC_NAME is the SOC used in the rpi version. NUM is the number os rpi, 2, 3 4, or 5. LETTER is if it's model b or other.
So for a raspberry pi 2 model b will be SOC_NAME-rpi-2-b.dtb. In the oputput we can see  bcm2836-rpi-2-b.dtb. SOC used in this board is bcm2836.


## Part 2

### Task 2.1

```text
git clone --depth=1 --single-branch --branch master https://github.com/raspberrypi/firmware.git
```
Used a shallow clone to avoid dowloading serveral GB.

### Task 2.2

- *Question:* which of these does the Rpi 4 need, and which does it skip? Why is the start*.elf filename different across models?

Bootcode.bin is not needed for rpi 4. It is used for rpi 2 and 3.  Rpi4 need start4.elf and fixup4.dat or a variant of this files. 

Copied from `firmware/boot/` to `rpi-boot/`:

- `start4.elf` and `fixup4.dat` (standard variant);
- `overlays/disable-bt.dtbo` into `rpi-boot/overlays/`.

I Copied from cloned repository start4.elf and fixup4.dat. Also in /overlays I copy disable-bt.dtbo. There are more than one start and fixup files. I choose the standar ones and not extended(x), debug(db) or cut down(cd) variants.


### Task 2.3

Created file config.txt with this configs:

enable_uart=1         
kernel=u-boot.bin
arm_64bit=1
dtoverlay=disable-bt

enable_uart enable the serialconsole output on GPIO14 and GPIO 15.
kernel tells rpi to booot u.boot instead of firmware.
arm_64bit= 1 enables 64 bit features, by default rpi starts in 32 bit mode.
dtoverlay=disable-bt  applies the overlay in the device tree to disable the bt.

### Task 2.4
My laptop have mounted my sd card in /dev/mmcblk0 instead of /dev/SDX. 
I umounted, created a partition and format with : 

```text
sudo umount /dev/mmcblk0p1
sudo parted /dev/mmcblk0 --script mklabel msdos mkpart primary fat32 1MiB 100%
sudo mkfs.vfat -F 32 /dev/mmcblk0p1
```


Mount partition in /mnt/boot:

```text
sudo mkdir -p /mnt/boot
sudo mount /dev/mmcblk0p1 /mnt/boot
```

### Task 2.5

I copy the entire directory with files and overlay in /mnt/boot:

```text
sudo cp -r ~/curso-yocto/workspace/rpi-boot/* /mnt/boot/
```

### Task 2.6

Using a selfmade 3,3V to RS232 adaptor using a max3221 transceiver and a standar usb to rs232 cable I see this output in tio terminal: 

```text
tio -b 115200 /dev/ttyUSB0
```
The full log is in `tio_rpi_4_run_output.txt`.

```text
[15:45:48.212] tio v2.7
[15:45:48.212] Press ctrl-t q to quit
[15:45:48.219] Connected


U-Boot 2024.10 (Dec 22 2026 - 13:44:31 -0300)

DRAM:  947 MiB (effective 3.9 GiB)
RPI 4 Model B (0xc03114)
Core:  177 devices, 17 uclasses, devicetree: board
MMC:   mmc@7e300000: 0, mmc@7e340000: 1
Loading Environment from FAT... Card did not respond to voltage select! : -110
** Bad device specification mmc 0 **
In:    serial,usbkbd
Out:   serial,vidconsole
Err:   serial,vidconsole
Net:   eth0: ethernet@7d580000

PCIe BRCM: link up, 5.0 Gbps x1 (SSC)
starting USB...
Bus usb@7e980000: USB DWC2
Bus xhci_pci: Register 5000420 NbrPorts 5
Starting the controller
USB XHCI 1.00
scanning bus usb@7e980000 for devices... 1 USB Device(s) found
scanning bus xhci_pci for devices... 2 USB Device(s) found
       scanning usb for storage devices... 0 Storage Device(s) found
Hit any key to stop autoboot:  0 
Card did not respond to voltage select! : -110
No EFI system partition
No EFI system partition
Failed to persist EFI variables
No EFI system partition
Failed to persist EFI variables
No EFI system partition
Failed to persist EFI variables
** Booting bootflow '<NULL>' with efi_mgr
Loading Boot0000 'mmc 1' failed
EFI boot manager: Cannot load any image
Boot failed (err=-14)
Card did not respond to voltage select! : -110
ethernet@7d580000 Waiting for PHY auto negotiation to complete......... TIMEOUT !
bcmgenet: PHY startup failed: -110
ethernet@7d580000 Waiting for PHY auto negotiation to complete......... TIMEOUT !
bcmgenet: PHY startup failed: -110
U-Boot> 
```text