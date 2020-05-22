There are a number of programs and tools you need to install before being able to compile and write a program for your 3DS. All programs mentioned are free to use and largely open source.

## Setting up your PC (Windows/Linux)
### 1: Install devkitPro.
Firstly, you must download the devkitPro collection of toolchains. A tutorial on how to do so for your specific device can be found [here](https://devkitpro.org/wiki/Getting_Started). You need only install the essentials and the 3ds-dev kit for the  purposes of this tutorial. If you have any problems, the devkitPro forums are located [here](https://devkitpro.org/). Your install of devkitPro includes the libraries we will use during this tutorial.

### 2: Get a decent IDE to suit your needs.
You need a development environment in which to write your code. I assume you already have one, but if not, you can use [Notepad++](https://notepad-plus-plus.org/downloads/) or [Code::Blocks](http://www.codeblocks.org/), among many other free alternatives. It doesn't matter what you use, as long as it supports C/C++ and you find it intuitive to use.

### 3: Create your project folder.
Thirdly, you need to set up your project folder. I typically put this in my C:/ folder, but it can go anywhere. Make sure there are **no spaces in the path at all**, as devkitPro can be finnicky with this. i.e., `C:\my3dsGame\myGame` is fine, but `C:\my 3ds Game\myGame` may cause issues in the future, so avoid it! Go ahead and copy [this template](https://github.com/devkitPro/3ds-examples/tree/master/templates/application) into your project folder. This is essential. Try not to edit it -- I'll explain what everything does later on.

## Compiling source code
To compile your source code after editing, you must use the make utility within your terminal.

1. Open a terminal/Command Prompt window.
2. Navigate to your project directory where the code is saved, e.g. `cd C:/folder/where/your/project/lives`
3. Execute the `make` command. 

The compiled project will be within the final folder within the path you specified up there. The compiled code will have the same name as the folder the files were in unless specified otherwise.


## Testing your code
### On your PC
You ideally want to be able to test your code on a 3DS-like environment. I say this section is optional but it isn't, really. I test all code on a free, open-source 3DS emulator called [Citra](https://citra-emu.org/). As we are only running our own code on it, it is legal to use. We will only be running `.3dsx` files on Citra, so no extra configuration is required. 
### On a 3DS system
We are able to run our code on a 3DS system if we do so wish by installing custom firmware. This can be achieved in a variety of ways, depending on the firmware version and model of your device. You're best off using [3ds.hacks.guide](https://3ds.hacks.guide/) to pick the right method for you. **Do not follow any video tutorials or tutorials found elsewhere on the web.** 3ds.hacks.guide is the most reputable site for allowing homebrew software to run on your 3DS. Be very careful with this -- though, of course, it is always cool to get your program running on an actual system! You'll also need an SD card to copy your program onto; the one that came with your system will do fine.
