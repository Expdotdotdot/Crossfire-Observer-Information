# CROSSFIRE Observer Setup

<sub>Looking for production setup? That can be found [here](https://github.com/Expdotdotdot/Crossfire-Producer-Information)</sub>

## Simple Setup
* Download [CrossfireObserver.cfg](https://github.com/Expdotdotdot/Crossfire-Observer-Information/blob/main/CrossfireObserver.cfg) and place it into your CS2 cfg folder
  > _Steam\steamapps\common\Counter-Strike Global Offensive\game\csgo\cfg_
* Download GRID GSI files located in the staff drive
  > Place the correct GSI into _Steam\steamapps\common\Counter-Strike Global Offensive\game\csgo\cfg_

  > Number will be communicated before broadcast

  > ## **DELETE FROM FOLDER AFTER YOU FINISH**
* Launch MyHUD and go through first time setup if needed
  > Use login info located in the Staff Schedule sheet.

  > Double check that settings are correct -> [MyHUD Configuration Settings](https://github.com/Expdotdotdot/Crossfire-Observer-Information/blob/7b4d58d0233ebceae39078e9925d6943e9468cf1/docs/MyHUD%20Config.md)

  > Fullscreen minimap can be opened in a browser using this link -> http://localhost:36364/minimap/index.html#/minimap

  > ## **LOGOUT AFTER YOU FINISH**
* Launch game using [HLAE](https://github.com/advancedfx/advancedfx)
  > Read HLAE documentation if unsure how to launch
* Before entering server, type `exec CrossfireObserver` into the console
* Join server using IP provided by admin team
  > If using regular in-game console, hide game from feed when entering IP
  > ## **Take care not to leak IP**
* After all 10 players have joined the server type `exec sync` in console to sync/correct player names in-game
* Start observing!!!

## Additional Info
### Faceit/ESEA Coaches
- **This command must be set to 0 --> *spec_usenumberkeys_nobinds 0*** (already in CrossfireObserver.cfg)

- Use the command --> *spec_player* followed by the player name to spectate the player that is not on 0-9, if the player name contains spaces "quotations" are necessary

  > **Ex**: bind 9 spec_player "Very Cool Username"
  
  > **Note**: If a player's name starts with a number, this **WILL NOT WORK**

- Alternatively, if you are using HLAE, you can print the player slot numbers in your console with this command --> **mirv_deathmsg help players**

  > **Ex**: bind 9 spec_player 11

  > **Note**: HLAE counts from 0 so you will have to +1 to the slot number

- If a players name starts with a number and you don't use HLAE, you will have to manually check all numbers

  > **Ex**: spec_player "1-14"

- **OR** you can use Chezpuf's observer rebind tool: https://github.com/Chezpuf/observer-bind-tool

- **OR OR** you can use paper's HOT that has a rebinding feature: https://github.com/papesgit/hot
