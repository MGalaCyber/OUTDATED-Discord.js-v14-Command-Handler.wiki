# Download
- I suggest downloading the template handler in the [Releases](https://github.com/MGalaCyber/Discord.js-v14-Handler-Template/releases/latest) column, to avoid bugs
---------
# Create Bot
- First, go to [Discord Developer Portal](https://discord.com/developers/applications)
- Then, create `New Application`
<a href="https://github.com/MGalaCyber/Discord.js-v14-Handler-Template">
   <img src="https://media.discordapp.net/attachments/886927451387727874/1018813021692383282/unknown.png" width="30%"></img>
</a>

- Then, go to `BOT` menu, and click `ADD BOT` button, and click `Yes, Do it!`
<a href="https://github.com/MGalaCyber/Discord.js-v14-Handler-Template">
   <img src="https://media.discordapp.net/attachments/886927451387727874/1018814567758966835/unknown.png" width="50%"></img>
   <img src="https://media.discordapp.net/attachments/886927451387727874/1018815373488959498/unknown.png" width="30%"></img>
</a>

- For add bot avatar, click the circle profile, and upload the image for avatar bot, then click `Save Changes`
<a href="https://github.com/MGalaCyber/Discord.js-v14-Handler-Template">
   <img src="https://media.discordapp.net/attachments/886927451387727874/1018817290969554944/unknown.png" width="50%"></img>
</a>

- Scroll down and enable three option like this, and click `Save Changes`
<a href="https://github.com/MGalaCyber/Discord.js-v14-Handler-Template">
   <img src="https://media.discordapp.net/attachments/886927451387727874/1018818474962845718/unknown.png" width="50%"></img>
</a>

- Scroll up again and click `Reset Token` and click `Yes Do it!` Then paste your bot token to the module of the command handler
<a href="https://github.com/MGalaCyber/Discord.js-v14-Handler-Template">
   <img src="https://media.discordapp.net/attachments/886927451387727874/1018818986173005834/unknown.png" width="50%"></img>
   <img src="https://media.discordapp.net/attachments/886927451387727874/1018819081471791104/unknown.png" width="30%"></img>
   <img src="https://media.discordapp.net/attachments/886927451387727874/1018819251513077800/unknown.png" width="50%"></img>
</a>

- Now go to `OAuth2 > URL Generator` and choise option like image bellow. For Permission you can custom with [Calculator Permission](https://discordapi.com/permissions.html). Then copy the invite url and paste to browser and invite bot to your discord server.
<a href="https://github.com/MGalaCyber/Discord.js-v14-Handler-Template">
   <img src="https://media.discordapp.net/attachments/886927451387727874/1018820522689179658/unknown.png" width="50%"></img>
   <img src="https://media.discordapp.net/attachments/886927451387727874/1018820934813089822/unknown.png" width="50%"></img>
</a>

## ⚙ Configuration
- ⚠ Never share your tokens or api keys publicly
- Create and Modify `.env` and fill out the values:
```env
TOKEN="discord-bot-token"
MONGO_URI="your-mongoose-databases"
```
- And then config other variables in `settings/config.json`