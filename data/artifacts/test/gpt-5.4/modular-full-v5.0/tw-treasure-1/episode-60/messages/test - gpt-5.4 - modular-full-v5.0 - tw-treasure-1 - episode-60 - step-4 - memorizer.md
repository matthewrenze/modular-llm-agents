--- user ---
Task: I hope you're ready to go into rooms and interact with objects, because you've just entered TextWorld! First off, if it's not too much trouble, I need you to head west. And then, make an effort to travel north. With that over with, lift the nest of insects from the floor of the pantry. Alright, thanks!

History:
  Step 1: start → location = vault
  Step 2: go west → location = sauna
  Step 3: go north → location = pantry

Memories:
  vault: rooms = {north = ?, west = sauna}
  key: location = {room = vault, on = floor}
  sauna: rooms = {east = vault, north = pantry, south = ?}
  pantry: rooms = {south = sauna}
  nest of insects: location = {room = pantry, on = floor}

Step: 4 of 20
Environment:
  Feedback: You pick up the nest of insects from the ground. Your score has just gone up by one point. *** The End *** You scored 1 out of a possible 1, in 4 turns. Would you like to RESTART, RESTORE a saved game, QUIT or UNDO the last command? >
  Location: Pantry
  Description: You are in a pantry. A typical one. There is an unguarded exit to the south.
  Inventory: You are carrying: a nest of insects.
  Capacity: 1 of 10 items
  Score: 1 of 1
  Done: True



--- assistant ---
nest of insects: location = inventory

