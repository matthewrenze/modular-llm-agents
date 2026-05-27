--- user ---
Task: Hey, thanks for coming over to the TextWorld today, there is something I need you to do for me. First thing I need you to do is to make an effort to move north. After that, doublecheck that the gateway is wide open. And then, make an effort to go to the east. And then, go to the south. Then, try to move east. And then, go to the south. That done, make an effort to take a trip south. Once you succeed at that, take a trip west. And then, travel west. After that, move south. After that, make an effort to head east. With that over with, pick up the mat from the floor of the shower. That's it!

History:
  Step 1: start → location = workshop
  Step 2: go north → location = salon
  Step 3: open gateway → gateway = open
  Step 4: go east → location = cookhouse
  Step 5: go south → location = studio
  Step 6: go east → location = dish-pit

Memories:
  workshop: rooms = {north = salon}
  salon: rooms = {south = workshop, east = cookhouse}
  gateway: location = salon, direction = east, state = open
  cookhouse: rooms = {west = salon, south = studio}, doors = {west = gateway, south = hatch}
  hatch: location = cookhouse, direction = south, state = open
  studio: rooms = {north = cookhouse, east = dish-pit}, doors = {north = hatch, east = portal}
  portal: location = studio, direction = east, state = open
  dish-pit: rooms = {south = ?, west = studio}, doors = {south = gate, west = portal}
  gate: location = dish-pit, direction = south, state = open

Step: 7 of 20
Environment:
  Feedback: You arrive in a bedchamber. An ordinary one. You see a bench. Make a note of this, you might have to put stuff on or in it later on. The bench is ordinary. But oh no! there's nothing on this piece of garbage. What, you think everything in TextWorld should have stuff on it? There is an open door leading east. There is an open gate leading north. You don't like doors? Why not try going south, that entranceway is unblocked.
  Location: Bedchamber
  Description: You arrive in a bedchamber. An ordinary one. You see a bench. Make a note of this, you might have to put stuff on or in it later on. The bench is ordinary. But oh no! there's nothing on this piece of garbage. What, you think everything in TextWorld should have stuff on it? There is an open door leading east. There is an open gate leading north. You don't like doors? Why not try going south, that entranceway is unblocked.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
bedchamber: rooms = {north = dish-pit, east = ?, south = ?}, doors = {north = gate}
dish-pit: rooms = {south = bedchamber, west = studio}, doors = {south = gate, west = portal}

