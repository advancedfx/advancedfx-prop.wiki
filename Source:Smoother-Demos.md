# Smoother Demos

**Requires HLAE 2.25 or newer!**

## 1.

Don't use the game's highlight feature, always use playdemo or demoui.

## 2.

Load the demo with playdemo or demoui - if it's choppy, load it again with playdemo or demoui right away!

## 3.

Execute these commands _**after**_ the demo has been loaded:
```
host_timescale 0
mirv_snd_timescale 1
cl_clock_correction 0
```

## 4.

For new demos you probably always need to do this: Check the console for red warning messages from HLAE similar to:

<tt>touring_csgo__RecvProxy_m_flCycle: HLAE detected cycle inconsistency at 0x0634f394: 0.802082 -> 0.798279! You may want to use &quot;mirv_fix playerAnimState 1&quot;!</tt>

If you see them do what the message suggests! (If you want more info, use <tt>mirv_fix playerAnimState 2</tt> instead of 1, since the fix is best effort, it will display then, if there are still unfixable errors.

## 5.

If there is still root (player position) jitter repeat starting from Step 2.

## 6.

Do not do **3.** and **4.** shortly before recording, since the fixes need some demo time, in order to catch up!

## 7.

The next / previous tick buttons next to resume / pause in demoui can cause cl_interpolate 0, either don't use them or make sure cl_interpolate is 1!

# See also

* [[AfxHookSource]]
* [[mirv_snd_timescale|Source:mirv_snd_timescale]]
* [[mirv_fix|Source:mirv_fix]]
