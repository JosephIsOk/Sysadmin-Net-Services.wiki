## Helpful Commands

* `useradd (name)` - adds user to the server

* `passwd (name)` - assigns a password for said user

* `groupadd (name)` - adds a group to the server

* `usermod -aG (group name) (user)` - adds user to specified group

As root, it's easy to bypass a lot of things. One of them being signing as a different user. For example:

* `su - (user)` - signs you in as the specified user.

* `exit` - signs you out (if you're already signed in as a user)

* `chgrp (group name) (directory)` - Assigns group to specified directory

* `> (filename.txt)` - Quickest way to create a file

* `ls -l (directory)` - Lists out permissions for that directory ((user) read write execute (group) read write execute (other) read write execute).

* `mv (filename.txt) (directory)` - Moves file to specified directory.

* `rm (filename.txt)` - Removes a file (Note: Be sure you're in the directory that has the file you want to remove. To get to the said directory, simply type `cd (directory name)`

Bit hard explaining this portion of the code so I'm going to refer to an article that covers pretty much how `chmod` works:

[Click Here](https://www.geeksforgeeks.org/chmod-command-linux/)