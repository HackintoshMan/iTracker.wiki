This plugin uses a library called pyicloud in order to connect to iCloud. You can view it here on GitHub: https://github.com/picklepete/pyicloud if you would like to verify that your information is only being sent directly to the iCloud API.

This library already comes bundled with the plugin, so you do not need to download anything extra.

## Before you start:
In order for this plugin to function, you need to run a python script that comes with the plugin in order to install some necessary libraries.

### Step 1:
Open up a finder window and a terminal window next to each other. In the finder window, find the downloaded plugin file. In the terminal window type `cd` followed by a space. Drag the indigo plugin onto the terminal window and release. Then press return.

### Step 2:
You can close the finder window and focus on the terminal window. Type `ls` and you can see a directory called "Contents". Move into that directory by typing `cd Contents` and pressing return. Type `ls` again and you can see 2 files, "Info.plist" and "Server Plugin". Move into "Server Plugin" by typing `cd Server\ Plugin` and press return. Make sure you include the `\` before the space in "Server Plugin". Type `ls` and you should see a file called "setup.py"

### Step 3:
"setup.py" handles installed the required libraries for you, so you simply need to execute it. To do this type `sudo python setup.py install`.


You should now be ready to log into iCloud! Follow the [Logging into iCloud](https://github.com/HackintoshMan/iTracker/wiki/Logging-into-iCloud) page for more information.