# On a website
To display your servers stats on your website, you must use the sauertracker API. Below is a crude javascript example:

https://pastebin.com/cz6Cdmv1

Replace the IP and port in the sauertracker API link of that code to get stats for your server. These can be placed anywhere you'd like on your website. The API pulls new data every 5 seconds and that page is programmed to refresh every 4 seconds. 

# On discord
To display your server stats on discord, you must create a zapier account and have a discord server. 
1) from zapier, create a new zap 
2) create a trigger in your new zap and select code, then javascript
3) for the code, enter this: https://pastebin.com/3VTstrt0
4) replace the IP and port in the sauertracker API link to get the stats for your server
5) create a action: discord: send channel message and verify your discord account
6) for the contents of the message, click on the dropdown to the right of the box
7) you should be able to select description, names, frags, deaths 
8) select a chat channel you wish for the messages to appear in.
