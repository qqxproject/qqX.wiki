## Guest Installation

Creating Windows Virtual Machines is fairly straightforward but quirks can appear from time to time, either from upstream code changes at Quickemu or from server changes at Microsoft.

@ Mar 11 2025 an issue with the **Windows installer sequence** came to the fore, also on the Discord forum.

Although qqX tests had shown Windows to both download and run, this long standing [Quickemu problem](https://github.com/quickemu-project/quickemu/issues/1475) had unfortunately been simmering on the issue lists since back in October. It is an impossible task to track every single option and permutation. If you are experiencing continued upstream issues, please do report them ....

@ Mar 13 a qqX downstream fix has now been implemented.

## Downloader

qqX still offers Windows downloads that are not available upstream. Changes to the 'editions' code in early 2025 did help but they are not complete.

Version 1.12 introduced **download resuming**. This will work with Microsoft and can be very useful if you have an poor internet connection. You will are only allowed one (or two?) resumes per time-out session but you should still be able to eventually download everything.


![win-dl-select](https://github.com/user-attachments/assets/f59f5873-207f-4dc6-8dbb-6d2603280334)


![windows dl qqX](https://github.com/user-attachments/assets/8a189902-e1ed-4eba-ab4a-916ebaae43f2)

## Installer

qqX is auto-set to load the Windows installer in verbose mode and with the Boot manager enabled.  This is just-in-case of unforeseen changes and to help problem solve easily.

After the 'Press any key' screen, if everything is okay, you should be asked to confirm a language:

![win-install-lang](https://github.com/user-attachments/assets/ee5d6257-967c-42e9-a2fb-7caa97ee3fe1)

This will take you to 'location' screen where will need to click on the blue 'find hardware' text link:

![win-hw-select](https://github.com/user-attachments/assets/f9813cbf-d2f9-49cc-838e-adeafea9d38d)

