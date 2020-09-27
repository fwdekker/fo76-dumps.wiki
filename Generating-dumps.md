This page details the standard procedure that is used to generate the dumps before they are attached to [the releases](https://github.com/FWDekker/fo76-dumps/releases).

## Requirements
1. Install the latest version of [xEdit](https://tes5edit.github.io/).
   Download the latest version from [NexusMods](https://www.nexusmods.com/fallout76/mods/30) and extract the archive in the _Fallout 76_ installation folder.
   Alternatively, obtain a more recent build from the xEdit Discord server or from the Fallout 76 datamining Discord server.
2. Download the source code of [this repository's latest version](https://github.com/FWDekker/fo76-dumps/archive/latest).
   Copy the files inside the `Edit scripts` directory over to the `Edit scripts` directory created by xEdit in the _Fallout 76_ installation directory.  
   _Do not move the scripts into a subdirectory of `Edit scripts` because then xEdit will be unable to find some scripts._

## Running the dump scripts for all records
To generate all dumps in one go, simply execute `ExportAll.fo76pas` from Windows Explorer to launch xEdit.
Select the plugins you want to apply the dump scripts to, and press `OK` to start the process.
After the indices have been generated or loaded, a prompt will appear allowing you to select which dump scripts to run.
Note that you can right-click to (de)select all dump scripts.
After confirming your choice, a `dumps/` directory will be created in the same directory as `ExportAll.fo76pas`, and the dumps will be placed in the `dumps/` directory.
Once all scripts are done, the message `You can close this application now.` will show, and you can close xEdit.

## Running the dump scripts on a selection of records
If you want to run the dump script on a subset of records, follow the procedure below.

1. **Select the relevant records**  
   Most scripts apply only to records with a particular signature.
   For each plugin (`.esm`), xEdit lists the records with a given signature under the appropriate heading.
   Hold `Ctrl` while clicking a record to add it to your current selection.
2. **Apply the script**  
   Right-click one of the records that you have selected, click `Apply Script...`, select the `ExportAll.pas` script, and press the `OK` button.
3. **Let it run**  
   Choose which dump scripts to run and confirm your choice.
   Wait for the script to complete.
   A message will be displayed in the `Messages` tab on the right side of xEdit once the script has finished executing.
   Additionally, the title of the xEdit window will change back to `FO76Edit` after the script has finished executing.
4. **Inspect the generated files**  
   Check the files in the `dumps/` directory in the root directory of _Fallout 76_.
