

On virtualbox you have to install "Guest Additions". There is no need to set a resolution via Ubuntu settings. With your guest window in the foreground select from the top menu:

`VirtualBox -> Devices -> Insert Guest Additions CD image`

In Ubuntu open a terminal, navigate to cd folder (usually /media/VBOXADDITIONS*) and run

`sudo sh ./VBoxLinuxAdditions.run`

Note that you should have a working compiler gcc/g++
