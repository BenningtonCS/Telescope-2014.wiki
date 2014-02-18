**Note that these instructions were written for Ubuntu 12.10**

### Library installation

*To install the gtk+-2.0 library and libusb-1.0 library:*

In the command line, type:

`sudo apt-get install libusb-1.0-0-dev`

`sudo apt-get install libspice-client-gtk-2.0-dev`

If these commands result in an error being thrown (as it was when we first tried to get the libraries), type `apt-get update`. This fixed the problem in class, and may help if your `apt-get` is out-of-date.

Breaking down the above commands -

`sudo` is used to give the user super user privilege which allows you to make dire changes to your computer if you so choose. Using the sudo command will require you to input your password, which it will ask for once the command is run. Because we're installing new software, we need to use sudo.

`apt-get` is a software repository which is used on debian based distributions of linux (although Ubuntu is no longer debian based, it used to be and so still uses `apt-get`). Other software repositories include `zypper` (used by openSUSE), and `pacman` (used by arch). The software repos give you the ability to download software from the command line without having to search the internet to find the program you want to use.

The `install` part of the command is specific to `apt-get`. When using `apt-get`, you have to specify if you want to `install` a program, `remove` a program, or something else. Next, you specify the name of the program to be installed (or removed).

`libusb-1.0-0-dev` and `libspice-client-gtk-2.0-dev` are the names of the libraries we want to use to compile the programs. They were found by searching the `apt-get` repository by using the commands `apt-cache search libusb` and `apt-cache search gtk-2.0`.

### Getting the MIT Haystack Code

Now that the libraries are installed, we can download and (try) to compile the code.

Download 'SRC Source Code ver 3' from the [website](http://www.haystack.mit.edu/edu/undergrad/srt/).

This should now be saved in your Downloads folder.

### Extracting the file

For the next set of instructions, I'm assuming you're using ubuntu. If you're not and you get stuck, come talk to me (Brendon) and I'll help you out.

Open the terminal by pressing `ctrl` + `alt` + `t` 

Start off by typing `ls`. This will show all of your files in your current directory. 

Move into `Downloads`. This can be done by typing `cd Downloads` (cd stands for 'change directory')

Once you're in Downloads, you can use `ls` to look at what files and directories you have in there. The should be a red, bolded file called `newsrtsource_ver3.tar.gz`. This is the file you downloaded from the internet. 

The file is compressed using tar. You can extract it using the command:

`tar xvf newsrtsource_ver3.tar.gz`

Like `install` was specific to `apt-get`, the flags `xvf` are specific to `tar`. There are actually three flags in this case:

`x` informs the program that we want to eXtract a file

`v` puts it into Verbose mode. This can be helpful so you can make sure that the file is actually being extracted.

Finally, `f` signifies the that next word in the command is the name of the File to be extracted. In this case, it's newsrtsource_ver3.tar.gz.

Once the file has been extracted, there should be a directory called srtnver3. You can check to make sure that it has been created by using `ls`. 

### Moving the code

For ease of future use, let's move that file out of the Downloads directory and into our own. 

Take a step back out of the Downloads directory: `cd ..`

The `..` signifies that you're moving up to the previous directory (parent directory).

Make a new directory by using the command `mkdir [name of directory]`. 

In this case: `mkdir radio`

Now move the the code from Downloads and into radio: `mv Downloads/srtnver3 radio`

cd into srtnver3 in the radio directory: `cd radio/srtnver3`

You can use `ls` to take a look at all of the files there.

### Compiling the code

Then, to compile the code, run `./srtnmake`

This tells the computer that in this directory (`.` is the current directory. If you try to cd into ., you will stay where you are), run the program srtnmake. It will now try to compile, and you will now be stuck along with the rest of us.

Congratulations, you're using linux. Here's a [cheat sheet](http://4.bp.blogspot.com/_RjggmC4P4b0/S87StPOX5hI/AAAAAAAAAko/vXnyG4-5WFc/s1600/fwunixref1.png) for making your time easier.