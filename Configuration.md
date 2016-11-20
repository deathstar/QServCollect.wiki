# QServ Server Configuration Script (server-init.cfg)
This file can be found in the config folder (directory: QServCollect/config/server-init.cfg)

***

Bold items are part of the recommended configuration process, italicized items are for custom configurations and are not recommended for regular usage. The IRC Bot is in development, please keep it disabled until it is fully functional. 

//Sauerbraten Server

**qserv_version** "^f4QServ 12"

**serverdesc** "^f7QServ Server" 

**servermotd** "Running ^f4QServ 12^f7. ^nType ^f2#help ^f7for a list of commands."

**serverport** 28785

**adminpass** "default" 

**invadminpass** "default" 

**maxclients** 40

**updatemaster** 1 //Set to 0 for an "invisible" server.

//Defaults 

**defaultgamespeed** 100

**defaultmodename** "instactf"

**defaultmap** "mbt12"

//IRC Bot (In development)

//Whether or not to enable the IRC (Internet Relay Chat) Bot, 1 to disable, 0 to enable

//Login to IRC using /msg ircbotname #login ADMINPASSWORD

//Then issue commands like /msg ircbotname #kick <cn> or /msg ircbot #clearbans

**contactemail** "x90265@gmail.com" //email for when IRC is off

_ircoperators_ "DeathStar, Snipy" //sets name of operators for #callops command

**ircignore** 1 //1 to ignore IRC, 0 to enable (This should stay disabled)

_irchost_ "irc.gamesurge.net"

_ircport_ "6667"

_ircchan_ "#QServ"

_ircbotname_ "qservbot"

_ircloginpass_ "default"

//Enable or Disable Master (toggled by the allowmaster command)

//when set to 0, allows "setmaster 1" and locked/private mastermodes (for coop-editing and such)

//when set to 1, can only gain master by "auth" or admin, and doesn't allow locked/private master modes

//when set to 2, allows "setmaster 1" but disallows private mastermode (for public coop-editing) 

//_publicserver_ 0

//Bans (uncomment out to clear permanent game bans)

//clearpbans

//Adds pernament ban for ip with reason (can ban ranges of ips too)

//addpban 127 "localhosts" // 127.0.0.0/8 is banned

//addpban 192.168 "LAN"    // 192.168.0.0/16 is banned

//addpban localhost "localhost"

//Auth Configuration

exec "config/users.cfg"

//Flagrun recording to flagruns.cfg and messages

**serverflagruns** 1

//Server messages sent periodically 

**bannerintervolmillis** 100000 //time in milliseconds between banners

**addbanner** "^f7Visit us online at: ^f1www.github.com/DeathStar/QServCollect."

**addbanner** "Join us on IRC: irc.espclan.ru ^f1(#deathstar)^f7."

**addbanner** "^f7Type ^f2#help ^f7for a list of commands that are available."

**addbanner** "^f7Report bugs: ^f1www.github.com/DeathStar/QServCollect^f7."

**addbanner** "^f7QServ ^f7is available online ^f1www.github.com/DeathStar/QServCollect^f7."

**addbanner** "^f1[Tip]: ^f7Type ^f2/showclientnum 1 ^f7to list client numbers, then press tab."

**addbanner** "^f1[Tip]: ^f7Use ^f2#help <name-of-command> ^f7for help with a specific command."

//Killing Spree Messages
**spreesuicidemsg** "was doing well until he ^f6COMMITED SUICIDE!"

**spreefinmsg** "killing spree was ended by"

**addspreemsg** 2 "scored a" "DOUBLE (2X) KILL!"

**addspreemsg** 3 "scored a" "TRIPLE (3X) KILL!"

**addspreemsg** 5 "is on a" "KILLING SPREE (5X)!"

**addspreemsg** 6 "is" "GODLIKE (6X)!"

**addspreemsg** 7 "is on a" "RAMPAGE (7X)!"

**addspreemsg** 8 "is on a" "BLOOD HUNT (8X)!"

//Multi-Kill Messages

//Killing Spree Format: (name) is (spree)

//Multi-Kill Format: (name) scored a (kill type) (number of kills)

