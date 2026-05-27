--- user ---
Task: Welcome to another fast paced game of TextWorld! Here is how to play! First step, venture west. Then, make an effort to head south. Okay, and then, make an attempt to go to the west. After that, move north. Okay, and then, recover the passkey from the floor of the vault. That's it!

History:
  Step 1: start → location = salon
  Step 2: go west → location = workshop
  Step 3: go south → location = pantry

Memories:
  salon: rooms = {west = workshop}
  keycard: location = {room = salon, on = floor}
  workshop: rooms = {east = salon, south = pantry, west = ?}
  pantry: rooms = {north = ?, west = ?, east = workshop}

Step: 4 of 20
Environment:
  Feedback: You find yourself in a recreation zone. A typical one. I guess you better just go and list everything you see here. There is an exit to the east. Don't worry, it is unguarded. You need an unblocked exit? You should try going north.
  Location: Recreation Zone
  Description: You find yourself in a recreation zone. A typical one. I guess you better just go and list everything you see here. There is an exit to the east. Don't worry, it is unguarded. You need an unblocked exit? You should try going north.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
workshop: rooms = {east = salon, south = pantry, west = recreation zone}
pantry: rooms = {north = ?, west = recreation zone, east = workshop}
recreation zone: rooms = {east = pantry, north = ?}

