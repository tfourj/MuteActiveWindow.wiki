# **MuteActiveWindow v9.0.0 Release Notes**

## **Changes in v9.0.0**

### **Updated Configuration System**
With the release of **MuteActiveWindow v9.0.0**, several configuration files were consolidated and replaced with a new, more efficient `Settings.ini` file. The following files were removed:

- **AutoUpdateCheck.txt**  
- **EnableBetaUpdates.txt**  
- **SelectMutingMethod.txt**

These files have been replaced by the **Settings.ini** file, which now handles these configurations settings in one place.

### **Files that won't be deleted**
- **Hotkey.txt**: This file continues to store user-defined hotkeys for the application.
- **ExcludedApps.txt**: This file is still used to store a list of applications that should be excluded from muting.

These files won't be bundled in .ini file

### **New Features and Updates**
- **maw-muter.ahk** is now the **default muter** for MuteActiveWindow. The previous `svcl.exe` and `maw-muter.exe` methods have been replaced by the `maw-muter.ahk` , providing a more reliable and robust muting functionality across various devices.
- **CONFIGURATOR** New Configurator will now only work with versions newer than 9.0.0 (to prevent issues and)
- **MUTE APPS BY PID** There is a setting in setting file which enables users to mute apps dirrectly by PID (when disabled it will use process name .exe)
