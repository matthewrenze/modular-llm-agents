--- user ---
Task: Hey, thanks for coming over to the TextWorld today, there is something I need you to do for me. First stop, venture north. Then, go north. And then, venture west. After that, head south. And then, retrieve the key from the floor of the attic. Once that's all handled, you can stop!

History:
  Step 1: start → location = lounge
  Step 2: go north → location = sauna
  Step 3: go north → location = spare room
  Step 4: go west → location = shower
  Step 5: go south → location = attic

Memories:
  lounge: rooms = {north = sauna}
  sauna: rooms = {north = spare room, south = lounge, west = ?}
  spare room: rooms = {south = sauna, west = shower}
  shower: rooms = {east = spare room, south = attic}
  attic: rooms = {north = ?, east = ?, north = ?, south = shower}
  key: location = {room = attic, on = floor}

Step: 6 of 20
Environment:
  Feedback: You pick up the key from the ground. Your score has just gone up by one point. *** The End *** You scored 1 out of a possible 1, in 6 turns. Would you like to RESTART, RESTORE a saved game, QUIT or UNDO the last command? >
  Location: Attic
  Description: You arrive in an attic. You don't like doors? Why not try going east, that entranceway is unguarded. There is an unguarded exit to the north.
  Inventory: You are carrying: a key.
  Capacity: 1 of 10 items
  Score: 1 of 1
  Done: True



--- assistant ---
key: location = inventory
attic: rooms = {north = ?, east = ?, south = shower}

