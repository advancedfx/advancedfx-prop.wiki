This command allows to filter death notifications and to control the death notification display time.

# Supported games

Only Counter-Strike: Global Offensive is supported!

# Mini tutorial

## Only show kills by a specific player

Let's assume you want to only show kills by player PlayerName:

Enable<br />
<tt>mirv_deathmsg debug 1</tt>
and wait until PlayerName does a kill, then write down the attackerUid (or wait until he gets killed and write down the victimUid).

Now if you want to block everything except kills by that player use the uid number you just noted down:

<tt>mirv_deathmsg block !_uid_ \*</tt>

Or if you want to see him getting killed too, then enter this instead:

<tt>mirv_deathmsg block !_uid_ !_uid_</tt>

If you want to clear all blocks again enter:

<tt>mirv_deathmsg block clear</tt>

## Setting death notice display time

This on is easy, just enter

<tt>mirv_deathmsg cfg noticeLifeTime _f_</tt>

Where _f_ is a floating point value in seconds, i.e. 100 or 7.5.

To restore the default behaviour enter:

<tt>mirv_deathmsg cfg noticeLifeTime -1</tt>

Currently the settings will be applied when the next death message is printed (whether blocked or not). Meaning don't be surprised if it takes that long to update your new settings.

## Controlling highlighting

### Control which player is highlighted

Let's assume you want to highlgiht player PlayerName:

Enable<br />
<tt>mirv_deathmsg debug 1</tt>
and wait until PlayerName does a kill, then write down the attackerUid (or wait until he gets killed and write down the victimUid) printed into console.

Now if you want to highlight that player in the death notices use the _uid_ number you just noted down:

Enter into console:<br />
<tt>mirv_deathmsg highLightId _uid_</tt>

### Disable highlighting

Enter into console:<br />
<tt>mirv_deathmsg highLightId 0</tt>

### Restore default game behaviour

Enter into console:<br />
<tt>mirv_deathmsg highLightId -1</tt>

# More options

There are more options for the mirv_deathmsg command and it's subcommands, just enter the command / subcommand without parameters to get a help printed in console.

# See also

* [[Source:Commands]]
