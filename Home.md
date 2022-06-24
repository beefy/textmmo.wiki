Welcome to the project_title_here wiki!

# Login screen
The login screen is used for both logging in if you already have an account and signing up if you do not have an account. Simply enter both fields and press the "enter" key. If the user does not exist, it will be created. If the user does exist and you entered the wrong password, you will get a brief error message, and you will need to try again with a different username if you want to signup a new user.

# Commands

### Movement
Movement commands cost energy. Running is twice as fast as walking but it wakes four times as much energy. When out of energy, you need to `sit down` or `lay down` to rest and regenerate energy. When laying down you cannot turn around, so you are more vulnerable, but you regenerate energy twice as fast. As soon as you stand up after laying/sitting, your energy will be replenished depending on how long you were resting. 20 seconds of sitting or 10 seconds of laying will regenerate you from 0% energy to 100% energy. 

Other players can see you move if you are within their eyesight. Each player's field of view is 135 degrees. 

 - `walk forward`: Move 1 unit forward
 - `walk left`: Turn 90 degrees left and then walk forward
 - `walk right`: Turn 90 degrees right and then walk forward
 - `run forward`: Move 2 units forward
 - `run left`: Turn 90 degrees left and then run forward
 - `run right`: Turn 90 degrees right and then run forward
 - `swim forward`: Swim forward. Only works on water
 - `swim left`: Turn 90 degrees left and swim forward. Only works on water.
 - `swim right`: Turn 90 degrees right and swim forward. Only works on water.
 - `turn slight left`: Turn 30 degrees left
 - `turn left`: Turn 60 degrees left
 - `turn hard left`: Turn 90 degrees left
 - `turn slight right`: Turn 30 degrees right
 - `turn right`: Turn 60 degrees right
 - `turn hard right`: Turn 90 degrees right
 - `turn around`: Turn 180 degrees around, facing backwards
 - `turn to face north`: Reset your angle to face north
 - `turn to face south`: Reset your angle to face south
 - `turn to face east`: Reset your angle to face east
 - `turn to face west`: Reset your angle to face west
 - `turn a little to the right`: Turn a small and random amount to the right (between 0 and PI/6 radian degrees)
 - `turn a little to the left`: Turn a small and random amount to the left (between 0 and PI/6 radian degrees)
 - `turn to face west`: Reset your angle to face west
 - `sit down`: Regenerates energy slowly. Can only be done from a standing or laying down position beforehand. You can turn while sitting. Cannot be done while swimming.
 - `lay down`: Regenerates energy quickly. Can only be done from a standing or sitting down position beforehand. You can not turn while laying down. Cannot be done while swimming.

### Admins
These commands are only available to admin users

 - `teleport to <email>`: Teleport to a user. Will place you in front of them, facing each other. It will also notify them that you teleported there
 - `ban <email>`: Ban a user. This will disconnect them immediately if they are playing and prevent them from logging back in.

### Attacking
Attacks cost energy to perform. Your target (another player or an NPC) must be close enough to you for a hit to land successfully. You also need to be facing them. If you are hurt enough by attacks you will die and respawn.
 - `punch`: Attack the player in front of you

### Speaking
Speaking does not cost energy. Other players can hear you speak even if you are behind them, but you have to be close enough to them. Yelling can be heard 5 times farther away and whispering can only be heard 5 times closer that regular speaking.

 - `say <message>`: Talk in a normal speaking voice
 - `yell <message>`: Talk loudly
 - `whisper <message>`: Talk quietly

### Other

 - `exit`: Stop playing
 - `vibe check`: Get status of the player, including energy and health level
 - `look`: View the environment
 - `check patch notes`: List the recent patch notes
 - `help` or `?`: Display a help message and a link to this wiki
 - `commit suicide`: Die and respawn
 - `report`: nearby users will be flagged for admin review