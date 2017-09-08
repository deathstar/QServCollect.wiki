# Creating commands
commands can be created in mod/QCom.cpp & mod/QCom.h. First, you must declare the command in mod/QCom.cpp using ncommand, formatted according to the command format below. Then, you can use QSERV_CALLBACK to call on your command like in the example below. You will also need to declare your command in QCom.h otherwise it won't compile. You can also reference other commands if you need help figuring out how to do certain things.

Remember to handle invalid command input with `sendf(CMD_SENDER, 1, "ris", N_SERVMSG, CMD_DESC(cid));` if the command takes variables.

## Command format 
    ncommand("command", "command description/usage", minimum command privilege, callback, # of variables in cmd);
    
    QSERV_CALLBACK callback(p) {
        
        //command actions here
        sendf(CMD_SENDER, 1, "ris", N_SERVMSG, "hello command sender"); 
  
    }

### example in file mod/QCom.cpp:

    ncommand("echo", "\f7Broadcast a message to all players. Usage: #echo <message>", PRIV_MASTER, echo_cmd, 1);

    QSERV_CALLBACK echo_cmd(p) {
        if(strlen(fulltext) > 0) {
            defformatstring(msg)("\f7%s", fulltext);
            sendf(-1, 1, "ris", N_SERVMSG, msg);
        } else {
            sendf(CMD_SENDER, 1, "ris", N_SERVMSG, CMD_DESC(cid));
        }
    }

### example in file mod/QCom.h

    extern QSERV_CALLBACK echo_cmd(p);