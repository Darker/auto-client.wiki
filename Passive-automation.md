Passive automation allows the program to silently wait for certain situations and do something when they occur. For example, it can wait until you start PVP.net patcher and automatically click launch. These automations can be enabled or disabled as you wish.

# Icon indicators

Every task will show one of three icons:

 - ![red square](https://raw.githubusercontent.com/Darker/auto-client/master/resources/stopped.png) **Stopped**

   This means that the action was disabled and will never run. If you disable running action it will be stopped immediately.
 - ![orange vertical lines](https://raw.githubusercontent.com/Darker/auto-client/master/resources/paused.png) **Paused**

   Indicates action that is enabled and will be started under the right circumstances.
 - ![green play icon](https://raw.githubusercontent.com/Darker/auto-client/master/resources/running.png) **Running**

   Indicates that this action is running right now. While most actions do take just few seconds, some might last longer.

# Implemented actions

Every action has slightly different behaviour which will be described bellow.

## Auto launch

Will automatically press Launch when PVP patcher starts and the launch button is available. Great to automatically enter game when waiting for updates.

To login on different server, you'll need to disable this temporarily.

## Auto queue

After game, this robot will automatically call defined text (if any text was defined), such as *GG wp*. After this, robot will try to requeue you. Doesn't work with custom games and team-builder (because teambuilder always requires you to select champion).

