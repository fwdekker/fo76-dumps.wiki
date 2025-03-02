This page details the standard procedure that is used to generate the dumps before they are [released](https://github.com/FWDekker/fo76-dumps/releases), including instructions for Linux machines.

## Summary
Dumps are created using [xEdit](https://tes5edit.github.io/) and [ba2extract](https://f4se.silverlock.org/). These tools are tied together in a Python script, `fo76dumps.py`,  which also performs post-processing.

* **xEdit** extracts data from the game's `.esm` files, which contain the logic of the game, and requires expensive processing.
  Dump scripts are written in [a special form of Object Pascal](https://tes5edit.github.io/docs/11-Scripting-Functions.html#s_11-7) and are stored in the [`Edit scripts` directory](https://github.com/FWDekker/fo76-dumps/tree/main/Edit%20scripts).
  The Pascal scripts are bundled together in `ExportAll.pas` and `ExportAll.fo76pas`.
  The latter allows invoking the script from the command line.
  After running xEdit, the Python script renames, combines, and compresses these dumps.
* **ba2extract** extracts data from the game's `.ba2` files, which are archives containing the resources such as textures and some text files.

## Requirements
1. **7-Zip**: Install [7-Zip](https://www.7-zip.org/). The executable will probably be on your `PATH` after installation. If the dump script cannot find 7-Zip, add the absolute path in the configuration file.
2. **xEdit**: Extract the latest version of [xEdit](https://tes5edit.github.io/) into the _Fallout 76_ installation directory.
   Download the latest version from [NexusMods](https://www.nexusmods.com/fallout76/mods/30) and extract the archive in the _Fallout 76_ installation folder.
   Alternatively, obtain a more recent build (nicknamed "EcksEdit") from the [Fallout 76 datamining Discord server](https://discord.com/invite/fo76datamining).
3. **Dump scripts**: Download [the latest dump scripts](https://github.com/FWDekker/fo76-dumps/archive/refs/heads/main.zip) and extract it to a directory of your choice.
   Copy the files inside the `Edit scripts` directory over to the `Edit scripts` directory created by xEdit in the _Fallout 76_ installation directory.  
   _Do not move the scripts into a subdirectory of `Edit scripts` because then xEdit will be unable to find some scripts._

   * Requires Python 3.11 or newer
   * Requires [`venv`](https://docs.python.org/3/tutorial/venv.html) (e.g. `apt install python3-venv`)
4. **ba2extract**: Download [Fallout 4 tools](https://f4se.silverlock.org/) (_not_ the runtime) and copy `ba2extract.exe` to the directory where you extracted the dump scripts source code, i.e. the directory of `fo76dumps.py` and `pyproject.toml`.

## Usage
1. (_Required once_) Create a [venv](https://docs.python.org/3/tutorial/venv.html):
   ```shell
   python3 -m venv venv/
   ```
2. Activate the venv:
   ```shell
   .\venv\Scripts\activate  # Windows
   source venv/bin/activate  # Linux
   ```
3. (_Required once_) Install dependencies:
   ```shell
   pip install .
   ```
4. (_Optional_) Configure the script by editing `config.py`.
   Check `config_default.py` for more information.
5. Run the script:
   ```shell
   python3 -m fo76dumps
   ```
   Execution will pause if potential problems are detected.
   xEdit requires manual confirmation at the start and end.
   xEdit dumps typically take several hours.

## Running on Linux
The dump scripts are fully compatible with Linux using Valve's [Proton](https://en.wikipedia.org/wiki/Proton_(software)).
After some initial setup, the usage instructions are the exact same as for Windows.
This additional setup involves configuring xEdit and ba2extract to run using Proton and adjusting the dump scripts' `config.py`.

1. Follow all steps in the Requirements section above.
2. Install, launch, and log in to [Steam](https://store.steampowered.com/).
3. In your Steam library, add `FO76Edit64.exe` (or `FO76Edit.exe`) [as a non-Steam game](https://help.steampowered.com/en/faqs/view/4B8B-9697-2338-40EC).
4. In your Steam library, right-click `FO76Edit64.exe` and select <kbd>Properties</kbd>.
   In the <kbd>Compatibility</kbd> tab, enable <kbd>Force the use of a specific Steam Play compatibility tool</kbd>, and select <kbd>Proton Experimental</kbd>.
   Now close the <kbd>Properties</kbd> window.
5. In your Steam library, select `FO76Edit64.exe`, and click <kbd>Play</kbd>.  
   One of the following should happen: nothing, or xEdit shows an error (e.g. about the registry), or xEdit launches successfully (unlikely).  
   Close any error messages and close xEdit if it opened.
6. In a terminal, navigate to `~/.steam/steam/steamapps/compatdata/`.
   Find the most-recently created directory using `ls -lrt | tail -n 1`.
   Verify that this directory was created very recently.
   For example, if your output is
   ```
   drwxr-xr-x 4 username username 4096 Jul 23 15:11 842910
   ```
   then the directory `842910` is the most recently created directory, created on July 23 at 15:11.
   Remember the directory name.
7. Configure the dump scripts by editing `config.py` (or `config_default.py`).
   In the `xedit_compatdata_path` property, replace `INSERT NUMBER HERE` with the name of the recently-created directory you just found.
8. Repeat steps 3 through 7 for `ba2extract.exe` to set the `ba2extract_compatdata_path` property.
9. In `config.py` (or `config_default.py`), set the `windows` property to `False`.
10. Follow all steps in the Usage section above.

### Troubleshooting
If the dump scripts fail to launch xEdit, you can try one of the following solutions.

* For some reason, Steam does not always properly install and configure Proton if you only use it for non-Steam games.
  The solution may be to select any Steam game from your library and configure it to use the same Proton version you configured for xEdit.
  Launch the Steam game and once it has fully launched, close it again.
  Make sure you select a Steam game that is known to work with Proton and does not require additional tweaks, as listed on [ProtonDB](https://www.protondb.com/).
  Valve's own games are typically good choices.
* For some reason, extracting the xEdit release on a Linux machine may result in a malfunctioning executable.
  If this happens, you should use a Windows machine to extract the xEdit release, and then copy the files onto your Linux machine.
  If you do not own Windows, you can perform the extraction in a Windows VM, or ask a friend to help you out.
* If all else fails, you can [ask for help on the discussions page.](https://github.com/FWDekker/fo76-dumps/discussions)
