These instructions were made using CentOS release 6.5 with kernel version:

```shell
$ uname -r
2.6.32-431.el6.x86_64
```

on a machine with an AMD processor.

# MIT Haystack Observatory SRT

The MIT Haystack Observatory SRT [website](http://www.haystack.mit.edu/edu/undergrad/srt) includes the manuals, documentation, and program code. The code base we are looking at, SRT Source Code ver 3, can be found [here](http://www.haystack.mit.edu/edu/undergrad/srt/newsrtsource_ver3.tar.gz).

## Getting the Source Code

From the website, linked above, or the download link provided, download the srtnver3 source files from the MIT Haystack website. Once the download is complete, the gzipped tarball should be in your Downloads directory, `~/Downloads/newsrtsource_ver3.tar.gz`.

```shell
$ cd Downloads
$ tar xzvf newsrtsource_ver4.tar.gz
```

If you want to move the source code out of the Downloads directory, and into the Home directory, for example:

```shell
$ mv srtnver3 ~
$ cd ~
```

## Getting project dependencies

From a clean install of CentOS, you will be missing some of the packages needed to run the software. 

#### Getting `sudo` permissions

Before you do this though, you need to add your profile to the sudoers file, if you do not already have sudo permissions. To do this:

```shell
$ su
$ chmod +w /etc/sudoers
$ gedit /etc/sudoers
```

Down by the bottom of the file will be the line:

```
## Allow root to run any commands anywhere
root    ALL=(ALL)    ALL
```

Below this add the line "<username>    ALL=(ALL)    ALL", where <username> is the username logged in to the computer, in our case 'radio telescope'


```
## Allow root to run any commands anywhere
root    ALL=(ALL)    ALL
radiotelescope    ALL=(ALL)    ALL
```

Save the file and exit gedit, then in the terminal, type `exit` to return to your user status:

```shell
[root@localhost radiotelescope]# exit
exit
[radiotelescope@localhost ~]$
```

Now your user account should have sudo permission, so we can now install package dependencies.

#### Getting dependencies

The packages needed are gtk+2, gcc, and libusb. These can be acquired using the CentOS package manager, `yum`:

```shell
$ sudo yum install gtk2-devel gcc libusb1-devel
```

If successful, you should now have all the packages you need to run the software.

## Compiling and running

Now, move into the srtnver3 directory

```shell
$ cd ~/srtnver3
```

and run `srtnmake`:

```shell
$ ./srtnmake
```

This should complete successfully, but may show some warning messages. Now, to run the software:

```shell
$ ./srtn
```

### Running with unsimulated dongle

To run with the dongle, receiver simulation must be turned off. To do this, simply

```shell
$ gedit srt.cat
```

In the edit window, find the line that says 

```
SIMULATE RECEIVER
```

and change it to

```
*SIMULATE RECEIVER
```

Save the file and exit gedit. Now, we can run srtn using the dongle with

```shell
$ sudo ./srtn
```

And it should work!

_NOTE_: Notice how before to run, it was just `./srtn` and this time it is `sudo ./srtn`. If you try `./srtn` after enabling the dongle you will get a message similar to:

```shell
$ ./srtn
Found 1 device(s)
  0:  ,   SN:  ?????
Using device 0: ezcap USB 2.0 DVB-T/DAB/FM dongle
usb_open error -3
Please fix the device permissions, e.g. by installing the udev rules file rtl-sdr.rules
Failed to open rtlsdr device #0.
```

As we see above, it is possible to run srtn without sudo, but to do so, we must do a little extra work in installing the provided udev rules. **A guide to installing the udev rules will be added later.**


### Running with unsimulated controller/rotator

To run with the controller/rotator, antenna simulation must be turned off. To do this, simply

```shell
$ gedit srt.cat
```

In the edit window, find the line that says 

```
SIMULATE ANTENNA
```

and change it to

```
*SIMULATE ANTENNA
```

Save the file and exit gedit. Now, we can run srtn using the controller/rotator with

```shell
$ sudo ./srtn
```

To test that the rotator works, try manually changing the az or el in-program using the 'azel' button.
(Note: If the the rotator motion is moving in a direction you do not want it to go, you can press the 'S' button on the controller to stop movement.)

If you are unable to run the program successfully, look at the [controller setup](https://github.com/BenningtonCS/Telescope-2014/wiki/Rot2Prog-Controller-Setup) page to troubleshoot and make sure the controller was set up correctly.