**minmultikill** 2 //minimum amount of kills for a multi-kill to happen

**defmultikillmsg** "MULTI KILL"

**addmultikillmsg** 2 "DOUBLE"

**addmultikillmsg** 3 "TRIPLE"

**addmultikillmsg** 4 "QUADRUPLE"

//Bots

**serverbotlimit** 32 //Maximum number of bots a master can add - admins are unaffected by this limit - set to 0 to disallow bots

**serverbotbalance** 1

// Rotation lock

// when 1 requires master

// when 2 requires admin

// when 0 allows any votes (default)

**lockmaprotation** 0

ffamaps = [
complex douze ot academy metl2 metl3 justice turbine hashi mbt2 fanatic_quake dock renegade curvy_castle nmp8 tartech aard3c
skrdm1 bvdm_01 outpost park tumwalk industry injustice mbt10 curvedm kalking1 hog2 kffa fragplaza collusion duel8 alithia island
frozen memento neondevastation alloy ruine DM_BS1 shinmei1 osiris sdm1 powerplant oasis metl4 ruby shindou dune gubo teahupoo
rm5 depot masdm orbe torment legazzo fury mbt9 refuge shadowed dirtndust force killfactory moonlite castle_trap orion ogrosupply
nucleus elegy shiva arbana simplicity pitch_black duel7 suburb roughinery stemple tejen pgdm deathtek hades corruption paradigm lostinspace
sauerstruck phosgene neonpanic akaritori konkuri-to katrez_d oddworld guacamole wake5 frostbyte thor aqueducts ksauer1 kmap5 thetowers darkdeath idcd
]

capturemaps = [
urban_c nevil_c fb_capture collusion c_valley lostinspace fc3 face-capture nmp4 nmp8 hallo tempest monastery alithia hades fc4 relic
fc5 paradigm corruption asteroids ogrosupply reissen akroseum turbulence frostbyte c_egypt caribbean dust2 campo dirtndust damnation arabic spcr
nucleus evilness subterra snapper_rocks kopenhagen asgard mbt12 cwcastle nitro suburb haste valhalla abbey venice mercury core_transfer hidden 
forge eternal_valley tortuga core_refuge infamy capture_night river_c serenity xenon nmp9 ph-capture killcore3 twinforts duomo donna
]

ctfmaps = [
hallo flagstone tempest siberia reissen tejen shipwreck authentic urban_c bt_falls valhalla garden mbt1 autumn akroseum face-capture dust2
mach2 evilness turbulence l_ctf twinforts berlin_wall mbt12 europium abbey redemption damnation forge campo nitro infamy catch22 subterra
forgotten nucleus bad_moon snapper_rocks haste spcr asgard mill capture_night arbana hidden eternal_valley mercury kopenhagen tortuga mbt4 core_refuge core_transfer 
desecration recovery wdcd suburb xenon sacrifice
]

spmaprot = [
mpsp6a mpsp6b mpsp6c mpsp9a mpsp9b mpsp9c mpsp10 lost level9
]

maprotationreset

**maprotation** "*" $ffamaps

**maprotation** "?capture ?hold" $capturemaps

**maprotation** "?ctf ?protect ?collect" $ctfmaps

**maprotation** "SP" $spmaprot

**maprotation** "DMSP" $ffamaps

//Teamkills

**maxteamkills** 7

teamkillkickreset

**teamkillkick** "*" 7 30 //kicks for +7 teamkills for 30 minutes

**teamkillkick** "?capture" 10 30

//Text Swearing and Spam

**sweartext** ";)" //when people swear

**spammillis** 1000 //interval in milliseconds between messages 

**maxspam** 2 //number of lines that you can type in spammillis interval without getting blocked

//Custom Server IP Address

//Useful for dynamic DNS/static IP applications

//_serverip_ N.N.N.N 

//Server Password Protection

//generally unnecessary unless you really don't want anyone connecting to your server

//Enabling this option requires clients to use "/connect IP PORT SERVERPASS" to connect

//_serverpass_ ""

//Enables or disables the "client disconnected because: reason" message on the server (will still output to console)

