1st)
SystemV-based init distributions (at-hand of an Debian-8.10 system):
This is very simple, as it is also described in the official Debian pages.
See:
https://wiki.debian.org/ZRam

Hint:
Integration into a systemv-init based dist is very simple and can be done step-by-step as described here.
By changing the 'Fraction=' factor you can influence the size of your zram-pages.

2nd)
SystemD-based init distributions (like Debian-9 and above):
On these kind of system in my eyes a ZRAM integration is much more, not difficult, but uncomfortable:

There are two parts to be taken into account:
ONE, the belonging script itself is stored in '/usr/bin/';
TWO, there has to be a 'service' file created to get ZRAM started without any effort.
We will do the steps as described from Novaspirit ( at-hand on a RasPi):
See:
https://github.com/novaspirit/rpi_zram

The steps, explained are:
Get the script and store it in '/usr/bin/'.

Make this new script executable; unless described there, I would suggest not to give everyone those executable rights.
I suggest to do a 'chmod660 /usr/bin/zram.sh'.

Now, create the service definitions for zram to get up and running after next reboot.
Here, I suggest, since this one was ment for the RasPi, to let the log file be wwritten into your user's home directory. So change it to the relevant one.

Here I also suggest to not give the executable rights to the rest of the world:
'chmod640 /lib/systemd/system/zram.service'.

Do a reboot and with 'sudo demesg | grep -i swap' you will see if zswap is running and you will also see if ZRAM is setup correctly and running. Also, you should see a higer value for your swap-space in the 'top' command. 'df -h' will show you also.