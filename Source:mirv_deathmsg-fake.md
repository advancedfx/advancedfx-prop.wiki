This command is a sub command of [[mirv_deathmsg|Source:mirv_deathmsg]] and allows faking death notifications.

# Supported games

Only Counter-Strike: Global Offensive is supported!

# Syntax

<tt>mirv_deathmsg fake _\<htmlString\>_ _\<bIsVictim\>_ _\<bIsKiller\>_</tt>
* **<tt>_\<htmlString\>_</tt>**: HTML-like ActionScript string, see [[hints in the section bellow|Source:mirv_deathmsg fake#hints-for-htmlstring]].
* **<tt>_\<bIsVictim\>_</tt>**: can be 0 or 1 (relevant for POV demo style / local player, for GOTV fakes you usually want 0 here)
* **<tt>_\<bIsKiller\>_</tt>**: can be 0 or 1 (relevant for POV demo style / local player, for GOTV fakes you usually want 0 here)

# Hints for <tt>_\<htmlString\>_</tt>

If the string contains spaces or single quotes <tt>'</tt> it should be enclosed in double quotes, see the example bellow.

## Example

<tt>"\<font color='#eabe54'\>Cloud9 Stewie2K\</font\>\<font color='#eabe54'\>\</font\> \<img src='icon-ak47.png' height='16'/\>\<font color='#6f9ce6'\>Na`Vi Zeus\</font\>"</tt>

## Escaping double quotes (<tt>"</tt>)

It's not possible / supported to escape the double quotes at the moment, however in most cases it is possible to use single quotes instead (<tt>'</tt>), as done in the example 

## Usable image elements:

Use [JPEXS Free Flash Decompiler](https://www.free-decompiler.com/flash/)
and open <tt>C:\Program Files (x86)\Steam\steamapps\common\Counter-Strike Global Offensive\csgo\resource\flash\huddeathnotification.swf</tt> and have a look at the images node (expand it),
additionally open <tt>C:\Program Files (x86)\Steam\steamapps\common\Counter-Strike Global Offensive\csgo\resource\flash\iconlib.swf</tt> and have a look at the images node (expand it).

You can use all images in the images section of huddeathnotification and most in the iconlib images section (since most are exported in iconlib).

## Binding on a key / using in an alias

Due to the problems with enclosing double quotes in <tt>_\<htmlString\>_</tt> needed in mirv_deathmsg fake in most use cases, binding to a key or alias is cumbersome. The solution is to create a .cfg file for each mirv_deathmsg fake entry you plan to use and using those files using the exec console command.

Example:

```
[fakeDeathMsg1.cfg]
mirv_deathmsg fake "str1" 0 0

[fakeDeathMsg2.cfg]
mirv_deathmsg fake "str2" 0 0

[fakeDeathMsg3.cfg]
mirv_deathmsg fake "str3" 0 0

[yourMovieMaking.cfg]
// add this in launch options, if you want it loaded automatically: +exec yourMovieMaking
alias fake1 "exec fakeDeathMsg1; alias fake fake2"
alias fake2 "exec fakeDeathMsg2; alias fake fake3"
alias fake3 "exec fakeDeathMsg2; alias fake fake1"
alias fake fake1
bind x fake
```

## Scheduling mirv_deathmsg fake to be executed on a specific time:

1. You can use demoui PlayCommands, this way you can schedule the mirv_deathmsg fake command as you would have typed in console, I recommend this way, also it can be saved with a demo, for more info see: https://developer.valvesoftware.com/wiki/Demo_Recording_Tools#Demo_editor
2. There is the HLAE command [[mirv_cmd|Source:mirv_cmd]], which allows to schedule commands too, however it suffers from the quotation escaping problem, just like bind does.

# See also

* [[Source:mirv_deathmsg]]
* [[Source:Commands]]
