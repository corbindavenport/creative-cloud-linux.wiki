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