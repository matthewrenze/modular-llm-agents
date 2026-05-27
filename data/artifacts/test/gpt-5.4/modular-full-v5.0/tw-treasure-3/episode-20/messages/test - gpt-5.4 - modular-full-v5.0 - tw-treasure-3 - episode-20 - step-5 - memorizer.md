--- user ---
Task: Hey, thanks for coming over to the TextWorld today, there is something I need you to do for me. First off, if it's not too much trouble, I need you to attempt to travel west. After that, move north. Then, take a trip west. And then, go north. After that, recover the burger from the rack inside the laundry place. That's it!

History:
  Step 1: start → location = spare room
  Step 2: go west → location = scullery
  Step 3: go north → location = office
  Step 4: go west → location = studio

Memories:
  spare room: rooms = {north = ?, south = ?, west = scullery}
  scullery: rooms = {east = spare room, north = office, south = ?, west = ?}
  office: rooms = {south = scullery, west = studio}
  studio: rooms = {east = office, north = ?, south = ?, west = ?}

Step: 5 of 20
Environment:
  Feedback: You are in a laundry place. A normal one. You can make out a rack. The rack is ordinary. On the rack you see a burger. You need an unblocked exit? You should try going east. You don't like doors? Why not try going north, that entranceway is unguarded. You need an unguarded exit? You should try going south.
  Location: Laundry Place
  Description: You are in a laundry place. A normal one. You can make out a rack. The rack is ordinary. On the rack you see a burger. You need an unblocked exit? You should try going east. You don't like doors? Why not try going north, that entranceway is unguarded. You need an unguarded exit? You should try going south.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
laundry place: rooms = {east = studio, north = ?, south = ?}
studio: rooms = {east = office, north = laundry place, south = ?, west = ?}
burger: location = {room = laundry place, on = rack}

