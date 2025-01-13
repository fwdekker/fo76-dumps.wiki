This page lists and explains the various dump files that are attached to each release, categorized by type.

> ℹ️ For an overview of all released dumps, check [the list of releases](https://github.com/FWDekker/fo76-dumps/releases/tag/zOverview).

## Archives
> File types: `.7z`

Large dumps are compressed using [7zip](https://www.7-zip.org/) to reduce bandwidth usage.
You can recognize these dumps by the `.7z` file extension.

## Tabular
> File types: `.csv`, `.db`

Tabular dumps are a simplified sort of dump that contains only the most important information, similar to a spreadsheet.
These records should be very easy to understand by anyone.
For more information on how to browse them, check [browsing CSV files](https://github.com/FWDekker/fo76-dumps/wiki/Browsing-CSV-files).

Some dumps also have associated `_LOC` dumps, which contain information on the in-game locations of the records of that type.
To manually interpret location data, take a look at my [maps with grids](https://fallout.fandom.com/wiki/User_blog:FDekker/Maps_with_grids) resources.

With each release, all tabular dumps are also loaded into a single database, allowing efficient searching.
For more information on databases, check [browsing CSV files](https://github.com/FWDekker/fo76-dumps/wiki/Browsing-CSV-files#relational-database).

| Filename           | Dump script                                                                                                      | Description                                      |
|--------------------|------------------------------------------------------------------------------------------------------------------|--------------------------------------------------|
| `tabular.IDs.csv`  | [`ExportTabularIDs.pas`](https://github.com/FWDekker/fo76-dumps/blob/main/Edit%20scripts/ExportTabularIDs.pas)   | Form IDs, editor IDs, names, and keywords        |
| `tabular.ALCH.csv` | [`ExportTabularALCH.pas`](https://github.com/FWDekker/fo76-dumps/blob/main/Edit%20scripts/ExportTabularALCH.pas) | Ingestibles                                      |
| `tabular.ARMO.csv` | [`ExportTabularARMO.pas`](https://github.com/FWDekker/fo76-dumps/blob/main/Edit%20scripts/ExportTabularARMO.pas) | Armor and clothing                               |
| `tabular.CLAS.csv` | [`ExportTabularCLAS.pas`](https://github.com/FWDekker/fo76-dumps/blob/main/Edit%20scripts/ExportTabularCLAS.pas) | Class properties                                 |
| `tabular.COBJ.csv` | [`ExportTabularCOBJ.pas`](https://github.com/FWDekker/fo76-dumps/blob/main/Edit%20scripts/ExportTabularCOBJ.pas) | Craftable object recipes and components          |
| `tabular.ENTM.csv` | [`ExportTabularENTM.pas`](https://github.com/FWDekker/fo76-dumps/blob/main/Edit%20scripts/ExportTabularENTM.pas) | Atomic Shop unlockables                          |
| `tabular.FACT.csv` | [`ExportTabularFACT.pas`](https://github.com/FWDekker/fo76-dumps/blob/main/Edit%20scripts/ExportTabularFACT.pas) | Factions and vendors                             |
| `tabular.FLOR.csv` | [`ExportTabularFLOR.pas`](https://github.com/FWDekker/fo76-dumps/blob/main/Edit%20scripts/ExportTabularFLOR.pas) | Harvestable plants                               |
| `tabular.GLOB.csv` | [`ExportTabularGLOB.pas`](https://github.com/FWDekker/fo76-dumps/blob/main/Edit%20scripts/ExportTabularGLOB.pas) | Global variables                                 |
| `tabular.GMST.csv` | [`ExportTabularGMST.pas`](https://github.com/FWDekker/fo76-dumps/blob/main/Edit%20scripts/ExportTabularGMST.pas) | Game settings                                    |
| `tabular.LSCR.csv` | [`ExportTabularLSCR.pas`](https://github.com/FWDekker/fo76-dumps/blob/main/Edit%20scripts/ExportTabularLSCR.pas) | Loading screens                                  |
| `tabular.LVLI.csv` | [`ExportTabularLVLI.pas`](https://github.com/FWDekker/fo76-dumps/blob/main/Edit%20scripts/ExportTabularLVLI.pas) | Leveled lists                                    |
| `tabular.MISC.csv` | [`ExportTabularMISC.pas`](https://github.com/FWDekker/fo76-dumps/blob/main/Edit%20scripts/ExportTabularMISC.pas) | Inventory item weights, values, and scrap yields |
| `tabular.NPC_.csv` | [`ExportTabularNPC_.pas`](https://github.com/FWDekker/fo76-dumps/blob/main/Edit%20scripts/ExportTabularNPC_.pas) | NPC factions, keywords, stats, etc.              |
| `tabular.OMOD.csv` | [`ExportTabularOMOD.pas`](https://github.com/FWDekker/fo76-dumps/blob/main/Edit%20scripts/ExportTabularOMOD.pas) | Armor and weapon mods                            |
| `tabular.OTFT.csv` | [`ExportTabularOTFT.pas`](https://github.com/FWDekker/fo76-dumps/blob/main/Edit%20scripts/ExportTabularOTFT.pas) | Outfits                                          |
| `tabular.RACE.csv` | [`ExportTabularRACE.pas`](https://github.com/FWDekker/fo76-dumps/blob/main/Edit%20scripts/ExportTabularRACE.pas) | Race keywords and properties                     |
| `tabular.WEAP.csv` | [`ExportTabularWEAP.pas`](https://github.com/FWDekker/fo76-dumps/blob/main/Edit%20scripts/ExportTabularWEAP.pas) | Weapons                                          |

## Wiki
> File types: `.wiki`

Wiki dumps are generated for the [Fallout Wiki](https://fallout.fandom.com/) and use [MediaWiki](https://www.mediawiki.org) templates.
These dumps are useful when editing the wiki.
Even though the extension is `.wiki`, they are actually just regular text files that you can open with notepad.

| Filename         | Dump script                                                                                                | Description |
|------------------|------------------------------------------------------------------------------------------------------------|-------------|
| `wiki.BOOK.wiki` | [`ExportWikiBOOK.pas`](https://github.com/FWDekker/fo76-dumps/blob/main/Edit%20scripts/ExportWikiBOOK.pas) | Notes       |
| `wiki.DIAL.wiki` | [`ExportWikiDIAL.pas`](https://github.com/FWDekker/fo76-dumps/blob/main/Edit%20scripts/ExportWikiDIAL.pas) | Dialogue    |
| `wiki.NOTE.wiki` | [`ExportWikiNOTE.pas`](https://github.com/FWDekker/fo76-dumps/blob/main/Edit%20scripts/ExportWikiNOTE.pas) | Holodisks   |
| `wiki.TERM.wiki` | [`ExportWikiTERM.pas`](https://github.com/FWDekker/fo76-dumps/blob/main/Edit%20scripts/ExportWikiTERM.pas) | Terminals   |

## Raw
> File types: any

The following files are taken directly from the game files using the
[`ba2extract` tool by the F4SE team](https://f4se.silverlock.org/).

| Filename              | Source archive               | Archive path            | Description                                                      |
|-----------------------|------------------------------|-------------------------|------------------------------------------------------------------|
| `raw.credits.txt`     | `SeventySix - Interface.ba2` | `interface/credits.txt` | Credits                                                          |
| `raw.curvetables.zip` | `SeventySix - Startup.ba2`   | `misc/curvetables/json` | [Curve tables](https://github.com/FWDekker/fallout-curve-tables) |
