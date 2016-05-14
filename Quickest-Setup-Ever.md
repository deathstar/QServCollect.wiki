###REQUIREMENTS 
- CMake (w/ command line tools): https://cmake.org/download/
- Make (should come standard with Linux/Mac OSX or xCode)

###QUICK SETUP
- Download QServ by [clicking here](https://codeload.github.com/deathstar/QServCollect/zip/master) or use 
`git clone https://github.com/deathstar/QServCollect.git` from the command line
- place the QServCollect-master folder on your Desktop 
(unzip QServCollect-master.zip if you have to)
- From command line, change directories into it: `cd Desktop/QServCollect`
- From command line, run the check make command: `cmake .`
- From command line, run the make command: `make`
- From command line, run the start server command: `./qserv` or `nohup ./qserv &` for a background server
- Press Control-C to stop, or use `top` then `kill PID` to kill a background server