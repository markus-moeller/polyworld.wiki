Create folder C:\Qt4 and C:\Qt4\tools  

Download the source package from <https://download.qt.io/archive/qt/4.8/4.8.7/qt-everywhere-opensource-src-4.8.7.zip>  

Copy and unzip file to C:\Qt4  

Rename the folder qt-everywhere-opensource-src-4.8.7  to  qt-src-4.8.7  

We will use the compiler **MinGW 8.1.0, POSIX threads, SEH**  

Download the compiler from  
<https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/8.1.0/threads-posix/seh/x86_64-8.1.0-release-posix-seh-rt_v6-rev0.7z/download>  

Copy and unzip file to C:\Qt4\tools

Rename the folder mingw64  to  mingw810_64

To change the Makefiles for the installation, we need the tool  **fart**

Download it here: https://sourceforge.net/projects/fart-it/files/fart-it/1.99b/fart199b_win64.zip/download  

Copy and unzip file to C:\Qt4\tools  

Open a console window an change to folder C:\Qt4

Change the PATH variable for the building process  
    set PATH=C:\Qt\Qt4\tools\mingw810_64\bin;C:\Qt\Qt4\tools;C:\Windows\System32;C:\Windows\System32\Wbem    
