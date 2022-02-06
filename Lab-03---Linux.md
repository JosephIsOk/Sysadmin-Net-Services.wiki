## Brief Description

For this lab, we configured an operating system called CentOS which is open source. We also (surprise surprise) learned a few helpful commands on Linux. 

## SUDO Command

* When trying to install something/executing a command that requires special permissions, one way to elevate this is by typing `sudo` before the command. This temporarily gives you admin permissions (i.e. you have privileges for 1 command before dropping you back down to a regular user (they may ask for you password though so be prepared for that)).

Here's an example of sudo being used (credit: CC)

![2](https://user-images.githubusercontent.com/70912131/152691781-802127d6-1a4d-492b-8bdd-f65f70a8dd09.png)

## MAN HIER, Directory, and File Related Commands

This command is your new best friend. Not only does it list out a bunch of other directories (that you'll probably end up using in the near future) but it ALSO EXPLAINS THEIR PURPOSE/WHAT THEY'RE MEANT FOR! In order for this command to work (at least in my case), you need to make sure you're in the right directory. Use the command `cd` to change directory. 

* Example: `cd home` brings you to your home directory

If you want to see a list of files in the directory, simply type `ls` .

* `ls -a` Shows ALL of the files (both ones that are visible as well as ones that are hidden).

* `rm [file_name]` Removes a file that you want gone from the directory

* `cat [file_name]` Shows the contents within the file.

## YUM Related Commands

"yum" is essentially used whenever you're dealing with package installation(s).

* `yum list installed` shows a list of installed packages.

* `yum info [package_name]` gives you a description of the installed package (pretty helpful if you have no idea on what the purpose is for that said package).

## Issues

Weirdly enough, the main issue I encountered was figuring out how to clear bash history. I thought for awhile that it was just `-c` but that command wasn't found at all. Eventually I gave in and decided to ask one of my friends. Apparently you're supposed to have "history" before the -c. It should look something like this: `history -c`



