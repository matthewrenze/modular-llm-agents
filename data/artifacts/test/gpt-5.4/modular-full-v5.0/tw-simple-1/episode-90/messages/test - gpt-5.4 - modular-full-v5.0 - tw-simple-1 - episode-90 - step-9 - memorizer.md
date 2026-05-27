--- user ---
Task: Welcome to another exciting session of TextWorld! Here is your task for today. First of all, make it so that the chest drawer is open. After that, recover the old key from the chest drawer. After that, unlock the wooden door. And then, doublecheck that the wooden door is ajar. And then, attempt to venture east. After that, ensure that the screen door within the kitchen is open. Then, try to venture east. That done, go south. With that accomplished, recover the tomato plant from the floor of the garden. And then, make an attempt to move north. And then, go west. Then, put the tomato plant on the stove in the kitchen. Once that's all handled, you can stop!

History:
  Step 1: start → location = bedroom
  Step 2: open chest drawer → chest drawer = open
  Step 3: take old key from chest drawer → inventory += old key
  Step 4: unlock wooden door with old key → wooden door = unlocked
  Step 5: open wooden door → wooden door = open
  Step 6: go east → location = kitchen
  Step 7: open screen door → screen door = open
  Step 8: go east → location = backyard

Memories:
  bedroom: rooms = {east = kitchen}, doors = {east = wooden door}
  wooden door: location = bedroom, direction = east, state = open
  chest drawer: location = {room = bedroom}, state = open
  old key: location = inventory
  kitchen: rooms = {west = bedroom, north = ?, south = ?, east = backyard}, doors = {west = wooden door, east = screen door}
  screen door: location = kitchen, direction = east, state = open
  backyard: rooms = {west = kitchen, south = ?}

Step: 9 of 20
Environment:
  Feedback: You're now in a garden. There is an unguarded exit to the north. There is an apple, a half of a bag of chips, a tomato plant and a shovel on the floor.
  Location: Garden
  Description: You're now in a garden. There is an unguarded exit to the north. There is an apple, a half of a bag of chips, a tomato plant and a shovel on the floor.
  Inventory: You are carrying: an old key.
  Capacity: 1 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
garden: rooms = {north = ?, south = backyard}
backyard: rooms = {west = kitchen, south = garden}
tomato plant: location = {room = garden, on = floor}

