This page will guide you through all the required steps to compile the server core on Windows. We also have a [video tutorial](https://www.youtube.com/watch?v=dDQs1t5fZWo) on the subject for people who are not into reading.

### Required software:
- [Microsoft Visual Studio](https://www.visualstudio.com/vs/visual-studio-express/) ([click here for 2015](https://go.microsoft.com/fwlink/?LinkId=615448&clcid=0x409))
- [CMake](https://cmake.org/download/)
- [Git](https://git-scm.com/download/win)

Before you jump into it, you need to have the above programs already installed.

### Required dependencies:
- [ACE](http://download.dre.vanderbilt.edu/) ([click here for exact version used in the guide](https://github.com/DOCGroup/ACE_TAO/releases/tag/ACE%2BTAO-6_4_2)) You need file "ACE.zip" without any additional suffixes.
- [TBB](https://github.com/oneapi-src/oneTBB/releases/tag/2017_U3) ([click here for exact version used in the guide](https://github.com/oneapi-src/oneTBB/releases/tag/2017_U3))

There are also several required libraries on which the project depends. Go ahead and download the latest versions of those as well.

## 1. Installing ACE

Download the latest ACE micro release, then extract it to C:\ACE_wrappers
![](https://i.imgur.com/IDzJq2a.gif)

Now go into C:\ACE_wrappers\ace\, create a file named Config.h and paste this into it:
> #include "ace/config-win32.h"

![](https://i.imgur.com/Qcvimld.gif)

You can now open ACE_wrappers_vc14.sln and build the project with Visual Studio. Remember to switch the configuration to Release before pressing Build! If you wish to build for x64 then change the neighboring setting from Win32 to Win64.
![](https://i.imgur.com/FuGIrqB.gif)

If you do everything right, you will find files ACE.dll and ACE.lib in C:\ACE_wrappers\lib\ directory. 

## 2. Installing TBB

Download the latest TBB stable release and extract it to C:\tbb
![](https://i.imgur.com/YlKRJuS.gif)

## 3. Setting up the environment variables

In order to use the dependencies we just installed, you must add the path to your environmental variables.

Right click on My Computer -> Properties -> Advanced system settings -> Advanced -> Environment Variables -> New

![](https://i.imgur.com/oQrCpfR.gif)

Now type ACE_ROOT for a name and C:\ACE_wrappers\ for value. Do it again but this time type TBB_ROOT and C:\tbb\ instead.

## 4. Downloading the source code

To download the server code, first open the command prompt, then navigate to the folder you wish to download it in using the "cd" command to change directories. Once you are there type the following to clone the repository. For this tutorial lets assume you are cloning repository to "C:/vMangos/"

> cd C:/vMangos
> git clone -b development http://github.com/vmangos/core

This will make a local copy of the code which you can use to compile the server, but you cannot contribute back any fixes this way. If you wish to be able to make pull requests with your changes, then you need to fork the repository and make a new branch on your fork.

If you do that successfully, you should find directory C:/vMangos/core

## 5. Configuring the project with CMake

* 5.a. Once you have downloaded the source code, make a new folder named "build" next to the "core" folder. Both directories will be in C:/vMangos if you follow naming in this guide.
* 5.b. Open CMake. In the field "Where is the source code" write clone destination directory "C:/vMangos/core". On the screenshot it is C:/Users/Sunny/Desktop/Elysium/lastdev/server". In the field "Where to build the binaries:" write full path to "build" directory "C:/vMangos/build". On the screenshot is is "C:/Users/Sunny/Desktop/Elysium/lastdev/build".
* 5.c. Click on Configure and choose which version of Visual Studio you will be using. If you want to compile for x64 then select the Win64 version. You will see a bunch of settings show up. The only ones you need to worry about are "CMAKE_INSTALL_PREFIX" and "PREFIX". This is the directory in which the binary files will be copied once you build the project. In this tutorial it is "C:/vMangos/out".
* 5.d. If you make server first time, then mark option _USE_EXTRACTORS_. This option will include a project for map extraction to target solution. This tool will be used in next tutorial.
* 5.e. When all options are set, press Configure button again and finally on Generate.

![](https://i.imgur.com/PNP5bYT.gif)

You should now find the solution file inside the "build" folder "C:/vMangos/build/MaNGOS.sln". Directory "C:/vMangos/out" might not be created yet.

## 6. Building the server core

Go to "build" and open the "MaNGOS.sln" project in Visual Studio. The first thing you need to do after loading the solution file is to change the configuration to Release. Then simply right click on ALL_BUILD, press Build and wait.

![](https://i.imgur.com/FJg0maH.gif)

When it finishes building, right click on INSTALL and press build again. You will now find the compiled server binaries inside the install directory you specified when configuring with CMake.

Exact list of files in "C:/vMangos/out/" should be:
- dbghelp.dll
- libeay32.dll
- libmySQL.dll
- mangosd.conf.dist
- mangosd.exe
- realmd.conf.dist
- realmd.exe
- run-mangosd

If you enable option _USE_EXTRACTORS_ then this directory should also include:
- mapextractor.exe
- MoveMapGen.exe  
- vmap_assembler.exe
- vmapextractor.exe

Your next step is [Getting it working](https://github.com/vmangos/wiki/wiki/Getting-it-working)