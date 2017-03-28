# [[General FAQ|FAQ]]

This FAQ is GoldSrc (Half-Life 1, Counter-Strike 1.6, ...) specifc, the general [[FAQ can be found here|FAQ]].
Please note that huge parts of the FAQ are specific to [[AfxHookGoldSrc]].
Someone needs to split the FAQ into general / AfxHookGoldSrc / AfxHookSource I guess :-)

# New user

If you are new to AfxHookGoldSrc try to follow this tutorial first, it usually solves several questions and problems already: [[GoldSrc:First Steps]]

# Errors and problems

## The game crashes / crashes upon recording / HLAE crashes / doesn't seem too hook (I see no message in the console)

* Updates to the game (when not in Steam's Offline mode) may break HLAE. Make sure you have the latest HLAE version and that your game is fully up to date
* Make sure that you have extracted all files from the download into a folder you like (i.e. on your Desktop).
* start the game without HLAE once so that Steam has a chance to update the hw.dll and other files, then try with HLAE again
* make sure you are not signed in any BETA: First right click Half-Life in Steam library, select Properties and check the BETAS tab. Then do the same for any modification you have installed (i.e. Counter-Strike). Be sure to let Steam complete the updating of the game(s) in case you have to sign out of the BETA(s).

## Random crashes with viewdemo / demoedit

In case you are using [[-demoedit|GoldSrc:DemoEdit|]] the crash might be unrelated to HLAE and instead caused by viewdemo / -demoedit. DemoEdit may simply consume too much memory and also has some bugs, which probably is why it's hidden in the game by default.

The demo should also crash when using -demoedit without HLAE then and the solution would be to not use -demoedit with these demos.

## Captured images messed up

* HLAE is incompatible with several wallhacks and cannot be used at the same time with those. Even if you uninstall those they may leave modified DLL's i.e. OpenGL32.dll in the folder where the "hl.exe" of your game is located. Remove those files from this folder, but not from other folders of your system.
* If some areas of the record image are black, make sure that the whole game window is visible during recording. HLAE has functions that automatically take care of that, see [[GoldSrc:Render Settings]]

## MDT WARNING: Could not install all OpenGL extensions

**Symptom**:<br />
Console message: <tt>MDT WARNING: Could not install all OpenGL extensions. Some features might not work.</tt><br />Also r_detailtextures won't work.

**Cause**:<br />
You are probably using a non-standard graphic driver and or tool (i.e. Nhancer) which is probably forcing the wrong OpenGl version (3.0 is way to new for CS, you can check that using [[__mirv_info|GoldSrc:__mirv_info]])

**Solution**:<br />
* make sure you are not forcing any specific OpenGl verison, CS 1.6 won't profit from anything newer than 1.3 anyways
* make sure that OpenGl extensions are not disabled (both CS 1.6 and HLAE use some extensions i.e. for multi-texturing)
* if nothing helps reinstall the official NVIDIA/ATI driver

## r_detailtextures missing

This problem is not caused by HLAE, but a wrong OpenGl configuration, see _MDT WARNING: Could not install all OpenGL extensions_ above.

# Questions

## How do I use HLAE with mod X?

Please read [[GoldSrc:First Steps]] in case you haven't done so already.

First find out the sub folder for your mod, i.e.
* **ag** for Adrenaline Gamer
* **dod** for Day Of Defeat
* **czero** for Condition-Zero
* **ns** for Natural Selection

Now select **Custom** from the modifcation drop-down of HLAE's launcher dialog, which will enable the box to the right of it. Enter the folder name into the newly enabled box.

Next you have to chose the correct hl.exe game file:
It's the one which is located in the folder where you found your mod's folder.

Now you should be ready to use your mod with HLAE, apart from mod specific features.

## Can I use HLAE with NOSTEAM or cracked versions?

HLAE is developed for and tested with genuine Steam versions only.
While you might find help on sites like http://www.movienations.com/
the HLAE team does not support NOSTEAM or cracked versions.

Instead we encourage you to use a genuine Steam version in [Offline Mode](https://support.steampowered.com/kb_article.php?ref=3160-AGCB-2555). Also for the purpose of movie making an old VAC banned account is more than enough.

## How to use DemoEdit with HLAE?

Just add <tt>-demoedit</tt> to the space separated list of commands in the HLAE custom launch options. For more information on this Valve tool see [[GoldSrc:DemoEdit]].
Please be aware that using DemoEdit may lead to decreased performance and crashes.
