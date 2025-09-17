To utilized any of Toolkits features/add-ons you must first connect to your channels Twitch Chat.

## Channel Details

* Username: Your channel username. Example: If your twitch URL was streamer123, you would input **streamer123**
* Bot Username: If you use a separate account for responding to commands, input that username here. Otherwise you can click on *Same as Channel*
* OAuth Token: You need to authorize access for the *bot* to send messages on your accounts behalf. The link that opens when you press *[New OAuth Token](https://twitchtokengenerator.com/)* will generate access for the account you are currently logged into. If using a separate account, you will need to be logged into that account instead.

Important Change:
* This is an outside link operated by a 3rd party!
* This link now send you to the correct Token generation page and you need to follow these steps
* You will have a popup window that asks if this is bot chat token or user scope token.  Select the BOT CHAT TOKEN!
![BotPic](https://github.com/ekudram/ToolkitCore-Forked/blob/master/toolkitcore/Textures/UI/Wiki/TTG_TokenPopup_1.png)

* The browers will send you to twitch to athorize this.  Click on Authorize.
* At this point you may see a Capcha asking if your not a robot.  You are hopefully not.
* Select the Access Token, this is the best option.  It will give only READ and WRITE to chat options and that is all we need for Toolkit.

## Connection

* Connection Status: Once your channel details are filled out, test that it is working correctly by pressing the connect button. Successful connection should show green connected text.
* Auto Connect on Startup: After configuring channel details for first time, should the bot automatically connect upon game startup
* Allow Viewers to Whisper: Treat whispers to the bot the same as messages in the chat.