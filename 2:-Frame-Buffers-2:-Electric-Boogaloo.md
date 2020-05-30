# Frame Buffers, and Why does the 3DS have Three Screens?

Whilst this topic was explored briefly in the previous chapter, I think it is worth going through once more. 

> Essentially, framebuffers are a type of data structure, wherein memory resources are organised in a way that allows for efficient image rendering. Later on, you'll free these framebuffers to help with memory.

This sure is a bit vague, huh? I think it's a lot better to break it down in the context of 3DS development to make it a bit more digestable.

VRAM is short for video RAM, and the 3DS' VRAM stores information about three screens: the top-left, top-right, and bottom screens. The top-left and top-right screens are used together to create the stereoscopic 3D effect, whereas the bottom screen is 2D-only. The main **top-left** screen is used in both 2D and 3D modes, and it is what the left eye sees. The **top-right** screen is used in 3D mode only, so is not seen on 2DS systems, and is the image displayed to the right eye. The *bottom screen** is 2D only, as there is no 3D effect on the bottom screen. For each of these screens, there is memory allocated within the VRAM for two images, which is called the frame buffer. The two images in the framebuffer are called fb0 and fb1. 

When fb0 is shown on the screen, the next frame, fb1, is rendered silently in the background; they then swap out, and the same occurs again but the other way around, with fb1 being shown and fb0 being rendered. The 3DS runs at 60FPS, thus this task occurs 60 times in just one second! After the main loop is finished, we flush and swap the frame buffers. This means that the next frame will always be drawn correctly instead of directly on top of the current frame, which could lead to some funky display issues.

Framebuffers contain information about each pixel on the screen, namely their colours and location. Each colour is represented as a mix of red, green and blue (RGB) with each value ranging from 0 - 255. You've most likely encountered this before. Google has recently released a [neat little tool](https://www.google.com/search?q=color+picker) which you can use for picking out colours for your game!