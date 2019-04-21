# Windows
After building the project in release mode:
1. Run "clean" on the SonificationWorkstation project to remove build files.
2. Copy the **release **directory containing SonificationWorkstation.exe to the desktop and rename it "Sonification Workstation".
3. Copy third party shared libraires (e.g. _portaudio_x64.dll_) into the new **Sonification Workstation** folder.
4. Run windeployqt.  Run it from the Qt directory containing the kit used to build the project (e.g.  **C:\Qt\5.12.1\msvc2017_64\bin>**).  You must pass the --qmldir argument, pointing to the folder containing the projects QML files.  Currently, this is the SonificationWorkstation subproject directory.  Here is an example command:

`.\windeployqt.exe --qmldir C:\Users\User\Documents\Git\sonification-workstation\sonification-workstation\SonificationWorkstation --release 'C:\Users\User\Desktop\Sonification Workstation'`