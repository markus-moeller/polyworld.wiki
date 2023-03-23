Polyworld creates the directory 'run' and some subfolders and files.  
For this, the function system() is called, which invokes command line programmes (cp, mkdir, cat, make).  
For Windows we need the GNU tools to be able to take over the calls of the function system() (almost) unchanged.  

Pre-build tools for Windows can be downloaded from <https://sourceforge.net/projects/gnuwin32/files/coreutils/5.3.0/coreutils-5.3.0-bin.zip/download>  

Copy and unzip the file to a folder of your choice (e.g. C:\mingw)  

We have to set the path to the core utilities later for the build process
