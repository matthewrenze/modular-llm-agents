--- user ---
Task: Welcome to TextWorld! First of all, look and see that the antique trunk within the bedroom is opened. And then, recover the old key from the antique trunk inside the bedroom. And then, unlock the wooden door with the old key. After that, open the wooden door. And then, try to go east. Next, open the screen door. And then, venture east. Following that, make an effort to move south. Once you finish that, recover the half of a bag of chips from the floor of the garden. After you have picked up the half of a bag of chips, head north. After that, travel west. And then, rest the half of a bag of chips on the stove within the kitchen. And once you've done that, you win!

History:
  Step 1: start → location = bedroom
  Step 2: open antique trunk → antique trunk = open
  Step 3: take old key from antique trunk → inventory += old key
  Step 4: unlock wooden door with old key → wooden door = unlocked
  Step 5: open wooden door → wooden door = open
  Step 6: go east → location = kitchen
  Step 7: open screen door → screen door = open
  Step 8: go east → location = backyard

Memories:
  bedroom: rooms = {east = kitchen}, doors = {east = wooden door}
  wooden door: location = bedroom, direction = east, state = open
  old key: location = inventory
  kitchen: rooms = {west = bedroom, north = ?, south = ?, east = backyard}, doors = {east = screen door}
  screen door: location = kitchen, direction = east, state = open
  backyard: rooms = {west = kitchen, south = ?}

Step: 9 of 20
Environment:
  Feedback: You are in a garden. A typical kind of place. You don't like doors? Why not try going north, that entranceway is unguarded. There is a bell pepper, a half of a bag of chips, a lettuce and a shovel on the floor.
  Location: Garden
  Description: You are in a garden. A typical kind of place. You don't like doors? Why not try going north, that entranceway is unguarded. There is a bell pepper, a half of a bag of chips, a lettuce and a shovel on the floor.
  Inventory: You are carrying: an old key.
  Capacity: 1 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
garden: rooms = {north = backyard}
backyard: rooms = {west = kitchen, south = garden}

