# A quick guide on creating a dummy PCI Qemu device and writing a kernel module for it
## Creating the Qemu device
First off, get the **Qemu source** and **untar** it, in my case Qemu 4.1.0

`$wget https://download.qemu.org/qemu-4.1.0.tar.xz`

`$tar -xf qemu-4.1.0.tar.xz`

Configure Qemu for our target

`$./configure --target-list=x86_64-softmmu --enable-curses`

You can get the list of target platforms by typing

`$./configure --help`

Then add your device to the source code. All the devices are stored in **"hw"** directory divided by categories, so just put **"my_pci.c"** to **_~/your-qemu-source-dir/hw/misc/_** and **add** the line to **_~/your-qemu-source-dir/hw/misc/Makefile.objs_**

`obj-y += my_pci.o`

Check your device in device list:

`$x86_64-softmmu/qemu-system-x86_64 -device ? | grep my_pci`

`name "my_pci", bus PCI`

## Installing Alpine

Get the Alpine image

`$wget http://dl-cdn.alpinelinux.org/alpine/v3.10/releases/x86_64/alpine-standard-3.10.3-x86_64.iso`

Create virtual hard drive

`$qemu-img create -f qcow2 alpine_drive.qcow2 8G`

`Formatting 'alpine_drive.qcow2', fmt=qcow2 size=8589934592 cluster_size=65536 lazy_refcounts=off refcount_bits=16`

So now we have a virtual disk with qcow2 format and size of 8Gb

Let's install the system

`$kvm -m 512 -smp 2 -nic user -cdrom ~/alpine.iso -hda ~/alpine_drive.qcow2 -boot d` 

Log in the guest machine with **root** username and run `#setup-alpine`

Setup your system as you want, nothing specific needs to be done here.

After the installation process install GRUB and switch to alpine virt kernel (just to compile our kernel faster)

`#apk add linux-virt`

`#apk del syslinux`

`#apk add grub grub-bios`

`#grub-mkconfig -o /boot/grub/grub.cfg`

`#grub-install /dev/sda`


## Compiling the kernel

Get the latest kernel source (5.4-rc5 in my case)

`$wget https://git.kernel.org/torvalds/t/linux-5.4-rc5.tar.gz`

`$tar -xzf linux-5.4-rc5.tar.gz`

Get the kernel config from the VM. I do it via guestmount.

`$sudo guestmount -a alpine_drive.qcow2 -i -o allow_other /mnt/tmp`

`$cp /mnt/tmp/boot/config-virt ~/linux-5.4-rc5/.config`

In kernel source dir

`$make oldconfig`

`$make ARCH=x86_64 && make modules`

`$make INSTALL_PATH=/mnt/tmp/boot/ install && make INSTALL_MOD_PATH=/mnt/tmp modules_install`

`$sudo guestunmount /mnt/tmp`

On VM:

`#mkinitfs 5.4.0-rc5`

`#grub-mkconfig -o /boot/grub/grub.cfg`

And modify grub.cfg after the line linux /vmlinuz-5.4.0-rc5... add:

`echo 'Loading initial ramdisk ...'`

`initrd /initramfs-rc5`

So now you can reboot to your fresh kernel.

## Creating the kernel module

Create the directory for your module and place the **hellomod.c** and **Makefile** here

`$make -C ~/path-to-kernel-source M=$(pwd) modules`

Move the hellomod.ko to your VM

## Insmoding the module and checking if everything works

`$kvm -m 512 -smp 2 -nic user -hda alpine_drive.qcow2 -device my_pci`

On VM:

`#insmod hellomod.ko`

`lspci -k`

So now we see our device and a driver for it. You can identify the device by vendor and device id and the driver by its name.