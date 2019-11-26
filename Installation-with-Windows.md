Here, You will find  detailed instruction for installing PVcollib on a Windows environment.  
To use PVcollib, you will need:  
  * Last version of DevKitcol
  * Last version of PVcollib binaries  
  * An editor like Programmer's Notepad or Eclipse (if your PC is strong enough ;-))  

Additional sections below will cover others OS installation like Linux and Mac OS X.  

Good luck!  

## Installing PVcollib on Windows

### Step 1: Installing the toolchain

#### Devkitcol

The first thing you need to do to get you started is downloading the latest versions of Devkitcol and the tools that come with it. This is the core to all/most homebrew programs on the Colecovision, as it provides the C compiler and linker and various tools.  

You can find the latest release here: [devkitcol' latest release](https://github.com/alekmaul/pvcollib/releases/latest)  

Put it wherever you like – it doesn’t affect the compilation (you will only need to define it in your PATH), as long as you don’t extract it in a directory that contains spaces (eg, ‘**C:/colecodev/devkitcol**’ would be fine).  

#### Msys

Download **msys** to use Unix like environment and extract it in your coleco directory. (eg, **C:\colecodev\** would be fine). You will have a subdirectory name **msys** with all msys distribution in it.  

[msys 1.0.17](http://www.portabledev.com/download/11/)

Msys needs to be added to Windows Path because lots of msys binary files are needed when we are going to compile.  

To add the **msys\bin** directory to your PATH environment variable (eg,  you will add  **c:\colecodev\msys\bin** in our example).  
I'm French with a Windows 7 computer, so the name will not reflect your exact configuration. The goal is to have the Windows Path text box to add the msys/bin directory. Do a Right Click on "Ordinateur" icon, choose "Paramètres système avancés" and then, click on "Variables d'environnement" button.  

![Path](http://www.portabledev.com/wp-content/uploads/2018/02/pn_tools_04.jpg)

Choose the Path entry to add **c:\colecodev\msys\bin** at the end of the line.  

![Path2](https://www.portabledev.com/wp-content/uploads/2019/11/pn_tools06.png)

#### Emulators  

Download emulators to test your homebrews and put them in the emulators directory (see unzipped devkitcol, you will have the directory **C:/colecodev/emulators**).  

[bluemsx](http://www.bluemsx.com/)

[bluemsx Fullpack from Emu-France](http://www.emu-france.com/?wpfb_dl=2557)

[EmulTwo](https://github.com/alekmaul/pvcollib/tree/master/emulators/emultwo)

[ColEM](http://fms.komkon.org/ColEm/)

### Step 2: Installing the library PVcollib

Now download PVcollib library and unzip it in the same directory than your devkitcol (eg, **C:/colecodev/pvcollib** would be fine). You don't need to have PVcollib source code to use it, only lib and rel files are needed in **lib** directory.  

You can find the lastest release here: [pvcollib latest release](https://github.com/alekmaul/pvcollib/releases/latest)  

It is also recommended that you install **‘coleco examples’** (examples for PVCollib) and [Programmer's Notepad](http://www.pnotepad.org/download/) (an IDE), thought they don’t necessarily affect the functionality of PVcollib.

You can find the latest release here: [Coleco examples latest release](https://github.com/alekmaul/pvcollib/releases/latest)  

At the end, you must have something like that :  
```
  c:\colecodev
  .........\coleco-examples
  .........\devkitcol
  .................\bin
  .................\include
  .................\lib
  .................\tools
  .................col_rules
  .........\emulators
  .........\include
  .........\lib
```

##### Let's start compiling with Programmer's Notepad

We will use the hello world example to test how our PVcollib library is installed. The helloworld directory is shipped with PVcollib examples.  
