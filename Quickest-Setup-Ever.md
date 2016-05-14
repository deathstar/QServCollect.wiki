###REQUIREMENTS 
- CMake (w/ cmake for command line): https://cmake.org/download/
- Make (should come standard with Linux/Mac OSX or xCode)

###QUICK SETUP
- Download QServ by [clicking here](https://codeload.github.com/deathstar/QServCollect/zip/master) 

`git clone https://github.com/deathstar/QServCollect.git` for command line applications

- unzip QServCollect-master.zip (if you have to)

- place the QServCollect-master folder on your Desktop 

- From command line, change directories into it: `cd Desktop/QServCollect`

- From command line, run the check make command: `cmake .` or select the QServCollect folder from the CMake GUI

- From command line, run the make command: `make`

- From command line, run the start server command: `./qserv` or `nohup ./qserv &` for a background server

- In command line, Press Control-C to stop, or use `top` then `kill PID` to kill a background server