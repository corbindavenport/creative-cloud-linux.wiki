## Install error at 3%

If the installer fails at 3%, it's because of [a security feature](https://askubuntu.com/questions/146160/what-is-the-ptrace-scope-workaround-for-wine-programs-and-are-there-any-risks) included in Ubuntu 10.10 and later (and possibly other distributions). To make a permanent exception for the Creative Cloud script, run this:
```
sudo apt-get install libcap2-bin
sudo setcap cap_sys_ptrace=eip ~/.PlayOnLinux/wine/linux-x86/2.17-staging/bin/wineserver
sudo setcap cap_sys_ptrace=eip ~/.PlayOnLinux/wine/linux-x86/2.17-staging/bin/wine-preloader
```
This will keep the security feature enabled for everything except the specific Wine version used by the Creative Cloud script. If you run the installer again, it should now work. Thanks to @officermeraz for [pointing this out](https://github.com/corbindavenport/creative-cloud-linux/issues/7).

## Video memory size warnings

If you get warnings from Photoshop or other applications about video memory, open PlayOnLinux and go to Configure > Display > Video memory size.

## Photoshop graphics bugs

If Photoshop has graphical errors (ghosting, not displaying properly, etc), there's a setting you can try.

![](https://i.imgur.com/Y2pF7Q5.png)

In the Photoshop preferences, go to Performance > Graphics Processor Settings > Uncheck the "Use Graphics Processor."

## Keyring error

You may see this error in the log while running the installer on Ubuntu 64-bit:
```
couldn't load module: /usr/lib/i386-linux-gnu/pkcs11/gnome-keyring-pkcs11.so
```
If so, open a Terminal and run this command:
```
sudo apt-get install libp11-kit-gnome-keyring:i386
```
Then try running the installer again.

## Libdev error

The installer could also crash because you're missing the libdev0 library. See [this page](http://gamblisfx.com/how-to-solve-missing-libudev-so-0-library-on-ubuntu-16-04/) for installation instructions.