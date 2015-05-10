# Schematic structure

* Top menu
  * Tools
    * Disable client attention requests
    * Restart as administrator...
    * Prevent Client minimize
    * Debug
      * Detect game lobby
      * Show current screenshot
      * Create remote window
  * Display
    * Show in system tray
    * Minimize to tray
  * Notifications
    * Tray bubble
  * [Passive automation](https://github.com/Darker/auto-client/wiki/Passive-automation)
    * Auto launch
    * Auto queue
    * Auto login
  * Start/stop button
* [Tabs](https://github.com/Darker/auto-client/wiki/GUI-description#tabs)
  * [Blind pick lobby](https://github.com/Darker/auto-client/wiki/GUI-description#blind-pick-lobby)
    * [Champion name](https://github.com/Darker/auto-client/wiki/GUI-description#blind-pick-lobby---champion-name)
       * [Save configuration](https://github.com/Darker/auto-client/wiki/GUI-description#blind-pick-lobby---champion-name---save-settings)
       * [Delete configuration](https://github.com/Darker/auto-client/wiki/GUI-description#blind-pick-lobby---champion-name---delete-settings)
    * [Call text](https://github.com/Darker/auto-client/wiki/GUI-description#blind-pick-lobby---call-text)
    * [Summoner spells](https://github.com/Darker/auto-client/wiki/GUI-description#blind-pick-lobby---summoner-spells)
    * [Rune page](https://github.com/Darker/auto-client/wiki/GUI-description#blind-pick-lobby---rune-page)
    * [Mastery page](https://github.com/Darker/auto-client/wiki/GUI-description#blind-pick-lobby---mastery-page)
  * [Team builder](https://github.com/Darker/auto-client/wiki/GUI-description#team-builder)
    * [Enabled](https://github.com/Darker/auto-client/wiki/GUI-description#team-builder---enabled)
    * Auto-start
    * Greet new player
    * Lock all
  * Invite friends
    * Enabled

# Descriptions

Bellow, see the descriptions for individual items:

## Tabs
### Blind pick lobby
Blind pick lobby is actually any lobby that has the standard 5v5 view. Blind pick lobby will activate on ARAM, blind pick and draft pick lobbies. But in case of draft pick, champion autopick will NOT work.
  
### Blind pick lobby - Champion name
![Blind pick lobby - Champion name](http://i.imgur.com/15rRdLK.png)  
Type the name of the champion you want to be automatically selected when you're matched in blind pick lobby.

### Blind pick lobby - Champion name - Save settings
![Blind pick lobby - Champion name - Save settings](http://i.imgur.com/KmAMtDd.png)  
When you type in a champion name, you will be allowed to save the current blind pick lobby settings for this champion.
### Blind pick lobby - Champion name - Delete settings
![Blind pick lobby - Champion name - Delete settings](http://i.imgur.com/7uXMK8t.png)  
Delete settings for this champion. From now on, the default settings will be used for him.
### Blind pick lobby - Call text
![Blind pick lobby - Call text](http://i.imgur.com/aOY4ea1.png)  
Given text will be called in lobby chat as soon as you appear in standard lobby. If you do not type anything, nothing will be said.
### Blind pick lobby - Summoner spells
![Blind pick lobby - Summoner spells](http://i.imgur.com/31gcuV1.png)   
Will chose the selected summoner spell(s) as you enter the lobby. If you don't want to change the spell(s), select the no spell image.

### Blind pick lobby - Mastery page  
![Blind pick lobby - Mastery page](http://i.imgur.com/Fieaa6j.png)  
Will open the masteries editor and select the mastery page number you have chosen. That means 1 will chose the first mastery in the list.

### Blind pick lobby - Rune page
![Blind pick lobby - Rune page](http://i.imgur.com/XaN6Unh.png)  
Will click on the Runes dropdown and select the item depending on the number you write in. Note that if there's a scroll bar on your rune page list, this feature will probably not work.

---
### Team builder
Team builder can be automated in the therms of automatically clicking all kinds if accept buttons

 - accept new player in lobby
 - press start in lobby
 - press ready in lobby

### Team builder - Enabled
![Team builder - Enabled](http://i.imgur.com/TkJzm7I.png)  
Enable/disable teambuilder functionality. This setting will not have effect if the teambuilder mode is already active. Read more about [teambuilder here](Automation-description#teambuilder---solo).
### Team builder - Auto-Start
![Team builder - Auto-Start](http://i.imgur.com/nNTxtFK.png)  
**Only if captain:** If enabled, the game will be automatically started when everybody clicks Ready button. This only works if you're captain of the team.
### Team builder - Greet new player
![Team builder - Greet new player](http://i.imgur.com/4gUzec6.png)  
**Only if captain:** If contains string that string will be posted when new player joins the room. As the message is allways the same, it's suggested you turn it off or it's gonna look suspicious.

### Team builder - Lock all
![Team builder - Lock all](http://i.imgur.com/PuG3JFD.png)  
**Only if captain:** When the room is full, this text will be called out to motivate players to click Ready button.

