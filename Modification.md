## Changing gameplay
weapons, health and armor for different modes can be modified in fpsgame/game.h

## Creating commands
commands can be created in mod/QCom.cpp & mod/QCom.h

In file mod/QCom.cpp:

QSERV_CALLBACK echo_cmd(p) {

        if(strlen(fulltext) > 0) {

            qs.checkoLang(CMD_SENDER, fulltext);

            defformatstring(msg)("\f7%s", fulltext);

            sendf(-1, 1, "ris", N_SERVMSG, msg);

        } else {

            sendf(CMD_SENDER, 1, "ris", N_SERVMSG, CMD_DESC(cid));

        }

}
