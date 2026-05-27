--- user ---
Task: Welcome to TextWorld! Here is how to play! First of all, venture north. Once you manage that, make an attempt to move north. And then, make an attempt to go west. Following that, make an attempt to head west. After that, make an effort to go to the south. With that done, make an attempt to go to the west. With that accomplished, attempt to go west. And then, move west. If you can succeed at that, make an attempt to venture north. After that, retrieve the coin from the floor of the kitchen. And once you've done that, you win!

History:
  Step 1: start → location = dish-pit
  Step 2: go north → location = steam room
  Step 3: go north → location = closet
  Step 4: go west → location = study
  Step 5: go west → location = lounge
  Step 6: go south → location = parlor
  Step 7: go west → location = recreation zone
  Step 8: go west → location = cellar
  Step 9: go west → location = bar
  Step 10: go north → location = kitchen

Memories:
  dish-pit: rooms = {north = steam room}
  steam room: rooms = {north = closet, south = dish-pit}
  closet: rooms = {south = steam room, west = study}
  study: rooms = {east = closet, west = lounge}
  lounge: rooms = {east = study, south = parlor}
  parlor: rooms = {north = lounge, west = recreation zone}
  recreation zone: rooms = {east = parlor, west = cellar}
  cellar: rooms = {east = recreation zone, west = bar}
  bar: rooms = {east = cellar, north = kitchen}
  kitchen: rooms = {south = bar}
  coin: location = {room = kitchen, on = floor}

Step: 11 of 20
Environment:
  Feedback: You pick up the coin from the ground. Your score has just gone up by one point. *** The End *** You scored 1 out of a possible 1, in 11 turns. Would you like to RESTART, RESTORE a saved game, QUIT or UNDO the last command? >
  Location: Kitchen
  Description: You find yourself in a kitchen. A typical one. You need an unguarded exit? You should try going south.
  Inventory: You are carrying: a coin.
  Capacity: 1 of 10 items
  Score: 1 of 1
  Done: True



--- assistant ---
coin: location = inventory

