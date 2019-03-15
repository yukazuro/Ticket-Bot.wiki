This page explains how to deploy the bot to your Discord server, including hosting and setting it up.

## Downloading and installing
To get the files locally, you can fork the repository by running the following command.
```git clone https://github.com/yukazuro/Ticket-Bot.git```
  
Next, run the following commands to install the bot.
> It is assumed that you already have a recent version of node.js installed. If you don't, [click here](https://www.google.com/search?q=installing+node.js).
```
cd Ticket-Bot
npm install
```
  
Now, open up `config.json.example` in a code editor (not Notepad!!), and edit the values ([guide](https://github.com/yukazuro/Ticket-Bot/wiki/Config)), then rename the file to `config.json`.
  
Finally, you can start the bot with `node index.js`. If all goes well, you should see a success message.
```Ticket-Bot ([version number]) has launched.```