**serverdisconnectmsg** 1

//Enables or disables the "client detected" message to masters/admins

**serverconnectmsg** 1
    
//Greets a client with their name in MOTD, 0 to disable (enabled be default)

**welcomewithname** 1 

//Server bans (notice this will is not clear bans)

**clearbansonempty** 0 //will clear server bans when the server is empty

//Ping

**pingwarncustommsg** "lagspike - your ping is high"

**maxpingwarn** 500 //maximum ping before warning

//Mapsucks Vote

**votestopassmapsucks** 3 //minimum number of votes to pass a mapsucks intermission

//Restrictions (pause/speed/demos)

//controls whether admin privs are necessary to pause a game

//when 1 requires admin (default)

//when 0 only requires master

**restrictpausegame** 0

//controls whether admin privs are necessary to set game speed

//when 1 requires admin (default)

//when 0 only requires master

**restrictgamespeed** 0

//Automatically record demos every map change 

**autodemo** 1 //(enabled by default)

//controls whether admin privs are necessary to record a demo

//when 1 requires admin (default)

//when 0 only requires master

**restrictdemos** 0

//maximum number of demos the server will store

//_maxdemos_ 5

//maximum size a demo is allowed to grow to in megabytes

//_maxdemosize_ 16

***

# QServ Authkey Configuration File (users.cfg)
This file can be found in the config folder (directory: QServCollect/config/users.cfg)

***

**serverauth** "QServ"

**adduser** DeathStar QServ -5f674d46e050bd908ea401e882e8867f150cee53a3796796 a

**adduser** Someguy QServ -5672a9d43d9113ff51b1465181781b77a65ad0da526191e7 a 

**adduser** pisto QServ -936ce9650134618835a21f846f1b055a289e113b83b9292e a

//Instructions:

//[FOR THIS FILE]

//Use the provided genauthkey software (QServ/config/genauthkey),

//or use the provided /genauthkey -r command in Cube 2. 

//Open terminal and use commands: cd QServ/config/genauthkey; make; ./genauthkey -r 

//This will generate a public and private key pair.

//Use the public key from that pair set in this file below

//(ADDING USERS)

//Add users with the following format: adduser NAME, DOMAIN, PUBLIC KEY, PRIV (a=ADMIN, m=MASTER) 

//**adduser** NAME DOMAIN +PUBLIC-KEY-GOES-HERE a

//Then, set the auth domain with serverauth "DOMAIN". 

//[FOR YOUR CLIENT-SIDE FILE]

//(ADDING PRIVATE KEY)

//Add the following commented line with format: authkey "NAME" "PRIVATE KEY" "DOMAIN"

//in YOUR autoexec.cfg (gamedata/autoexec.cfg) file. You may need to create the autoexec.cfg file.

//_authkey_ "NAME" "PRIVATE-KEY-GOES-HERE" "DOMAIN"

//To claim admin/master, use /auth DOMAIN

The maprotation is controlled by maprotation rules, a rule can look like this:

    maprotation "?mode " $maprotation


## You need the following commands:

* lockmaprotation (0 not locked, 1 locked but master can change, 2 locked but admin can change)
* maprotationreset (reset all rotations at start)
* maprotation (define a rotation rule)

## Example Rule
Rules are built-on like this
* maprotationreset (first, reset all rotations)
* maprotation command
* mode rule (eg ?ffa)
* assigned maprotation (variable)

Here are some example rules:

*Rule(s) for an InstaCTF Rotation (only allow InstaCTF on $ctfmaps)*

    lockmaprotation 2
    maprotationreset
    maprotation "?instactf " $ctfmaps

*Rule(s) for an Coop-Edit Server (only allow coop-edit, but on every map)*

    lockmaprotation 2
    maprotationreset
    maprotation "?coop"

*Rule(s) for an Duelserver (all maps / modes in default rotation, but no coop)*

    lockmaprotation 2
    maprotationreset
    maprotation "?ffa ?insta ?effic ?tac" $ffamaps
    maprotation "?ctf ?hold ?protect" $ctfmaps
    maprotation "?regencapture ?capture" $capturemaps