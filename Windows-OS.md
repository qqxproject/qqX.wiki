## Guest Installation

Creating Windows Virtual Machines is fairly straightforward but quirks can appear from time to time, either from upstream code changes at Quickemu or from server changes at Microsoft.

@ Mar 11 2025 an issue with the **Windows installer sequence** came to the fore, also on the Discord forum.

Although qqX tests had shown Windows to both download and run, this long standing [Quickemu problem](https://github.com/quickemu-project/quickemu/issues/1475) had unfortunately been simmering on the issue lists since back in October. It is an impossible task to track every single option and permutation. If you are experiencing continued upstream issues, please do report them ....

@ Mar 13 a qqX downstream fix has now been implemented.

![windows-insider-sdl-1920](https://github.com/user-attachments/assets/c586e2e2-d285-49a2-93c2-2ce506ba2f36)

## TPM & Secure Boot

If you haven't installed `swtpm` then see notes [here](https://github.com/TuxVinyards/qqX/wiki#tpm)

Secure Boot is controlled by the .conf file and should normally be set to 'off'. 

However, early 2025 insider betas are now showing this needs to be set to 'on' and early tests are showing seemingly successful outcomes from the secure boot check routine.

That said, this particular update in question fails to follow through on the boot level section. Possibly due to a number reasons, including that the 'beta' software itself, which introduces WiFi-7, in fact has problems of its own ...

![win-insider- sb-upd](https://github.com/user-attachments/assets/e3df3e84-7570-47ca-bd8d-d649b394d412)

The making of between stage snapshots is recommended.

## Downloader

qqX still offers Windows downloads that are not available upstream. Quickemu [changes](https://github.com/quickemu-project/quickemu/pull/1560) to the 'editions' code in early 2025 did help but they are not complete.

Version 1.12 introduced **download resuming**. This will work with Microsoft and can be very useful if you have an poor internet connection. You will are only allowed one (or two?) resumes per time-out session but you should still be able to eventually download everything.


![win-dl-select](https://github.com/user-attachments/assets/f59f5873-207f-4dc6-8dbb-6d2603280334)


![windows dl qqX](https://github.com/user-attachments/assets/8a189902-e1ed-4eba-ab4a-916ebaae43f2)

## Installer

qqX is auto-set to load the Windows installer in verbose mode and with the Boot manager enabled.  This is just-in-case of unforeseen changes and to help problem solve easily.

After the 'Press any key' screen, if everything is okay, you should be asked to confirm a language:

![win-install-lang](https://github.com/user-attachments/assets/ee5d6257-967c-42e9-a2fb-7caa97ee3fe1)

This will take you to 'location' screen where will need to click on the blue 'find hardware' text link:

![win-hw-select](https://github.com/user-attachments/assets/f9813cbf-d2f9-49cc-838e-adeafea9d38d)

Click on 'Browse' and select the Virtio DVD

![win browse virtio](https://github.com/user-attachments/assets/33c2702b-64ee-4ddf-a7cd-137d20600c38)

Select amd64 and w11, or as appropriate

![win browse select this](https://github.com/user-attachments/assets/16a14f6f-5b02-4bb1-983c-e57987402447)

Click on the driver. In this screenshot 'viostor.inf' and then click install.  

![win browse select this](https://github.com/user-attachments/assets/92419df1-b66b-40cf-9b36-52a801b0042b)

Everything should then proceed:

![win-okay](https://github.com/user-attachments/assets/e3901646-0642-4234-a5fe-671bb3e374f3)

The other CDROM/DVD (ISO) will contain the spice guest msi's which should be installed.

![spice-msi](https://github.com/user-attachments/assets/88033ec7-a932-445c-a172-77b819d129e8)

## Hardware Record

qqX will record the virtual hardware that Windows uses in a log file.  Remember that Windows is proprietary software and has copy controls. The same rules as in hard metal hardware situations will still apply. If too much changes at once, then Windows will not load.

Make sure to update the hardware record, via the utils menu.  

In case of lock-out, use of an older snapshot may help. Or the use the hardware record as the basis of a [custom boot](https://github.com/TuxVinyards/qqX/wiki/Custom-Qemu-boot-parameters) file.