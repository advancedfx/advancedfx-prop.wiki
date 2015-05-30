This step by step guide explains how to make your first capture with sound.

# Download and Installation

You can download the latest version of Half-Life Advanced Effects from [advancedfx.org](http://advancedfx.org/).

Just create a folder in a location you like (i.e. on your Desktop) and extract all the contents of the archive you just downloaded into it:

![extracted files](https://github.com/ripieces/advancedfx.org/blob/gh-pages/wiki/Mdt_basic_inst1.gif)

# Starting HLAE and launching the game

In order to be able to launch the game later on, you'll need to have the Steam client running.
We recommend using Steam's [Offline Mode](https://support.steampowered.com/kb_article.php?ref=3160-AGCB-2555) during movie production.


Now start the **hlae.exe** and select launch from the menu:

![launch](https://github.com/ripieces/advancedfx.org/blob/gh-pages/wiki/Hale_first_steps_launch.gif)


This will bring up the game launch dialog:

![launch dialogue](https://github.com/ripieces/advancedfx.org/blob/gh-pages/wiki/Hale_first_steps_launchdialog.gif)

First you should click the &quot;Browse ...&quot; button and browse to your game's hl.exe and select it (HLAE will remember the setting next time).
In case it's Counter-Strike, you can leave the modification set to cstrike and the rest of the options is okay for now.

This dialog also allows to set various other options, including the game's resolution and the [[Render Settings|GoldSrc:Render Settings]]. You can add _-demoedit_ to the command line, which enables [[DemoEdit|GoldSrc:DemoEdit]].


Hit _Launch_ to launch the game (if everything went right the game will display) and proceed to the next section :)

# You first capture with sound

Let's check if HLAE has been successfully hooked into the game:
Open your console in CS by pressing the console key (key above TAB) and you'll see a notice similar to this one:

![console message](https://github.com/ripieces/advancedfx.org/blob/gh-pages/wiki/Mdt_basic_inst4.gif)


Start a demo using command _viewdemo DEMONAME_.
In the example bellow the demo is named _awp.dem_:

![viewdemo command](https://github.com/ripieces/advancedfx.org/blob/gh-pages/wiki/Mdt_basic_inst5.gif)


After some seconds your demo file is completely loaded.

![demo file loaded](https://github.com/ripieces/advancedfx.org/blob/gh-pages/wiki/Mdt_basic_inst6.gif)


If you type mirv_movie you can see a list of possible commands appear:

![mirv_movie commands appearing](https://github.com/ripieces/advancedfx.org/blob/gh-pages/wiki/Mdt_basic_inst7.gif)


First we want to change the save location and also the name of the image sequence we are going to capture.

To do that we use the command [[mirv_movie_filename|GoldSrc:mirv_movie_filename]], which we can use to set a filename or even a full path.

I our example we want to save in the directory mdttmp on the drive g: and give the files the name FILENAME, thus we enter <tt>mirv_movie_filename &quot;g:\mdttmp\FILENAME&quot;</tt> into console:

![mirv_movie_filname command entered](https://github.com/ripieces/advancedfx.org/blob/gh-pages/wiki/Mdt_basic_inst8.gif)


After that we can change the FramesPerSecond with which the capture is recorded using the command <tt>[[mirv_movie_fps|GoldSrc:mirv_movie_fps]] 90</tt>. In our example we want to use 90, so we can do a nice slow motion later:

![mirv_movie_fps command entered](https://github.com/ripieces/advancedfx.org/blob/gh-pages/wiki/Mdt_basic_inst9.gif)


If we want we can also turn on the depthdump using the command <tt>[[mirv_movie_depthdump|GoldSrc:mirv_movie_depthdump]] 1</tt>:

![mirv_movie_depthdump command entered](https://github.com/ripieces/advancedfx.org/blob/gh-pages/wiki/Mdt_basic_inst10.gif)

When enabled this gives us gray scale images that contain information how far things on the capture are away, which can be used for effects like Depth of Field i.e..


But now to a really handy feature:

Since 1.1 HLAE supports direct export of the game sound. So you don't need to record it separately with other programs like Audacity.

Enable the sound export by typing <tt>[[mirv_movie_export_sound]] 1</tt>:

![mirv_movie_export_sound command entered](https://github.com/ripieces/advancedfx.org/blob/gh-pages/wiki/Mdt_basic_inst14.gif)


Now we can start capturing our Demo Scene.
Just hit the play button on the viewdemo panel to play the demo.

To start the capture type the command <tt>[[mirv_recordmovie_start|GoldSrc:mirv_recordmovie_start]]</tt> into console.

When your scene is complete, stop the recording by entering <tt>[[mirv_recordmovie_stop|GoldSrc:mirv_recordmovie_stop]]</tt>:

![start stop commands entered](https://github.com/ripieces/advancedfx.org/blob/gh-pages/wiki/Mdt_basic_inst11.gif)


To ease your life you can also bind these functions to a key on the keyboard, here is an example:

![example how to bind to key](https://github.com/ripieces/advancedfx.org/blob/gh-pages/wiki/Mdt_basic_inst12.gif)

Now you can easily start the capturing by pushing F4 and stop it by pushing F3.


After you finished capturing you can close the game and browse to the path, where the image sequence was saved to, in our case **G:\mdttmp**:

![recorded files](https://github.com/ripieces/advancedfx.org/blob/gh-pages/wiki/Mdt_basic_inst13.gif)

You can see the captured images **FILENAME_00_all_xxxxx.tga**
and the depthimages **FILENAME_00_depthall_xxxxx.tga**.

The exported sound file **FILENAME_00_sound.wav** is located in the same folder.


''Original tutorial by msthavoc.''


# See also

* [[Home]]
* [[Tutorials]]
* [Help and Tips forum](http://advancedfx.org/forum/viewforum.php?f=6 Community)