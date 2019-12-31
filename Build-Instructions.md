Starting with version 4.0, XaoS is fully committed to the [Qt platform](https://www.qt.io/). All the old build methods and drivers have been removed. XaoS has so far been tested with the following versions:

- Qt 5.12.2-1 on Ubuntu 19.04
- Qt 5.9.5 on Ubuntu 18.04.2 
- Qt 5.12.6 on Windows 10
- Qt 5.12.6 on macOS Catalina
- Qt 5.7.1 on Raspbian (April 2019)

At the moment the following versions do not work:

- Qt 5.5.1 on Ubuntu 16.04

XaoS can be built using either `qmake` or the Qt Creator IDE from the `XaoS.pro` project file in the main directory.  Further build instructions will be updated before the final 4.0 release.

## Building on Ubuntu 18.04 or higher

1. Install the packages **build-essential**, **qttools5-dev-tools** and **qt5-default**.
2. After cloning the repository, issue the commands `qmake && make` in the root folder of XaoS.
3. Change directory to `bin` and start the executable `./xaos`.

## Building on Windows

1. Download the offline installer from https://www.qt.io/offline-installers.
2. Install the default items and **Desktop Qt 5.14.0 MINGW 7.3.0 32-bit**.
3. Start **Qt Creator**.
4. Start a new project by importing the repository https://github.com/xaos-project/XaoS with **Git Clone**.
5. Select  **Desktop Qt 5.14.0 MinGW 32-bit** at **Build & Run**.
6. Click on the green **Run** icon on the left grey panel.