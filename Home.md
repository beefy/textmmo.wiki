Welcome to the project_title_here wiki!

# Login screen
The login screen is used for both logging in if you already have an account and signing up if you do not have an account. Simply enter both fields and press the "enter" key. If the user does not exist, it will be created. If the user does exist and you entered the wrong password, you will get a brief error message, and you will need to try again with a different username if you want to signup a new user.

# Commands

### Movement:
Movement commands cost energy. Running is twice as fast as walking but it wakes four times as much energy. When out of energy, you need to `sit down` or `lay down` to rest and regenerate energy. When laying down you cannot turn around, so you are more vulnerable, but you regenerate energy twice as fast. As soon as you stand up after laying/sitting, your energy will be replenished depending on how long you were resting. 20 seconds of sitting or 10 seconds of laying will regenerate you from 0% energy to 100% energy. 

Other players can see you move if you are within their eyesight. Each player's field of view is 135 degrees. 

 - `walk forward`: Move 1 unit forward
 - `walk left`: Turn 90 degrees left and then walk forward
 - `walk right`: Turn 90 degrees right and then walk forward
 - `run forward`: Move 2 units forward
 - `run left`: Turn 90 degrees left and then run forward
 - `run right`: Turn 90 degrees right and then run forward
 - `turn left`: Turn 90 degrees left
 - `turn right`: Turn 90 degrees right
 - `turn around`: Turn 180 degrees around, facing backwards
 - `sit down`: Regenerates energy slowly. Can only be done from a standing or laying down position beforehand. You can turn while sitting.
 - `lay down`: Regenerates energy quickly. Can only be done from a standing or sitting down position beforehand. You can not turn while laying down.

### Speaking:
Speaking does not cost energy. Other players can hear you speak even if you are behind them, but you have to be close enough to them. Yelling can be heard 5 times farther away and whispering can only be heard 5 times closer that regular speaking.

 - `say <message>`: Talk in a normal speaking voice
 - `yell <message>`: Talk loudly
 - `whisper <message>`: Talk quietly

### Other:

 - `exit`: Stop playing
 - `vibe check`: Get status of the player, including energy and health level
 - `look`: View the environment