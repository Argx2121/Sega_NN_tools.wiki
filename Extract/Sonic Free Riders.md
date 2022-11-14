# GUIDE FOR EXTRACTING FILES FROM SONIC FREE RIDERS

## Requirements
[Xbox Image Browser](https://files.insanenutter.com/digiex/Xbox_Image_Browse_v2.9.0.350.zip)\
Sonic Free Riders ISO file\
[Quick BMS](https://aluigi.altervista.org/papers/quickbms.zip)\
[xcompress_file.bms](https://aluigi.altervista.org/bms/xcompress_file.bms)\
[Blender 3.0.0 or greater](https://www.blender.org/download/)\
[Sega NN Tools](https://github.com/Argx2121/Sega_NN_tools/releases/latest)

## Useful Resources
[Some Documentation of Free Riders Files](https://info.sonicretro.org/Sonic_Free_Riders/Technical_information)


## Usage
### Iso file extraction
Unzip `Xbox_Image_Browse_v2.9.0.350.zip` and run `Xbox Image Browser.exe` \
In the image browser, open the Free Riders Iso by selecting `File > Open Image File` in the top bar. \
![](../Images/xbox open.png) \
After Opening the Iso, extract the files by right-clicking on the iso name and choosing `Extract` \
![](../Images/xbox extract.png) \
Select an appropriate folder to extract the files to for the next step.
### File decompression
Drag xcompress_file.bms on top of quickbms.exe and follow the prompts provided by quickbms. \
Make sure to navigate to the folder you extracted the iso files to and put `*` in the `File Name:` bar to run the script on all files recursively. 
### File extraction
Open Sega NN tools in the toolbox in Blender (`N` opens the panel) \
![](../Images/NN tools panel.png) \
Select `Sonic Free Riders .pac / .pas` under `File extraction` and choose your files to extract. \
![](../Images/Single Batch Recursive.png) \
Select `Single` if you only intend to extract one file, `Batch` to extract all files in the current folder, and Recursive to extract from this folder and all subfolders.
