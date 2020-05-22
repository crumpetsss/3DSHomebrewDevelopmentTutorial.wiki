## Introduction

In Chapter 0, we began a project folder and inserted a project template into it. Now, what does that template do exactly? I'll step through the code, section by section. This is very detailed, so study is recommended mainly for absolute beginners. If you have already done some game development before, you can skim read this -- a lot of it is explanation and exploration of terms in order to encourage wider learning. 

## main.c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <3ds.h>
    
This allows for the necessary libraries to be included within the file. 

    int main(int argc,char* argv[]) 
    {
	    gfxInitDefault();
	    
Anything with the word GFX in is referring to the use and manipulation of the two LCD screens contained on the console. gfxInitDefault() initializes the screens' framebuffers with default parameters. Essentially, framebuffers are a type of data structure, wherein memory resources are organised in a way that allows for efficient image rendering. Later on, you'll free these framebuffers to help with memory.

    consoleInit(GFX_TOP, NULL);

Here, we initialise the console upon which text, such as debug statements, can be printed. It acts very much like the command line on your PC. The first parameter, GFX_TOP, tells the computer that you want to use the top screen as the console. The second parameter contains a pointer to the console data you want to initialise. In this case, we use NULL, meaning that the console's default console will be used. This means that the printConsole struct is used, which can be found in libctru's [console.h](https://smealum.github.io/ctrulib/console_8h.html). 
If you wanted to, you could make an entire game in ASCII using only the console, no graphics required!

    printf("Hello, world!\n");

This prints the text 'Hello, world!' followed by a newline to the console in the default system font. If you wanted, you could change this to whatever you like. We print the statement here and not in the main while loop because otherwise, it'd print over and over again until the program was terminated. If we did it before consoleInit(), there would be nowhere for it to print to! 

There is something cool you can do here: move the text to be printed elsewhere (thrilling, I know). By putting the escape sequence “\x1b[a;yH” in front of the text within the print statement, you can choose which row and column to print to. This is done by replacing _a_ with the row you want the text to begin in, and y with the column. The values start at 1. Essentially, this escape sequence moves the cursor to the y, x coordinates. For future reference, the top screen is 30x50 and the bottom screen is 30x40.

    // Main loop
    while (aptMainLoop()) 
    {

Here, the main loop begins. aptMainLoop() processes the current APT status, returning whether the program should continue running. If it decides that the program should keep running, the code is executed again. You get while loops, right? 

    gspWaitForVBlank();

Here, we wait for the screen to draw the last vertical line of pixels before the beginning of the next frame. This short frame of time allows for the 3DS to run any code wherein the display or graphics are modified within the framebuffer. This allows for the image to be updated within the video display memory. 

    gfxSwapBuffers();

Calling gfxSwapBuffers() swaps out the frame buffers and updates the gsp state. This allows us to begin rendering on the LCD screen! There is a lot of setup to get to this point, I know.

    hidScanInput();
This is a cool bit of the code. HID stands for human input device. In the case of the 3DS, the HID are the buttons and the touch screen. hidScanInput() scans all of the HIDs to determine their state; that is, whether they are active or not. A full list of buttons scanned can be found [in the libctru documentation](https://smealum.github.io/ctrulib/hid_8h.html#abbbf0e1f3a79a75e459e19f85a66bee6) under the header 'Enumerations'.

    u32 kDown = hidKeysDown();
The u32 here stands for an unsigned 32-bit integer, meaning it is always non-negative. It also means it is a big number. hidKeysDown() itself returns a bitmask of buttons which have been newly pressed this frame -- this does not include held buttons. What is a bitmask? A bitmask is a set of data that can be used in bitwise operations. This doesn't really matter for what we are doing, but it is interesting: a bitwise operation is any operation that operates on binary digits or bit patterns at the teensy tiny level of their individual bits.

    if (kDown & KEY_START)
    {
	    break; // break in order to return to hbmenu
    }

Here, we use the value obtained in kDown. This comparison is basically saying, "if a new key has been pressed and that key is the start key, then execute this loop". The reason we can use KEY_START when we have not defined it previously is because kDown can have individual button values extracted from it using binary AND. If you were to change KEY_START to KEY_DOWN, for example, then this loop would be executed when the down button is pressed. 

Breaking out of the program kicks you out to the homebrew menu. We break within this loop as an alternative to pressing the Home button because the Home button is pretty janky within homebrew applications due to some restrictions. It's okay, though, because this works just fine for what we're doing.

    gfxExit();
This terminates the gsp service and also frees the framebuffers. This needs to be done when the program is over. 


    return 0;
    
    }
... And we're done with main.c! It's very important that you get your head around these concepts for later topics, but don't worry too much if you don't get it right away. We'll build on many of these functions and ideas in the coming chapters, which will remain largely console-based for ease of learning as of course, there is less to break. Don't get discouraged by this being so long -- once you understand what's going on, it is really quite simple.

In the next chapter, we will discuss the makefile. This is, of course, a very fun experience. 


# Exercises
Here are some optional exercises to flex them coding muscles. These are just ideas -- do what you want with the code to help you understand. These are all doable with what you learnt in this chapter.

1. Change the console window to the bottom window. 

<details>
  <summary>Answer</summary>
  
Change `consoleInit(GFX_TOP, NULL);` to `consoleInit(GFX_BOTTOM, NULL);`
</details>

2. Change the text being printed to the console to say 'Hello 3DS Homebrew!'.  
<details>
  <summary>Answer</summary>
  
Change `printf("Hello, world!\n");` to `printf("Hello 3DS Homebrew!\n");`
</details>
3. Print the text to different coordinates, using the escape sequence discussed above.
<details>
  <summary>Answer</summary>
  
You can do this in a lot of ways. Here is an example: `printf("\x1b[15;15HHello, world!\n");` 
</details>

4. Write a few lines enabling the text to always be printed at the centre of the screen.
<details>
  <summary>Answer</summary>
  Coming soon.

</details>

5. Print some text only when a specific button is pressed down (a list of buttons can be found [here](https://smealum.github.io/ctrulib/hid_8h.html#abbbf0e1f3a79a75e459e19f85a66bee6)).
<details>
  <summary>Answer</summary>
  
You can do this in a number of ways. There is a [complete example here](https://github.com/devkitPro/3ds-examples/tree/master/input/read-controls) that shows you how to show every button input. 
As long as you put the code somewhere after kDown and before the end of the while loop, it should be fine.
An example would be:
`if (kDown & KEY_START)
{
    break; // break in order to return to hbmenu
}
if (kDown & KEY_A) 
{
    printf("User pressed A!");
}
`

</details> 
6. Try swapping around a few of the functions in the code. Try and work out how and why it breaks stuff. 

