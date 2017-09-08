# Changing gameplay
weapons, ammo, fire rate, health and armor for different modes can be modified in fpsgame/game.h. Recompile and test your work, things don't always turn out as they should.

### in file fpsgame/game.h on line 457 

You can easily modify the selected gun, ammo, health and armor in certain modes

     else if(m_insta)
        {
            armour = 0;
            health = 1;
            gunselect = GUN_RIFLE;
            ammo[GUN_RIFLE] = 100;
        }

### in file fpsgame/game.h on line 348

You can easily modify weapon sound, attackdelay, damage, spread, projspeed, kickamount, range, rays & hitpush

    static const struct guninfo { int sound, attackdelay, damage, spread, projspeed, kickamount, range, rays, hitpush, exprad, ttl; const char *name, *file; short part; } guns[NUMGUNS] =
    {
        { S_PUNCH1,    250,  50,   0,   0,  0,   14,  1,  80,  0,    0, "fist",            "fist",   0 },
        { S_SG,       1400,  10, 400,   0, 20, 1024, 20,  80,  0,    0, "shotgun",         "shotg",  0 },
        { S_CG,        100,  30, 100,   0,  7, 1024,  1,  80,  0,    0, "chaingun",        "chaing", 0 },
        { S_RLFIRE,    800, 120,   0, 320, 10, 1024,  1, 160, 40,    0, "rocketlauncher",  "rocket", 0 },
        { S_RIFLE,    1500, 100,   0,   0, 30, 2048,  1,  80,  0,    0, "rifle",           "rifle",  0 },
        { S_FLAUNCH,   600,  90,   0, 200, 10, 1024,  1, 250, 45, 1500, "grenadelauncher", "gl",     0 },
        { S_PISTOL,    500,  35,  50,   0,  7, 1024,  1,  80,  0,    0, "pistol",          "pistol", 0 },
        { S_FLAUNCH,   200,  20,   0, 200,  1, 1024,  1,  80, 40,    0, "fireball",        NULL,     PART_FIREBALL1 },
        { S_ICEBALL,   200,  40,   0, 120,  1, 1024,  1,  80, 40,    0, "iceball",         NULL,     PART_FIREBALL2 },
        { S_SLIMEBALL, 200,  30,   0, 640,  1, 1024,  1,  80, 40,    0, "slimeball",       NULL,     PART_FIREBALL3 },
        { S_PIGR1,     250,  50,   0,   0,  1,   12,  1,  80,  0,    0, "bite",            NULL,     0 },
        { -1,            0, 120,   0,   0,  0,    0,  1,  80, 40,    0, "barrel",          NULL,     0 }
     };

# Creating commands
commands can be created in mod/QCom.cpp & mod/QCom.h. First, you must declare the command in mod/QCom.cpp using ncommand, formatted according to the command format below. Then, you can use QSERV_CALLBACK to call on your command like in the example below. You will also need to declare your command in QCom.h otherwise it won't compile. You can also reference other commands for help figuring out how to do certain things.

Remember to handle invalid command input with `sendf(CMD_SENDER, 1, "ris", N_SERVMSG, CMD_DESC(cid));` if the command takes variables.

## Command format 
**ncommand**("command", "command description/usage", minimum command privilege, callback, # of variables in cmd);

### example in file mod/QCom.cpp:

    ncommand("echo", "\f7Broadcast a message to all players. Usage: #echo <message>", PRIV_MASTER, echo_cmd, 1);

    QSERV_CALLBACK echo_cmd(p) {
        if(strlen(fulltext) > 0) {
            qs.checkoLang(CMD_SENDER, fulltext);
            defformatstring(msg)("\f7%s", fulltext);
            sendf(-1, 1, "ris", N_SERVMSG, msg);
        } else {
            sendf(CMD_SENDER, 1, "ris", N_SERVMSG, CMD_DESC(cid));
        }
    }

### example in file mod/QCom.h

    extern QSERV_CALLBACK echo_cmd(p);