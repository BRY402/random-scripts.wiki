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
* arguments: (msg: string, player: Player (optional))
* returns: BotResponse: string, Data = {
  Player: Player
  Time_Taken: number
  Credits_Used: number
}
### bot:SetScene // Updates the bot on a new scene
* arguments: (scene: string)
### bot:Exit // Shutdowns the current bot
## Example:
1. local bot = carter.new("YOUR_API_KEY")
2. local Player = owner
3. Player.Chatted:Connect(function(message)
4.   local reply = bot:Send(message,Player) -- passing a player is better to make the bot identify who its talking to
5.   print(Player.Name..": "..message..[==[
6. bot: ]==]..reply)
7. end)