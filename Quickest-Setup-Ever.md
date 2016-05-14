###REQUIREMENTS 
- CMake (w/ cmake for command line): https://cmake.org/download/
- Make (should come standard with Linux/Mac OSX or xCode)

###QUICK SETUP
0. Download QServ by [clicking here](https://codeload.github.com/deathstar/QServCollect/zip/master) 

- `git clone https://github.com/deathstar/QServCollect.git` for command line

2. unzip QServCollect-master.zip (if you have to)

3. place the QServCollect-master folder on your Desktop 

4. Open command line and type: `cd Desktop/QServCollect-master`

5. Run the cmake command (or select the QServCollect folder from the CMake GUI): `cmake .`

6. Run the make command: `make`

7. Run the start server command: `./qserv` for a live log, `nohup ./qserv &` for background

- Press Control-C to stop, or use `top` then `kill PID` to kill a background server

###QUICKER SETUP
If you want to just do all this in one step, make sure the QServ folder is on your desktop and type:

`cd Desktop/QServCollect-master; cmake .; make; ./qserv`