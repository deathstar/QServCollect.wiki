###REQUIREMENTS 
- CMake (w/ cmake for command line): https://cmake.org/download/
- Make (should come standard with Linux/Mac OSX or xCode)

###QUICK SETUP
1. Download QServ by [clicking here](https://codeload.github.com/deathstar/QServCollect/zip/master) 

1. `git clone https://github.com/deathstar/QServCollect.git` for command line applications

1. unzip QServCollect-master.zip (if you have to)

1. place the QServCollect-master folder on your Desktop 

1. Open command line (terminal) and, change directories into QServ: `cd Desktop/QServCollect-master`

1. Run the cmake command (or select the QServCollect folder from the CMake GUI): `cmake .`

1. Run the make command: `make`

1. Run the start server command: `./qserv` for a live log, `nohup ./qserv &` for a background server

1. Press Control-C to stop, or use `top` then `kill PID` to kill a background server

###QUICKER SETUP
If you want to just do all this in one step, make sure the QServ folder is on your desktop and type:

`cd Desktop/QServCollect-master; cmake .; make; ./qserv`