# Windows
After building the project in release mode:
1. Run "clean" on the SonificationWorkstation project to remove build files.
2. Copy the _release_ directory containing **SonificationWorkstation.exe** to the desktop and rename it _Sonification Workstation_.
3. Copy third party shared libraries (e.g. _portaudio_x64.dll_) into the new _Sonification Workstation_ folder.
4. Run windeployqt.  Run it from the Qt directory containing the kit used to build the project (e.g.  _C:\Qt\5.12.1\msvc2017_64\bin>_).  You must pass the --qmldir argument, pointing to the folder containing the project's QML files.  Currently, this is the SonificationWorkstation subproject directory.  Here is an example command, assuming the Qt project is in _Documents/Git_ and you have placed the new _Sonification Workstation_ release on the desktop as recommended in step 2:

`.\windeployqt.exe --qmldir C:\Users\User\Documents\Git\sonification-workstation\sonification-workstation\SonificationWorkstation --release 'C:\Users\User\Desktop\Sonification Workstation'`

# Mac OS
After building the project in release mode:
1. Open a terminal and navigate to the directory containing the release build of **SonificationWorkstation.app**.
2. Run macdeployqt.  Run it from the directory containing the kit used to build the project (e.g. _/Users/Sean/Qt/5.12.1/clang_64/bin_).  You must pass the -qmldir argument, pointing to the folder containing the project's QML files.  Currently, this is the SonificationWorkstation subproject directory.  Here is an example command, assuming the Qt project is in _Documents/Git_.

 `/Users/User/Qt/5.12.1/clang_64/bin/macdeployqt "Sonification Workstation.app" -qmldir=/Users/User/Documents/Git/sonification-workstation/sonification-workstation/SonificationWorkstation/`

### Make a .DMG

1. Copy the app bundle created in step 2 above to a new folder.
2. Open Disk Utility -> File -> New Image -> Image From Folder.
3. Select the folder where you have placed the App. Give a name for the DMG and save.

