--- user ---
Task: Hey, thanks for coming over to the TextWorld today, there is something I need you to do for me. First step, attempt to travel west. Then, venture south. Then, venture west. Okay, and then, retrieve the grape from the floor of the laundry place. Alright, thanks!

History:
  Step 1: start → location = cookery
  Step 2: go west → location = pantry
  Step 3: go south → location = cubicle
  Step 4: go west → location = laundry place

Memories:
  cookery: rooms = {north = ?, west = pantry}
  pantry: rooms = {east = cookery, south = cubicle}
  cubicle: rooms = {north = pantry, west = laundry place}
  laundry place: rooms = {east = cubicle}
  grape: location = {room = laundry place, on = floor}

Step: 5 of 20
Environment:
  Feedback: You pick up the grape from the ground. Your score has just gone up by one point. *** The End *** You scored 1 out of a possible 1, in 5 turns. Would you like to RESTART, RESTORE a saved game, QUIT or UNDO the last command? >
  Location: Laundry Place
  Description: You've just shown up in a laundry place. You begin to take stock of what's in the room. There is an unguarded exit to the east. There is a fondue on the floor.
  Inventory: You are carrying: a grape.
  Capacity: 1 of 10 items
  Score: 1 of 1
  Done: True



--- assistant ---
grape: location = inventory

