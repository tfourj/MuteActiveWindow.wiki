# **MuteActiveWindow v8.0.0 Roadmap**

- [x] Fix microphone muting issue for microphone when application also uses render device (speaker/headphone)
    - [x] Create a custom open-source program to replace the current svcl.exe method. This will ensure a more robust and reliable muting functionality across different devices. UPDATE: Feature was completed, [maw-muter](https://github.com/tfurci/maw-muter) it will be bundled into MAW with release of v8.0.0

- [x] Add the ability to enable beta updates

- [x] Add the ability to switch beetween different muting methods(svcl and custom one)

- [x] Update auto startup enabler script(current one cant replace old file unless manually deleted)

- [x] Replace svcl.exe with maw-muter.exe in MAW-Simple(svcl version is available in v7.3.0 release)

***
**Legend**:
- [x] Feature completed
- [ ] Feature not completed / in progress