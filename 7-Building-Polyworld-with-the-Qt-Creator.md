Clone this repository  

Start the Qt Creator and open the project Polyworld.pro  

You need to configure the project. Select the Qt 4.8.7 kit  

**Sorry, the texts in the pictures are in German**


![OpenProject01](https://user-images.githubusercontent.com/2202235/229354795-3d331411-ad70-4723-bd93-047c18d50d41.png)

For the debug and release build we have to change the build directory

Click on 'Projects'

Change the path for 'Build directory'. The default setting is a stand-alone build directory for the so called 'Shadow build'.

We want to create an embedded directory ('build') in our project directory for both the release and debug build.


![OpenProject02](https://user-images.githubusercontent.com/2202235/229355128-ee1e060e-4356-4306-a99f-eafe8273184f.png)

![OpenProject03](https://user-images.githubusercontent.com/2202235/229355141-3b4440af-16a9-4f4c-9564-564bcf393505.png)

In order for the core utilities to be found, we need to configure the path in the project files.

Change to 'Edit'

Open both project files (app.pro and library.pro) and change the path. Note the somewhat strange path format.

![OpenProject04](https://user-images.githubusercontent.com/2202235/229355360-11585786-c459-4ac0-a233-6bf857d354c5.png)

![OpenProject05](https://user-images.githubusercontent.com/2202235/229355368-476ec361-f7e0-4118-953f-289f60590b64.png)

The project files also contain an include path to the header files for OpenGL.

    INCLUDEPATH += C:/Qt/Tools/mingw810_64/x86_64-w64-mingw32/include/GL  

Right click on Polyworld -> Build  

Create the folder .\lib

**If the build is successful, copy the liblibrary.a from _./build/src/library/debug_  or _./build/src/library/release_ to _./lib_**