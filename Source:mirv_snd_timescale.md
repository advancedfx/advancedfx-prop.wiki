This command allows controlling the sound timescale independently of host_timescale.

This is useful in example in GOTV demos with startmovie and high host_framerate where host_timescale 0 is required in order to avoid lag / skipping in recoding (set mirv_snd_timescale to 1.0).

# Supported Games

Only Counter-Strike: Global Offensive is supported.

# Mini tutorial

For GOTV use these commands to record a test movie with startmovie at 300 fps without lagging and without losing sound:
```
host_framerate 300
host_timescale 0
mirv_snd_timescale 1
startmovie test raw
```

Use these commands to stop the recording
```
endmovie
host_framerate 0
```

If you want to reverse the effect of timescale commands (not really required), additionally use these commands:
```
mirv_snd_timescale default
host_timescale 1
```

# mirv_snd_timescale

## mirv_snd_timescale _&lt;fValue&gt;_

Forces the sound system to use the floating point value _&lt;fValue&gt;_ as time scale.

Example:<br />
<tt>mirv_snd_timescale 1.0</tt>

# mirv_snd_timescale default

Makes the sound system to use the default behaviour again (so it will depend on host_timescale again):

Example:<br />
<tt>mirv_snd_timescale default</tt>

# See also

* [[Source:Commands]]
