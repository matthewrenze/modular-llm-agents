--- user ---
Task: Welcome to another fast paced game of TextWorld! Here is how to play! First step, venture west. Then, make an effort to head south. Okay, and then, make an attempt to go to the west. After that, move north. Okay, and then, recover the passkey from the floor of the vault. That's it!

History:
  Step 1: start → location = salon
  Step 2: go west → location = workshop
  Step 3: go south → location = pantry
  Step 4: go west → location = recreation zone

Memories:
  salon: rooms = {west = workshop}
  keycard: location = {room = salon, on = floor}
  workshop: rooms = {east = salon, south = pantry, west = recreation zone}
  pantry: rooms = {north = ?, west = recreation zone, east = workshop}
  recreation zone: rooms = {east = pantry, north = ?}

Step: 5 of 20
Environment:
  Feedback: I am stoked to announce that you are now in the vault. You don't like doors? Why not try going east, that entranceway is unblocked. There is an unblocked exit to the south. There is a passkey on the floor.
  Location: Vault
  Description: I am stoked to announce that you are now in the vault. You don't like doors? Why not try going east, that entranceway is unblocked. There is an unblocked exit to the south. There is a passkey on the floor.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
recreation zone: rooms = {east = pantry, north = vault}
vault: rooms = {east = ?, south = recreation zone}
passkey: location = {room = vault, on = floor}

