Program tries to determine current PVP.net state real-time, rather than remembering states as other programs do. The application therefore defines several screens that are automated and should be able to switch from one another. Bellow, I'll try to describe what actions will program take on different screens:

# Home screen

On home screen, application will look for `Accept` button or `Join Group` button and press them, automatically accepting found game.

# Teambuilder - solo

In solo teambuilder, application will automatically press `Ready` when the room is full of players. The application is terminated if the `Game will start in...` countdown is detected. If team-builder screen disappears, application assumes home screen.

# Teambuilder - captain

Players that join the group will be automatically accepted. For every player, welcome message can be sent. This feature is discouraged however, as it looks very suspicious. When all players are present in lobby, another message can be sent to encourage them to press `Ready`. Once everybody is ready, application will press start button.

# Blind pick lobby

Defined call lane text will be called and defined champion name will be searched. After this, runes, masteries and summoner spells will be set if configured. After configuring everything, the program will wait until the game starts. If the game lobby disappears and the game doesn't start, the program will assume that the team was disbanded and that you're waiting for another game.

# Invite lobby

If enabled, application will wait for all invited friends to accept or decline and then start the game automatically. If someone leaves the invite pending, the game will not be started.