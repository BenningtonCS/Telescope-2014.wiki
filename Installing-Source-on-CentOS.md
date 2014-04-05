These instructions were made using CentOS release 6.5 with kernel version:

```shell
$ uname -r
2.6.32-431.el6.x86_64
```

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

From a clean install of CentOS, you will be missing some of the packages needed to run the software. Before you do this though, you need to add your profile to the sudoers file, if you do not already have sudo permissions. To do this:

```shell
$ su
$ gedit /etc/sudoers
```







