# ![](https://cdn0.iconfinder.com/data/icons/HDRV/32/Grey_Server_B.png) About
These commands are not necessary, but make it easier to compile and start QServ faster.

1) Open your terminal (Applications/Utilities/Terminal)

2) type: `nano .profile`

3) paste the following lines in the your profile:

`alias qlive="cd Desktop/QServCollect"`

`alias qclean="rm -r cmake_install.cmake CMakeCache.txt"   `
 
`alias qstart="./qserv"`

`alias qall="rm -r cmake_install.cmake CMakeCache.txt; cmake .; make"`

`alias qnohup="nano nohup.out"`

`alias qcompile="make"`

`alias qcmake="cmake ."`

`alias qbgserv="nohup ./qserv &"`

`alias qserv="./qserv"`

`alias qclone=“git clone https://github.com/deathstar/QServCollect”`

4) now you have created a custom profile for QServ to easily issue commands

5) Quit terminal to update the .profile for Terminal (do this or the commands won't work!)

Issue `qclone` to download qserv with git, otherwise get it from the website

6) Make sure your QServCollect server folder is on your desktop and named "QServCollect" exactly

7) Reopen terminal and type: `qlive`

8) If this worked, you will have changed directories to QServCollect and should see "Users-MacBook-Pro:QServCollect"

[TROUBLESHOOTING]: make sure you are in the directory just before desktop, use `"cd .."` to go back a directory

9) type: `qcmake;qcompile`

10) if this worked, you will have compiled QServ sucesfully! You are ready to configure in server-init.cfg and start

[TROUBESHOOTING]: make sure you have cmake installed, you will also need xCode Command Line Tools, possibly GeoIP

11) type: `qserv`

12) the above command will start a qserv server with the log output live

13) to kill the server hold down Control and C

14) to run the server in the background, use `qbgserv`

[TROUBESHOOTING]: make sure you are in the QServCollect directory

15) to access the qbgserv logfile, use nano nohup.out, or open the nohup.out file with a text editor 

16) you can stream the logfile from a VPN or SSH connection: `ssh -n username@hostname 'tail -f /path/to/nohup.out' &`

17) you can stop the server running in the background by running top, finding the PID of QServ, then using: `kill PID`