### Files
* **isotoxin.exe** main executable. Does not create any network/internet connections (except check and download updates). Pure GUI. This exe starts plghost.exe for each protocol plugin and communicates with it using IPC.<br>
* **plghost.exe** plugin host. This executable loads one protocol dll's (proto.tox.dll for example). So, every protocol works in its own process.<br>
* **proto.*.dll** protocol's dynamic library. It loaded by plghost.exe (one dll per one plghost)<br>
* **isotoxin.data** zip file with isotoxin's assets<br>

Isotoxin scans working directory on start and tries to open all *.data files as zip archives. Isotoxin handles files in these archives as normal files, as files on the disk in the working directory (according to subfolders).

### isotoxin.data
* **/loc** contains utf8 translation files<br>
* **/smiles** contains emoticons packs<br>
* **/sounds** contains sounds<br>
* **/themes** contains folders with GUI themes (one folder per theme)<br>

### Sounds
In settings dialog you can assign sounds, located in "sounds" folder to events, such incoming call and so on. To add custom sounds, you have to create folder "sounds" near isotoxin.exe and put wav|ogg|flac files into it. Another way - create zip archive (with .data extension) with /sounds/*.wav|ogg|flac files. Also, any subfolders allowed in "sounds" folder - Isotoxin will scan sounds folder tree.