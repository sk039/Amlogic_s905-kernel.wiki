## 内核编译
```
$ git clone https://github.com/sk039/Amlogic_s905-kernel -b phicomm-n1_3.14.29 Amlogic_s905-kernel.git
$ cd Amlogic_s905-kernel.git
$ ./mk.sh menuconfig
$ ./mk.sh 
```

## 内核安装

安装modules、firmware到rootfs:
```
$ sudo tar -xf modules_firmware.tar.bz2 -C PATH_TO_ROOTFS
```

uboot启动命令：

a) 从U盘启动，内核、设备树、rootfs都在U盘上
```
usb start;
sete bootargs root=/dev/sda1 rw rootwait console=ttyS0,115200n8 no_console_suspend fsck.repair=yes net.ifnames=0 mac=${mac};
sete fdtaddr 0x10000000;
ext4load usb 0:1 0x11000000 Image;
ext4load usb 0:1 0x10000000 gxl_p230_2g.dtb;
booti 0x11000000 - 0x10000000;
```

b) 从emmc启动，内核、设备树、initrd放在/dev/cache，根文件系统放在/dev/data
```
sete bootargs root=/dev/data rootflags=data=writeback rw console=ttyS0,115200n8 console=tty0 no_console_suspend consoleblank=0 fsck.repair=yes net.ifnames=0 mac=${mac};
sete fdtaddr 0x10000000;
ext4load mmc 1:2 0x11000000 zImage;
ext4load mmc 1:2 0x14000000 uInitrd;
ext4load mmc 1:2 0x10000000 dtb/gxl_p230_2g.dtb;
booti 0x11000000 0x14000000 0x10000000;
```