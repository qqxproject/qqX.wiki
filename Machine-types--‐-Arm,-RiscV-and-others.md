# qqX CUSTOM BOOTING, including Arm, Risc-V and other machine & system types

ADVANCED USERS

Make sure that you familiarized yourself with the standard Custom Boot procedure.

This section is probably more useful if your CPU is already Arm or Risc-V or other, and that you are already running a Linux distro on that.

For users with X86, you should expect a slower performance as most of the CPU functions will have to be as software.

Below are examples of running on X86 and how to achieve them.  

![deb-arm-sdl-mate-cropped](https://github.com/TuxVinyards/qqX/assets/3956806/758ece76-94a9-4328-b32a-3f394d094dca)


![tumbleweed-run-cropped](https://github.com/TuxVinyards/qqX/assets/3956806/3ac3c3ca-96a4-4870-97b1-854664c23632)

The OpenSuse Risc-V was based on the pages and methods here <https://en.opensuse.org/openSUSE:RISC-V>

Of note, the 'virt-copy-out' should be run as sudo.  

There is no need of the given ssh command as quickemu can generate a more sophisticated SDL one for you.

These were the Custom Args:

```
#  openSUSE TumbleWeed RiscV 

#  in qqX

/usr/bin/qemu-system-riscv64 

	-name TumbleWeed,process=TumbleWeed
	-pidfile TumbleWeed/TumbleWeed.pid

	-machine virt,usb=on

	-device usb-ehci,id=input
	-device usb-kbd,bus=input.0
	-device usb-mouse,bus=input.0
	-m 4G  

	-device virtio-balloon
    -vga none

   -device virtio-vga,xres=1920,yres=1080
   -display sdl,gl=on

	-device virtio-rng-pci,rng=rng0
	-object rng-random,id=rng0,filename=/dev/urandom

	-rtc base=localtime,clock=host

  -device qemu-xhci,id=spicepass
  -chardev spicevmc,id=usbredirchardev1,name=usbredir

  -device usb-redir,chardev=usbredirchardev1,id=usbredirdev1
  -chardev spicevmc,id=usbredirchardev2,name=usbredir

  -device usb-redir,chardev=usbredirchardev2,id=usbredirdev2
  -chardev spicevmc,id=usbredirchardev3,name=usbredir

  -device usb-redir,chardev=usbredirchardev3,id=usbredirdev3

  -device pci-ohci,id=smartpass

  -device usb-ccid
  -chardev spicevmc,id=ccid,name=smartcard

  -device ccid-card-passthru,chardev=ccid

	-device virtio-blk-device,drive=SystemDisk

	-drive file=TumbleWeed/disk.qcow2,format=qcow2,id=SystemDisk

	-device virtio-net,netdev=nic 
	
	 -device virtio-mouse

	-netdev user,hostname=TumbleWeed,hostfwd=tcp::22220-:22,smb=/home/xxx/Public,id=nic

	-fsdev local,id=fsdev0,path=/home/xxx/Public,security_model=mapped-xattr

	-device virtio-9p-pci,fsdev=fsdev0,mount_tag=Public-xxx

	-monitor unix:TumbleWeed/TumbleWeed-monitor.socket,server,nowait
	-serial unix:TumbleWeed/TumbleWeed-serial.socket,server,nowait

	-kernel TumbleWeed/boot/u-boot.bin
```
