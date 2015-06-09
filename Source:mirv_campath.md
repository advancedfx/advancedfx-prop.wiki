This command allows to make campaths easily.

# Demo type specific requirements

## GOTV

None, switch to free camera mode is recommended.

## POV (in-eye) demos

For POV demos you should switch to thirdperson mode and enable <tt>mirv_input camera</tt> mode as described  here:<br />
[[mirv_input - Third person camera|Source:mirv_input#third-person-camera]]

# Add camera points to the path

<tt>mirv_campath add</tt>

Adds the current time and view to the path. (If you happen to exactly hit a time already set in the path (which is unlikely), then it will be overwritten).

Currently you need to add at least 4 points before you can enable the camera path.

# Enable the currernt path

<tt>mirv_campath enable _0|1_</tt>

If you enter 1 the path is enabled (or enter 0 to disable).

Currently you need to add at least 4 points before you can enable the camera path.

# Clearing all points in the path

<zz>mirv_campath clear</tt>

# Printing points in the path

<tt>mirv_campath print</tt>

Prints all points in the path (if point has been already passed, id, time, position and rotation) and current time.

# Removing a point

<tt>mirv_campath remove _&lt;id&gt;_</tt>

Removes point with the number _&lt;id&gt;_, which you can get from <tt>mirv_campath print</tt> (See _Printing points in the path_ above.).

# Loading a path

<tt>mirv_campath load _&lt;filename&gt;_</tt>

Loads a campath from file _&lt;filename&gt;_ which has to be in the XML format like saved from <tt>mirv_campath save</tt> (See _Saving a path_ bellow.). For the format have a look at the file and the comments in it from a saved file.

If no file path is specified, the file we be loaded from where the game .exe file is located.

Currently the path needs to be enabled again after loading it:

<tt>mirv_campath enable 1</tt>

# Saving a path

<tt>mirv_campath save _&lt;filename&gt;_</tt>

Saves a campath to file _&lt;filename&gt;_ in XML format.

If no file path is specified, the file we be saved to where the game .exe file is located.

# Path editing tools

## Setting the path to start at a new time

<tt>mirv_campath edit start</tt>

Offsets the whole current path to start at the current time.

## Scaling the duration of the path

<tt>mirv_campath edit duration _&gt;dValue&lt;_</tt>

Sets a new duration for the path in seconds using the floating point value _&gt;dValue&lt;_. In the unlikely event that due to rescaling several points land on the same time, the value of the last point will be used (no interpolation is done).

# See also

* [[Source:Commands]]

