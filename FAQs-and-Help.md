## General FAQ's

### My Virtual Machine won't work

Download and try a different machine, a different distro .... Does that work? 

Is it the specific distro that won't work? Or is it the whole of your Setup?

Make sure that your system & all your underlying Quickemu dependencies are up-to-date.

Also check your Host OS repository for different Qemu and Quickemu variants eg. base, full and desktop etc

Be also aware that new-user/walled garden distros, plus those offering Long Term Support, may not always have the latest versions.

See <https://github.com/quickemu-project/quickemu/issues/928>


### My downloads are very slow

This could be your router/ISP. The download servers may be busy. Try again another time. 

See <https://github.com/quickemu-project/quickemu/issues/898>


### Windows download errors

If you keep retrying, and from the same IP address, then Microsoft will block you ....

See <https://github.com/quickemu-project/quickemu/issues/938>

### MacOS hangs when running the setup

This has been a common event. The setup often used to just sit there and appear to be doing nothing.  

Recent improvements have changed things.  At 2024/05 this is still slightly a work in progress.

See https://github.com/quickemu-project/quickemu/issues/1114#issuecomment-2115516935

Apple don't make it easy for anyone setting up a 'Hackintosh' whether virtual or otherwise.  

The whole of running MacOS is a bit of a legal grey area.  There's plenty of discussion on the web on the topic. The EULA says you shouldn't install MacOS on non-Apple hardware. But the EULA is not a legal document ...

Microsoft are quite happy to supply limited 30 day setups for developers to test with, and to allow developers to go on and register these versions, even as VM's.

Apple can see that you are running 'virtio' drivers. They know that you are running a virtual machine. But instead of being up-front about things, they seem to have quietly taken the approach that putting up obstacles that only developers can manage to circumvent as a way of limiting down VM usage and promoting hardware sales. 

The only developers that Apple seem to want are the ones wanting to play along with Apple selling product to people inside their walled garden, from which they take a percentage. 

The idea of developers producing free open source software for Mac users is not actively encouraged.

### SDL vs Spicy 

Qemu runs the Virtual Machines via a 'local server' that it sets up on your computer.

We can use different methods to access and view the server output.  SDL & Spicy are two of the methods that are supported by Qemu.

Both Quickgui and GnomeBoxes only offer Spicy.  Quickemu itself will offer several other modes that Qemu supports and some of these modes are not fully documented. However, you can try most of these display variants from the standard qqX interface.

SDL tends to be faster and crisper than Spicy. But in GL mode, Spicy is scaleable and offers cut and paste between the guest and host.

SDL will scale with GL turned off.  Cut and paste should hopefully be available some time in 2024 ...

Windows will generally run faster with GL turned off.  Set gl="off" in the .conf file.  

GTK has generally less abilities but can sometimes work when the other two might fail.

Another mode is 'headless' for use with guest server setups.  See further notes in the qqX settings file. 

See <https://github.com/quickemu-project/quickemu/issues/933>

### I can't get the mouse to work

Sometimes, especially with non-Linux distros, we need to tweak the .conf file.  Quickemu defaults to mouse="tablet" if an option is not supplied. You can try mouse="usb" or ="virtio" for example. Type quickemu --help for the full list.

If you still having problems, try custom tweaking the usb boot-setup. Switch xhci to ehci maybe?  

See <https://github.com/TuxVinyards/qqX/wiki/Custom-Qemu-boot-parameters> for more details.

### The quickemu PPA won't work

PPA's are intended for Ubuntu host distros only.  

If you are using Ubuntu, make sure that you the PPA didn't get disabled during a distro release update.  See Software & Updates > Other software.