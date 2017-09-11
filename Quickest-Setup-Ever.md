# ![](https://cdn0.iconfinder.com/data/icons/HDRV/32/Grey_Server_B.png) Getting started

**Notice: Mac users, simply download and run [this](http://techmaster.mooo.com/download/QServ-Installer.zip) installer**

## Requirements

**MAC OSX**

- xCode: Go to the App Store and download "xCode," or visit: https://developer.apple.com/xcode/download/
- Command Line tools: run: `xcode-select --install` from Terminal after xCode is installed
- Cmake: Download a binary release for Mac OSX from https://cmake.org/download/ or run: `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"; brew install cmake` from Terminal

**LINUX**

 - Cmake: Download a binary release for Linux from [https://cmake.org/download/]((download a binary client)) or run `sudo apt-get install cmake` from Terminal
 - install Zlib from Terminal: `sudo apt-get install zlib1g-dev`
 - install compiler from Terminal: `sudo apt-get install build-essential`
 - update from Terminal: `sudo apt-get update`

**WINDOWS**

- Download and install this version: https://github.com/DragonSlayer87/QServWindows
- Special thanks to BudSpencer for the Windows Port 

## QUICK SETUP
1 ) Download QServ by [clicking here](https://codeload.github.com/deathstar/QServCollect/zip/master) 

- `git clone https://github.com/deathstar/QServCollect.git` for command line 
(requires git): `sudo apt-get install git-all` or http://sourceforge.net/projects/git-osx-installer/
you can just download the zip from the website and place it on your web server if you do not wish to install git to use the command line code to download QServ.

2 ) place the QServCollect folder wherever you'd like. 

3 ) Open command line and type: `cd /path/to/QServCollect` 

4 ) Run the cmake command (or select the QServCollect folder from the CMake GUI): `cmake .`

5 ) Run the make command: `make`

6 ) Run the start server command: `./qserv` for a live log, `nohup ./qserv &` for background

Note: if you just use `./qserv` you will need to keep the window open to keep the server running. It is suggested that you always run `nohup ./qserv &` to keep the server up in the background and output the log to nohup.out.

- Press Control-C to stop, or use `top` to get the PID of QServ then use `kill PID` to kill a background server

## QUICKER SETUP
If you want to just do all this in one step, make sure the QServ folder is on your desktop and named QServCollect:
 
run: `cd Desktop/QServCollect; cmake .; make; ./qserv` from terminal