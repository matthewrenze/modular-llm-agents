--- user ---
Task: Welcome to TextWorld! First of all, look and see that the antique trunk within the bedroom is opened. And then, recover the old key from the antique trunk inside the bedroom. And then, unlock the wooden door with the old key. After that, open the wooden door. And then, try to go east. Next, open the screen door. And then, venture east. Following that, make an effort to move south. Once you finish that, recover the half of a bag of chips from the floor of the garden. After you have picked up the half of a bag of chips, head north. After that, travel west. And then, rest the half of a bag of chips on the stove within the kitchen. And once you've done that, you win!

History:
  Step 1: start → location = bedroom
  Step 2: open antique trunk → antique trunk = open

Step: 3 of 20
Environment:
  Feedback: You take the old key from the antique trunk.
  Location: Bedroom
  Description: You find yourself in a bedroom. A normal one. You can see a closed chest drawer in the corner. You see an antique trunk. Empty! What kind of nightmare TextWorld is this? Look over there! a king-size bed. You shudder, but continue examining the king-size bed. The king-size bed is normal. The king-size bed appears to be empty. Oh! Why couldn't there just be stuff on it? There is a closed wooden door leading east.
  Inventory: You are carrying: an old key.
  Capacity: 1 of 10 items
  Score: 0 of 1
  Done: False
Agent:
  Thought: I have the old key and the wooden door to the east is still closed; the next required step is to unlock that wooden door with the old key before opening it and continuing east.
  Action: unlock wooden door with old key

Step: 4 of 20
Environment:
  Feedback: You unlock wooden door.
  Location: Bedroom
  Description: You find yourself in a bedroom. A normal one. You can see a closed chest drawer in the corner. You see an antique trunk. Empty! What kind of nightmare TextWorld is this? Look over there! a king-size bed. You shudder, but continue examining the king-size bed. The king-size bed is normal. The king-size bed appears to be empty. Oh! Why couldn't there just be stuff on it? There is a closed wooden door leading east.
  Inventory: You are carrying: an old key.
  Capacity: 1 of 10 items
  Score: 0 of 1
  Done: False
Memories:
  bedroom: rooms = {east = ?}, doors = {east = wooden door}
  wooden door: location = bedroom, direction = east, state = {closed, unlocked}
  old key: location = inventory

Plan:
  - [x] Open the antique trunk and take the old key
    - [x] Open the antique trunk
    - [x] Take the old key from the antique trunk
  - [ ] Unlock and open the wooden door
    - [x] Unlock the wooden door with the old key
    - [ ] Open the wooden door
  - [ ] Reach the garden and take the half of a bag of chips
    - [ ] Go east
    - [ ] Open the screen door
    - [ ] Go east
    - [ ] Go south
    - [ ] Take the half of a bag of chips
  - [ ] Return to the kitchen and place the chips on the stove
    - [ ] Go north
    - [ ] Go west
    - [ ] Put the half of a bag of chips on the stove



--- assistant ---
The wooden door is now unlocked but still closed, and opening it is the next required step before heading east toward the kitchen and eventually the garden.

