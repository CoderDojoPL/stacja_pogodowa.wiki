Because preparing whole OS it is little hard way, we created Image of SD-Card with everything we need.

We use image_writer, which is GUI for dd command. In Programy | System - Gtk DiskDump

![GTK Disk Dump](https://github.com/CoderDojoPL/stacja_pogodowa/blob/master/screenshots/gdiskdump.png)


Of course, as usually in UNIX systems, there is easier way ;-) CLI:

Just use a command:

`sudo dd if=/path/to/file.img of=/dev/sdX`

Where /dev/sdX is your SD-Card.

Source information in file system_image/readme.txt