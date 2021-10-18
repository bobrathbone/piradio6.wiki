# Installation
## Download the software from GitHub
This installation procedure creates a Raspbian package using the file cloned from GitHub. 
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

`cd`

`git clone https://github.com/bobrathbone/piradio6`



Run setup.sh. Do not use sudo. It only needs to be run once, thereafter it is only necessary to run build.sh.

`cd piradio6`

`./setup.sh`



Note: Most build warnings can be ignored but you should check if these can be easily corrected. Any errors should be corrected.
