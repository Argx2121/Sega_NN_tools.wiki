# GUIDE FOR EXTRACTING FILES FROM GAMECUBE GAMES

## Requirements
Your Games RVL file\
[Dolphin](https://dolphin-emu.org/download/)\
[PuyoTools](https://github.com/nickworonekin/puyotools/releases)\
[Blender 4.1.1](https://download.blender.org/release/Blender4.1/)\
[Sega NN Tools](https://github.com/Argx2121/Sega_NN_tools/releases/latest)


## Usage
### RVL file extraction
Install Dolphin and add a games directory containing the games RVL file.\
In Dolphin, right-click the game and select `Properties` from that menu.\
Scroll the top bar of menu of that window until you can see `Filesystem`, and select that.\
Right-click `Disc` and select `Extract entire Disc...`, and choose an appropriate folder.\
With your games now extracted files, go into that folders `DATA` folder, and then `files`.
### File extraction
Depending on the game, some of the tools listed may be able to extract files from it.
#### SEGA NN TOOLS
Open Sega NN tools in the toolbox in Blender (`N` opens the panel) \
Look under `File extraction` and see if your game is listed there.\
Select `Single` if you only intend to extract one file, `Batch` to extract all files in the current folder, and Recursive to extract from this folder and all subfolders.
#### PUYO TOOLS
Open PuyoTools and select `Archive`. From there, change the settings to your liking and try opening a file archive from there.

For other games you may have to look online for tools to open the files.
### Texture conversion
For the majority of textures they will be stored as gvr files, or gvr files packed into one file.
To convert .gvr files, open Puyotools, and select `Texture`. From there, add your files and change the settings to your liking.