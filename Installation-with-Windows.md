Here, You will find  detailed instruction for installing PVcollib on a Windows environment.  
To use PVcollib, you will need:  
  * Last version of DevKitCol
  * Last version of PVcollib binaries  
  * An editor like Programmer's Notepad or Eclipse (if your PC is strong enough ;-))  

Additional sections below will cover others OS installation like Linux and Mac OS X.  

Good luck!  

## Installing PVcollib on Windows

### Step 1: Installing the toolchain

#### DevkitCol

The first thing you need to do to get you started is downloading the latest versions of DevkitCol and the tools that come with it. This is the core to all/most homebrew programs on the Colecovision, as it provides the C compiler and linker and various tools.  

You can find the latest release here: [devkitcol' latest release](https://github.com/alekmaul/pvcollib/releases/latest)  

Put it wherever you like – it doesn’t affect the compilation (you will only need to define it in your PATH), as long as you don’t extract it in a directory that contains spaces (eg, ‘**C:/colecodev/devkitcol**’ would be fine).  

#### Emulators  

Download emulators to test your homebrews and put them in the emulators directory (see unzipped devkitsnes, you will have the directory **C:/snesdev/emulators**).  

[bluemsx](http://www.bluemsx.com/)
[bluemsx fullpack from Emu-France] (http://www.emu-france.com/?wpfb_dl=2557)

[EmulTwo](https://github.com/alekmaul/pvcollib/tree/master/emulators/emultwo)

[ColEM](http://fms.komkon.org/ColEm/)

### Step 2: Installing the library PVcollib

Now download PVcollib library and unzip it in the same directory than your devkitSnes (eg, **C:/colecodev/pvcollib** would be fine). You don't need to have PVcollib source code to use it, only obj and rel files are needed.  

You can find the lastest release here: [pvcollib latest release](https://github.com/alekmaul/pvcollib/releases/latest)  

It is also recommended that you install **‘coleco examples’** (examples for PVCollib) and [Programmer's Notepad](http://www.pnotepad.org/download/) (an IDE), thought they don’t necessarily affect the functionality of PVcollib.

You can find the latest release here: [COLECO examples latest release](https://github.com/alekmaul/pvcollib/releases/latest)  

At the end, you must have something like that :  
```
  c:\colecodev
  .........\devkitcol
  .................\bin
  .................\include
  .........\emulators
  .........\pvsneslib
  ..................\template
  ..................\include
  ..................\lib
  .........\snes-examples
```

##### Let's start compiling with Programmer's Notepad

We will use the template example to test how our PVcollib library is installed. The template directory is shipped with PVcollib.  
