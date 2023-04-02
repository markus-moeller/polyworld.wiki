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

Open a console window and change to folder C:\Qt4

Change the PATH variable for the building process  

    set PATH=C:\Qt4\tools\mingw810_64\bin;C:\Qt4\tools;C:\Windows\System32;C:\Windows\System32\Wbem    

Enter the folder C:\Qt4\qt-src-4.8.7  

Start configure  

    .\configure.exe -platform win32-g++ -opensource -debug-and-release -opengl desktop -no-native-gestures -no-phonon -nomake examples -nomake demos -no-dsp -no-vcproj -no-cetest -no-s60 -no-qt3support -no-openvg -no-webkit  

The build will be configured and qmake.exe is build  

**After configure has been finished, we need to make changes to some Makefiles**  

    in files
    .\src\xmlpatterns\Makefile.Release  
    .\src\xmlpatterns\Makefile.Debug  

    add -fpermissive zu CLAGS and CXXFLAGS  

    in files
    .\src\script\Makefile.Release  
    .\src\script\Makefile.Debug  
    .\src\plugins\accessible\widgets\Makefile.Release  
    .\src\plugins\accessible\widgets\Makefile.Debug  

    add -std=gnu90 -fpermissive to CFLAGS  
    add -std=gnu++98 -fpermissive to CXXFLAGS  

Start the build:  mingw32-make  

Depending on the performance of the computer, building can take approx. 60 - 90 minutes.  

Before we kann start the installation process, we have to change the Makefiles  

    set INSTALL_ROOT=  

    fart -c -i -r Makefile* $(INSTALL_ROOT)\Qt4\qt-src-4.8.7 $(INSTALL_ROOT)\Qt\4.8.7  

**Please note that after  _INSTALL_ROOT=_  must not be any character, not even a blank.**  

Start the installation:  mingw32-make install  

After it has finished, you should find the folder C:\Qt\4.8.7  

**Copy the compiler folder C:\Qt4\tools\mingw810_64  to  C:\Qt\Tools**  

Create the file **qt.conf** in C:\Qt\4.8.7\bin  

Add the following content  

    [Paths]
    Prefix=..
    Translations = translations  


**In the Release section you can download a fully prepared package.**