# Rewardssystem

The rewardsystem is a simple system for you, that can be used to reward a player after he verified himself. You can only add commands at the momemt to the system. **IMPORTANT** the commands will be executed in the BungeeCord console, so no bukkit commands will work as commands.
An example of multiply commands is listed below.

````
verified:
  commands:
    - "glist"
    - "lpb user %player% parent addtemp verified 10h"
````

For placeholders only %player% work at the moment, if you have any ideas for new placeholders, let me know.