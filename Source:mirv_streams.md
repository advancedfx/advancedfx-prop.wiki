This command accesses the HLAE / AfxHookSource streams system.

# Supported Games

Only Counter-Strike: Global Offensive is supported.

# Current Limitations

* Semi-transparent stuff is problematic
* Special materials with special shaders like
  * Ropes are problematic
  * Tree leaves are problematic
* Smoke will be hidden from entity and depth streams, however if you are fully in smoke, the game won't draw anything except the skybox
* If you use startmovie to record images while recording with <tt>mirv_streams record</tt>, then the last stream will be in the startmovie images. So you should only record wav currently as in the example bellow.

# Things you should know

While the preview always shows the in-eye weapon and HUD, if the streams recorded by <tt>mirv_streams record</tt>have in-eye weapon or HUD depends on their drawHud (default 0 (off)) and drawViewModel (default 1 (on)) options.

You will notice that available sub-commands for <tt>mirv_streams edit</tt> are specific to the stream type you are editing. Meaning some streams have different options than others, some have only a few options.

# Built in command help / navigation

The manual doesn't cover all the options available through the mirv_streams command. Basically enter the mirv_streams command or it's sub commands to get help for the current (sub-)command. If the help displays a subcommand with <tt>[...]</tt> behind it, then you can enter everything in-front to get more help for that sub-command.

If you mistype anything after mirv_streams, then it will print the most specific (sub-)command help it can find.

# Examples

## 1. Adding a depth stream and previewing it and editing it a bit

To add a depth stream named _mydepth_ enter this:<br />
<tt>mirv_streams add depth mydepth</tt>

Now put the stream into preview:<br />
<tt>mirv_streams preview mydepth</tt>

You should be able to see the depth stream preview now. 

Now lets edit the maximum depth value of the stream we added, since the default of 1024 is a bit low:<br />
<tt>mirv_streams edit mydepth depthValMax 4096.0</tt>

To check if the value has been set properly enter:<br />
<tt>mirv_streams edit mydepth depthValMax</tt><br />
It should display the _current value_.

## 2. Adding a normal stream

A normal stream is simply a stream that doesn't have much possible settings, you can use it to record the view without special effects.

Enter this in console to add a normal stream named _mynormal_:<br />
<tt>mirv_streams add normal mynormal</tt>

Enter this in console to make the stream you just added draw the HUD:<br />
<tt>mirv_streams edit mynormal drawHud 1</tt>

Preview that stream using:<br />
<tt>mirv_streams preview mynormal</tt>

## 3. Adding a matte entity stream and previewing it

Enter this in console to add a matteEntity stream named _mymatte_:<br />
<tt>mirv_streams add matteEntity mymatte</tt>

Preview that stream using:<br />
<tt>mirv_streams preview mymatte</tt>

The normal stream is if you need to record an additional normal view, it has much less options than other streams.

## 4. Marking streams as do not record or record

Enter this in console to mark a stream named _mymatte_ as do not record:<br />
<tt>mirv_streams edit _mymatte_ record 0</tt><br />
This will cause the stream to not be recorded when using <tt>mirv_streams record</tt>.

If you want to check that the setting has been applied enter:
<tt>mirv_streams edit _mymatte_ record</tt><br />
It should display the _current value_.

## 5. Stop previewing a stream

To stop previewing a stream enter the empty string (_&quot;&quot;_) as _streamName_ for the preview subcommand:<br />
<tt>mirv_streams preview &quot;&quot;</tt>

## 6. A more complete example

First lets remove the streams from the previous examples (you can skip that if you didn't add them):<br >
<tt>mirv_streams remove mydepth</tt><br />
<tt>mirv_streams remove mymatte</tt><br />
<tt>mirv_streams remove mynormal</tt>

Now let's add a few streams named _ent_ (contains the entities and the world is masked), _wrld_ (contains everything masked or missing in _ent_), _dent_ (depth for _ent_) and _dwrld_ (depth for _wrld_):<br />
<tt>mirv_streams add matteEntity ent</tt><br />
<tt>mirv_streams add matteWorld wrld</tt><br />
<tt>mirv_streams add depthEntity dent</tt><br />
<tt>mirv_streams edit dent depthValMax 4096</tt><br />
<tt>mirv_streams add depthWorld dwrld</tt><br />
<tt>mirv_streams edit dwrld depthValMax 4096</tt>

Now for extra fun (let's pretend we hate weapon stickers), let's add a stream without weapon stickers, that we put into preview but don't record:<br />
<tt>mirv_streams add baseFx nostickers</tt><br />
<tt>mirv_streams edit nostickers stickerAction invisible</tt><br />
<tt>mirv_streams edit nostickers record 0</tt><br />
<tt>mirv_streams preview nostickers</tt>

### Recording example:

Here is an complete example how to record the streams set up above:

First let's set the record name to _test_ (default is _untitled_):<br />
<tt>mirv_streams record name test_rec</tt>

**Hint:** Alternatively you can set a full folderpath i.e. <tt>mirv_streams record name &quot;d:\myFolderPath&quot;</tt>!

Now let's record:<br />
<tt>host_framerate 60; host_timescale 0; [[mirv_snd_timescale|Source:mirv_snd_timescale]] 1; startmovie test wav; toggleconsole; mirv_streams record start</tt>

... record a bit (and be prepared for **epileptic seizures**, because the images will change fast on screen) ...

Now stop the recording:<br />
<tt>mirv_streams record end; endmovie; host_framerate 0</tt>

If everything went well, you should have now the recorded image files in the <tt>Counter-Strike Global Offensive\test_rec</tt> folder (except if you set another folder path in the setps above, then they will be there).

The test.wav audio file will be in the <tt>Counter-Strike Global Offensive\csgo</tt> folder, where startmovie put it. It's best practice to move it into the correct take sub folder (where the image sub folders go) every time you finished a new recording, because otherwise the .wav file will get overwritten when recording the next scene.

## Adding a depth stream with up to 23bit precision (OpenEXR):

**Please note:** It is **highly recommended to turn off in-game anti aliasing** when using depth24 / OpenEXR support, because several anti aliasing methods used are not neutral to the colour hue (which is crucial for the export, because it encodes the depth value into r,g,b and any method that doesn't treat those channels equally will cause problems).

_Also please note, while the export is named depth24, the actual accuracy is 23 bits maximum. Depending on your garphic card and drivers the accuracy can be much lower, however with modern cards and drivers you should be close to the 23 bit maximum accuracy._

First we tell HLAE to add a depth stream:<br />
<tt>mirv_streams add depth mydepth24</tt><br />

Next we tell it to raise the maximal distance to 8192.0 (we can do this, since we will have a lot more precision now):<br />
<tt>mirv_streams edit mydepth24 depthValMax 8192.0</tt><br />

Next we tell it to manipulate the stream by making a stream suitable for the depth24 capturing:<br />
<tt>mirv_streams edit mydepth24 man toDepth24</tt><br />

If you want to have the OpenEXR files with ZIP compression (probably slower) use <tt>toDepth24ZIP</tt> instead of <tt>toDepth24</tt>.

Then depth value of the OpenEXR files will be between the stream's depthVal and dethValMax. If it's not exactly one of these values, then the depth value can be assumed to be the actual distance in inch from the camera. If the value is the minimum value (depthVal), then the distance is depthVal or less. If the value is the maximum value (depthValMax), the the distance is depthValMax or above.

# See also

* [[Source:Commands]]
