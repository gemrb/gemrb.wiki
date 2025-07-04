Reference: [#1051](https://github.com/gemrb/gemrb/issues/1051)

As chilvence wrote, sprite creation for the demo and new games using GemRB can be broken down into a series of steps:

1) **A 3D model is created and animated with Blender**. We set the background color to pure green (0, 255, 0), and we export all of the frames as .bmp files. There are other formats that could be used, such as .png and .avi. This requires some more investigation, since .png files in general don't seem to get along very well with .bam files (at least not v1 .bam files), and the only program that can read .avi files is BAM Workshop 2, but ideally we want to simplify this process as much as possible and use the least amount of steps and programs. In the following screenshot, you can see a character that I made, but I didn't make everything with Blender. The body is from [MakeHuman](http://www.makehumancommunity.org/), all I did with Blender was to add clothes and some props (the belt, etc.).

![](https://raw.githubusercontent.com/m7600/GemRB-demo-extension/main/Screenshot%20from%202020-11-16%2016-44-07.png)

2) **All of the individual frames are exported automatically**. This can be done by using a slightly modified version of a [Python script](http://clintbellanger.net/articles/isometric_tiles/) that Clint Bellanger wrote for his [FLARE](https://flarerpg.org/) project. We modify the angle to -22.5, and the range to (0,9). The rest of the orientations get mirrored automatically by GemRB.

TODO: testing shows a correct camera angle in the originals is a 45° angle (X = 45, Y = 0, Z = 45). This little guide was written for the demo, where that may not be true. Perspective mode should be off, so the camera is in ortographic mode.

![](https://raw.githubusercontent.com/m7600/GemRB-demo-extension/main/Screenshot%20from%202020-11-16%2017-06-07.png)

3) **The frames are compressed into a single .bam file**. This can be done with iesh, using the [BAM Composer](https://github.com/gemrb/iesh/blob/master/bam_composer). It can also be done using DLTCEP, or with NearInfinity. For now, we will only indicate the steps for DLTCEP.  We go to Edit -> Animation (BAM). Then, we click on "Import many". Choose the first file of the first cycle (in this case, "00000.bmp"). The program will automatically open the rest of the files for that cycle. Save this as BAM, and give it a name such as "0". Then start a new .bam, and repeat the process for the next cycle. Eventually you will have 9 different cycles, one for each orientation. After that, open the first cycle, which we named "0.bam", go to File -> Merge BAM, repeat this step for the rest of the cycles, and save the final .bam file with some name like "BHMWK.BAM" (which stands for Basic Human Male Walk). Also remember to center all the frames (this can be done automatically by clicking on "Center frames"). Before we're done with this step, there's one last thing that needs to be done, and that is to select the correct Transparency Index. Go to Palette -> Edit Palette, select the pure green color, notice what ID (#color) it has (in this case it's 250), close, and enter this number in the Transparency Index. If it worked, the pure green will be replaced by black (but it will be transparent in-game). Finally, we want to eliminate the unnecessary space surrounding the character. To do this automatically for all frames, go to Tools -> Minimalize frames.  

![](https://raw.githubusercontent.com/m7600/GemRB-demo-extension/main/Screenshot%20from%202020-11-16%2017-33-02.png)

3b) GemRB and NearInfinity support also the BAMv2 format, where you don't have to bother manipulating a limited palette, since there is none.

4) If you want the animation to render at a speed different from the default of 15 FPS, copy `demo/override/animfps.2da` to the relevant game's `unhardcoded` subfolder and add lines with the new BAM files and desired FPS.

5) For file naming, you will first have to decide which animation type to use. That will impact whether that's only one BAM or if the different animations are split into several. You can look at the [original file layouts here](https://gibberlings3.github.io/iesdp/file_formats/ie_formats/ini_anim.htm). How the GemRB numbers in avatars.2da relate to them is a bit complicated. Check the [description in this comment](https://github.com/gemrb/gemrb/blob/master/gemrb/core/CharAnimations.cpp#L700) and look up what values correspond to the types (macros) [in the header](https://github.com/gemrb/gemrb/blob/master/gemrb/core/CharAnimations.h#L71).

# TODO
This process should be much shorter and efficient, especially the 3rd step.

There's a guide available here: https://github.com/ArtemiusI/IE-Animations/tree/main

Incrementis created a Blender addon for iwd avatar creation: https://github.com/Incrementis/IE-AutoSpriter-

exhuman used this Blender plugin: https://dietinghippo.itch.io/palette-studio