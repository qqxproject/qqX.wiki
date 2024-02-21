## How to Customize your VM boot parameters

qqX CUSTOM BOOTING, including Arm, Risc-V and other machine & system types

The file "Qemu_ShortArgs_List.txt" in the VM folder may be used as the basis for a custom boot script

Run the VM in the boot mode required, eg sdl, spice etc.  Verbose output may be used, esp. if the VM is not expected to boot.

Then from the VM folder the ShortArgs file may be renamed as "Qemu_ShortArgs_Custom.txt" and edited line by line.
Comments and blank lines may be used, and will be ignored.