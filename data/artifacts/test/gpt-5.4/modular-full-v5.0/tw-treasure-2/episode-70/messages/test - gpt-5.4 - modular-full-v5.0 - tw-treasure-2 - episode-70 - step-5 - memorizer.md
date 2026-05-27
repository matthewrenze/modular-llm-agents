--- user ---
Task: Get ready to pick stuff up and put it in places, because you've just entered TextWorld! First of all, you could, like, head west. Then, move south. And then, doublecheck that the hatch within the laundry place is ajar. And then, try to venture west. Then, ensure that the gate is open. And then, take a trip west. Then, pick up the legume from the floor of the spare room. Got that? Good!

History:
  Step 1: start → location = cubicle
  Step 2: go west → location = cookery
  Step 3: go south → location = laundry place
  Step 4: open hatch → hatch = open

Memories:
  cubicle: rooms = {west = cookery}
  cookery: rooms = {south = laundry place, east = cubicle, north = ?, west = ?}
  laundry place: rooms = {north = cookery, west = ?}, doors = {west = hatch}
  hatch: location = laundry place, direction = west, state = open

Step: 5 of 20
Environment:
  Feedback: You are in a bedroom. A typical kind of place. You make out a bed stand! The bed stand is ordinary. But the thing hasn't got anything on it. This always happens, here in TextWorld! There is an open hatch leading east. There is a closed gate leading west.
  Location: Bedroom
  Description: You are in a bedroom. A typical kind of place. You make out a bed stand! The bed stand is ordinary. But the thing hasn't got anything on it. This always happens, here in TextWorld! There is an open hatch leading east. There is a closed gate leading west.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
bedroom: rooms = {east = laundry place, west = ?}, doors = {east = hatch, west = gate}
laundry place: rooms = {north = cookery, west = bedroom}, doors = {west = hatch}
gate: location = bedroom, direction = west, state = closed

