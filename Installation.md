# Installation
## Download the software from GitHub
This installation procedure creates a Raspbian package using the files cloned from GitHub piradio6 repository. 
There are several files and scripts required to build the radiod package.  
You need to first download the Internet Radio package files from GitHub.  
See https://github.com/bobrathbone/piradio6 
* setup.sh – Script to set-up the build environment and execute build.sh
* build.sh – Run this to actually build the package (called from setup.sh).
* piradio – The package definition file which define the executables and other required files.
* piradio.preinst – This is the script that runs before the package files are installed.
* piradio.postinst – This is the script that runs after the package files are installed.
* piradio.postrm – This is the script that runs if the package is removed to run clean-up tasks.

To download files from GitHub run:

    cd
    git clone https://github.com/bobrathbone/piradio6

## Build the radiod Debian package
Run **setup.sh**. Do not use sudo. It only needs to be run once, thereafter it is only necessary to run **build.sh**.

    cd piradio6
    chmod +x *.sh
    ./setup.sh

Setup will install all of the necessary software build packages and finally calls the **build.sh** script

    dpkg-deb: building package 'radiod' in '../radiod_7.6_armhf.deb'.
    The package has been created.
    Attention, the package has been created in the current directory,
    not in ".." as indicated by the message above!
    Check using Lintian y/n: n

## Install the **radiod** Debian package
Now install the **radiod_7.8_armhf.deb** package with the following command:

    sudo dpkg -i radiod_7.8_armhf.deb

This will now install the **radiod** Debian package and invoke the interactive radio and audio configuration scripts.

