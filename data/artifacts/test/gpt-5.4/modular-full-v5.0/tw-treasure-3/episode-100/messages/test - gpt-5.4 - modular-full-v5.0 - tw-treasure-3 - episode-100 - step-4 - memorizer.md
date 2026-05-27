--- user ---
Task: Hey, thanks for coming over to the TextWorld today, there is something I need you to do for me. First of all, you could, like, make an attempt to go to the south. Next, travel south. Then, take a trip east. And then, recover the passkey from the floor of the sauna. And once you've done that, you win!

History:
  Step 1: start → location = parlor
  Step 2: go south → location = shower
  Step 3: go south → location = attic

Memories:
  parlor: rooms = {north = ?, south = shower, east = ?, west = ?}, doors = {east = door}
  door: location = parlor, direction = east, state = {closed}
  key: location = inventory
  shower: rooms = {north = parlor, east = attic, south = ?, west = ?}
  attic: rooms = {north = ?, east = ?, south = shower}

Step: 4 of 20
Environment:
  Feedback: You've entered a sauna. Okay, just remember what you're here to do, and everything will go great. You don't like doors? Why not try going east, that entranceway is unguarded. There is an exit to the north. Don't worry, it is unblocked. There is an exit to the west. Don't worry, it is unguarded. There is a passkey on the floor.
  Location: Sauna
  Description: You've entered a sauna. Okay, just remember what you're here to do, and everything will go great. You don't like doors? Why not try going east, that entranceway is unguarded. There is an exit to the north. Don't worry, it is unblocked. There is an exit to the west. Don't worry, it is unguarded. There is a passkey on the floor.
  Inventory: You are carrying: a key.
  Capacity: 1 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
attic: rooms = {north = ?, east = sauna, south = shower}
sauna: rooms = {north = ?, west = attic, east = ?}
passkey: location = {room = sauna, on = floor}

