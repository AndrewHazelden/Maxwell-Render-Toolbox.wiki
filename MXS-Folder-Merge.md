## Description ##
The `mxs_folder_merge.py` script will take a folder full of .mxs scene files and merge all of the cameras and mesh elements into a single mxs document.

## How do I use the script? ##

Step 1. Launch PyMaxwell and open up the `mxs_folder_merge.py` python script.

Step 2. Edit the "mxsFilePath" variable in the main function near the bottom of this script and specify a directory that holds your Maxwell Studio based MXS scene files.

The "mxsOutputFilenamePrefix" variable lets you specify the prefix part of the newly merged mxs document. When the script is run, a new folder called "Merged" will be created in the "mxsFilePath" folder that contains the newly generated mxs scene output. The final file name will be formated like this "<prefix>_merged.mxs".

Step 3. Select the **Script > Run** menu item in PyMaxwell.

Step 4. A new desktop folder window will open when the script completes that shows the newly merged .mxs scene file.