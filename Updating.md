# ![](https://cdn0.iconfinder.com/data/icons/HDRV/32/Grey_Server_B.png) Staying on-track 

New code is released as frequently as possible. 

to update to the latest version of QServ from a previously downloaded version and keep your existing configuration, please watch the following [2 minute video with instructions](http://techmaster.mooo.com/download/QServ_Upgrade.mp4). 

If you do not wish to watch a video, the instructions are as follows:
- download a fresh copy of QServ and delete the QServCollect/config folder
- copy the "config" directory from your outdated current QServCollect folder
- and paste it in the fresh copy of QServCollect
- compile QServ using "cmake .; make"
- start your server, you will have new code, but the old configuration including:
    - server configuration script
    - stored flagruns 
    - authkeys
    - anything you put in modifier.cfg and used "#reloadconfig" with