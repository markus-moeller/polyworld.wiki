Polyworld needs the GNU Scientific Library (GSL). We want to build it with the MinGW 8.1.0 compiler.  

Download the latest version from  <https://mirror.ibcp.fr/pub/gnu/gsl/gsl-latest.tar.gz>  

Untar it in the folder of your choice

For building we need a **bash shell**. If you have git installed, you can use the bash shell from git.  

Otherwise install MSYS2 without any compiler.  

Open the bash shell  

Change into the GSL source folder (here it is /D/Download/Source/gsl-2.7.1)

    export PATH=/C/Qt/Tools/mingw810_64/bin:/usr/local/bin:/usr/bin:/bin:/c/Windows/System32:/c/Windows:/c/Windows/System32/Wbem:/usr/bin/site_perl:/usr/bin/vendor_perl:/usr/bin/core_perl  

    mkdir installdir  

    ./configure --prefix=/D/Download/Source/gsl-2.7.1/installdir MAKE="mingw32-make"  

    mingw32-make  

    mingw32-make install  
 