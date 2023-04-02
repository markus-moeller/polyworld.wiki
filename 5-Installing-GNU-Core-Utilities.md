Polyworld creates the directory 'run' and some subfolders and files.  
For this, the function system() is called, which invokes command line programmes (cp, mkdir, cat, make).  
For Windows we need the GNU tools to be able to take over the calls of the function system() (almost) unchanged.  

Pre-build tools for Windows can be downloaded from <https://sourceforge.net/projects/gnuwin32/files/coreutils/5.3.0/coreutils-5.3.0-bin.zip/download>  

Copy and unzip the file to a folder of your choice (e.g. C:\mingw)  

We have to set the path to the core utilities later for the build process  

The executables needed two DLL files: libiconv2.dll and libintl3.dll  

You can download them here:  
  <https://sourceforge.net/projects/gnuwin32/files/libintl/0.14.4/libintl-0.14.4-bin.zip/download>  
  <https://sourceforge.net/projects/gnuwin32/files/libiconv/1.9.2-1/libiconv-1.9.2-1-bin.zip/download>  

Copy the DLL files to the bin folder of your core utilities installation  

**Copy** the tool **mingw32-make.exe** from the compiler C:\Qt\Tools\mingw810_64\bin **to the core utilities folder** (e.g. C:\mingw\coreutils-5.3.0\bin) and **rename mingw32-make.exe to make.exe**

**In the Release section you can download a fully prepared package.**
