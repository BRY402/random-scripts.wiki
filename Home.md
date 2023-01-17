# This stuff is just the carter.lua file functions
### carter.new // Creates a bot
* arguments: (api_key: string, scene: string (optional))
* returns: a new bot
## Using the bot:
### bot.ChatterAdded | Signal
* sends: Player: Player
### bot.Chatted | Signal
* sends: Message: string, Data = {
  Player: Player
  Time_Taken: number
  Credits_Used: number
}
### bot:Send // Sends a message to the bot
* arguments: (msg: string, player: Player)
* returns: BotResponse: string, Data = {
  Player: Player
  Time_Taken: number
  Credits_Used: number
}
### bot:SetScene // Updates the bot on a new scene
* arguments: (scene: string)
### bot:Exit // Shutdowns the current bot