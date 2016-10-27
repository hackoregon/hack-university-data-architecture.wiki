For those of you with Linux laptops, I'm building scripts to automate the setup process for those who want to work with the native tools. I've been using Linux workstations / laptops for 15 years, so I've pretty much seen everything that can break.

The scripts live in the repository <https://github.com/hackoregon/linux-laptop-setup>. They're modular; you only need to install packages if you're going to use them, although it won't hurt anything if you want to install them all.

1. Which Linux? As of this writing, 2016-10-26, it's looking like we'll be using 64-bit Ubuntu 16.04.1 LTS "Xenial Xerus" for servers. So if you plan to get involved in the server side of development, I recommend using either one of the Ubuntu 16.04.1 64-bit desktops or 64-bit Linux Mint 18 "Sarah". I've switched my workstation and Linux laptop to Linux Mint 18, and that's where I developed the scripts.

    If you only have a 32-bit machine or want to run another Linux distro, don't worry. Just file an issue at https://github.com/hackoregon/linux-laptop-setup/issues/new and I'll port the scripts to it. I can make a virtual machine from almost any Linux install media out there, although you'll probably want to stick with the more popular ones.

2. Assuming you have a 64-bit Ubuntu 16.04.1 LTS or Linux Mint 18 install, download and unpack <https://github.com/hackoregon/linux-laptop-setup/archive/master.zip>. This will create a directory `linux-laptop-setup-master`.

3. Open a terminal and `cd` into the directory.

4. Type `./1core`. This will install a few core utilities, including `git` and `vim`. 

5. As I noted above, the scripts are modular - you only need to install what you're going to use. Roughly, by task:
    * Data science: Install the `jupyter` package by typing `./jupyter`. This will create a Jupyter notebook Python 3 virtualenv. To run it, type
        ```
        workon jupyter
        jupyter notebook
        ```

        A browser will open with the Jupyter notebook web app.