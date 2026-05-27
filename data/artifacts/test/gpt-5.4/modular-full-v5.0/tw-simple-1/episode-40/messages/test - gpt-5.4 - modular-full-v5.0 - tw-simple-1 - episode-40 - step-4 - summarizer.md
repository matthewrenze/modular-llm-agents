--- user ---
Task: You are now playing a profound game of TextWorld! Here is how to play! Your first objective is to open the antique trunk in the bedroom. If you have opened the antique trunk, take the old key from the antique trunk. After that, unlock the wooden door. Then, ensure that the wooden door is open. And then, make an effort to take a trip east. With that over with, doublecheck that the screen door in the kitchen is ajar. Then, go to the east. Next, head south. And then, pick-up the bell pepper from the floor of the garden. If you can get your hands on the bell pepper, make an attempt to head north. And then, move west. Okay, and then, place the bell pepper on the stove. That's it!

History:
  Step 1: start → location = bedroom
  Step 2: open antique trunk → antique trunk = open
  Step 3: take old key from antique trunk → inventory += old key

Step: 3 of 20
Agent:
  Thought: I have the old key, and the next required dependency is the closed wooden door to the east; the best next step is to unlock the wooden door with the old key so I can open it and continue toward the kitchen and garden.
  Action: unlock wooden door with old key

Step: 4 of 20
Environment:
  Feedback: You unlock wooden door.
  Location: Bedroom
  Description: You've just shown up in a bedroom. Let's see what's in here. You see a closed chest drawer. You see an antique trunk. Something scurries by right in the corner of your eye. Probably nothing. The antique trunk is empty, what a horrible day! You see a king-size bed. The king-size bed is usual. However, the king-size bed, like an empty king-size bed, has nothing on it. Aw, and here you were, all excited for there to be things on it! There is a closed wooden door leading east.
  Inventory: You are carrying: an old key.
  Capacity: 1 of 10 items
  Score: 0 of 4
  Done: False



--- assistant ---
unlock wooden door with old key → wooden door = unlocked

