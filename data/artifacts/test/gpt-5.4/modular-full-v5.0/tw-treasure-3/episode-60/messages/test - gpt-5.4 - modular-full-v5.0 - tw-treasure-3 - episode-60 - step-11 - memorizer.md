--- user ---
Task: Hey, thanks for coming over to the TextWorld today, there is something I need you to do for me. First thing I need you to do is to make an effort to move north. After that, doublecheck that the gateway is wide open. And then, make an effort to go to the east. And then, go to the south. Then, try to move east. And then, go to the south. That done, make an effort to take a trip south. Once you succeed at that, take a trip west. And then, travel west. After that, move south. After that, make an effort to head east. With that over with, pick up the mat from the floor of the shower. That's it!

History:
  Step 1: start → location = workshop
  Step 2: go north → location = salon
  Step 3: open gateway → gateway = open
  Step 4: go east → location = cookhouse
  Step 5: go south → location = studio
  Step 6: go east → location = dish-pit
  Step 7: go south → location = bedchamber
  Step 8: go south → location = kitchenette
  Step 9: go west → location = kitchen
  Step 10: go west → location = scullery

Memories:
  workshop: rooms = {north = salon}
  salon: rooms = {south = workshop, east = cookhouse}
  gateway: location = salon, direction = east, state = open
  cookhouse: rooms = {west = salon, south = studio}, doors = {west = gateway, south = hatch}
  hatch: location = cookhouse, direction = south, state = open
  studio: rooms = {north = cookhouse, east = dish-pit}, doors = {north = hatch, east = portal}
  portal: location = studio, direction = east, state = open
  dish-pit: rooms = {south = bedchamber, west = studio}, doors = {south = gate, west = portal}
  gate: location = dish-pit, direction = south, state = open
  bedchamber: rooms = {north = dish-pit, east = kitchenette, south = ?}, doors = {north = gate}
  kitchenette: rooms = {north = bedchamber, south = ?, west = bedchamber, east = ?,}
  kitchen: rooms = {east = ?, south = scullery, west = kitchenette}
  scullery: rooms = {east = ?, north = ?, south = kitchen}
  cucumber: location = {room = scullery, on = chair}

Step: 11 of 20
Environment:
  Feedback: You find yourself in a cellar. A typical one. There is an exit to the east. Don't worry, it is unguarded. There is an exit to the north. Don't worry, it is unblocked.
  Location: Cellar
  Description: You find yourself in a cellar. A typical one. There is an exit to the east. Don't worry, it is unguarded. There is an exit to the north. Don't worry, it is unblocked.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
cellar: rooms = {north = scullery, east = ?}
scullery: rooms = {east = ?, north = cellar, south = kitchen}

