# River libraries

The library catalog of [River](https://rivercad.com) (its releases are on this repository's [Releases](https://github.com/rivermicro/rivercad/releases) page): symbol, footprint, 3D model and simulation libraries that **Library Manager › Online** lists and downloads. `index.json` describes every library (its category, group, size and SHA-256); River checks each download against it.

| Folder | What it holds |
| --- | --- |
| `symbols-standard/` | Symbol libraries (`.rLibSch.zip`), one for each KiCad symbol library |
| `symbols-simulation/` | The SPICE simulation symbols |
| `footprints-standard/` | Footprint libraries (`.rLibPcb.zip`), one for each KiCad footprint library; they link their 3D models in `models-standard/` |
| `models-standard/` | 3D model libraries (`.rLibModel`), one for each KiCad `.3dshapes` folder |

A library is one file named for its KiCad library (`Package_SO`, `Connector_Molex`...). The JSON libraries are zipped; each zip holds the one library file, which River unpacks into its libraries folder.

## Licence and attribution

These libraries are the [KiCad libraries](https://www.kicad.org/libraries/license/) (symbols, footprints and 3D models, version 8.0) **converted to River's file formats** by `script/library_catalog.py` and `script/import_kicad_libraries.py` of the River repository. The conversion changed the file format and corrected pins of some logic symbols (below). They are licensed under the **Creative Commons Attribution-ShareAlike 4.0 International** licence (`LICENSE`) **with the KiCad libraries exception**: a design made with them is not itself covered by that licence, and you may use, convey and license such designs as you like.

Attribution: © the KiCad Library Team and the contributors of the KiCad libraries (https://gitlab.com/kicad/libraries). River's changes: conversion to `.rLibSch`, `.rLibPcb` and `.rLibModel`, splitting by library and, for footprints, new links to their model libraries. Wrong or missing pin numbers corrected after the makers' data sheets:

| Library | Symbol | Changed |
| --- | --- | --- |
| `74xx_IEEE` | 74LS290 | VCC 16 to 14, GND 8 to 7 |
| `74xx_IEEE` | 74LS49 | BI 4 to 3 |
| `74xx_IEEE` | 74278 | P1 6 to 5 |
| `4xxx_IEEE` | 4002, 4012, 4072 | Fourth input of the first gate 12 to 5 |
| `4xxx_IEEE` | 4078 | Pin 1 (OR output) added |
| `4xxx_IEEE` | 4099 | Pin 15 (Q6) added |

The electrical type of some pins, or their name, corrected in the same way: `74xx_IEEE` 7404, 7408, 7447, 7448, 74LS169, 74LS194, 74LS195, 74LS266, 74LS594, 74LS688; `74xx` 74HC4060, 74LS47, 74LS48, 74LS156, 74LS181, 74LS293; `74xGxx` 74AUC2G66, 74LVC1G38, 74LVC2G66; `4xxx` 4060; `4xxx_IEEE` 4013, 4021, 4022, 4040, 4041, 4053, 4060, 4078.

## Using them

- In River: **Design › Library Manager › Online**. Select a category to install all of it, or expand it for groups and single libraries.
- By hand: `index.json` lists each file's path, size and SHA-256. Install a library by unzipping it into any folder and adding it in the Library Manager (or `library.set` in the Automation API).
- A mirror: serve this folder over HTTPS (or share it) and give its address as River's catalog source (`RIVER_LIBRARY_SOURCE`).
