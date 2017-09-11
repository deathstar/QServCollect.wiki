# How-to help
If you know what you're doing with c++, ask me for access to the repo, I will most likely make a branch but if you really know what you are doing you can push to master. If you are a known developer in the Sauerbraten community, you might already have access to this repo. Please make a branch and add what you like. All help is greatly appreciated. 

# A big issue to debug
QServ has an IRC bot, the irc bot uses sscanf to check for ping/pong between the irc and the server. The sauerbraten server also uses sscanf for masterserver verification. Threading or multi-processing must be properly implemented before the ircbot works correctly. Threading is partially implemented, but there is still a problem. A variation of the sscanf function must be written in c++ that uses a different method of scanning, or the thread must be correctly programmed to allow the use of sscanf from the server and irc to be used synchronously. I'm thinking about also just using a standalone IRC bot. It would be really nice to have this working so we could use functions like #kick and ban from irc and your phone, #smartbot weather, #smartbot translate, #smartbot calculator and many more commands. 

# Ideas 
If you have ideas, please leave them under the issues page. Consult me, and we can get this mod rolling. I have some other game modes that I have created but not yet implemented, and statistical accounts with sqlite. There is a lot of other stuff to add so if we work together we could make something amazing!

QServ is [heavily documented](https://github.com/deathstar/QServCollect/wiki)