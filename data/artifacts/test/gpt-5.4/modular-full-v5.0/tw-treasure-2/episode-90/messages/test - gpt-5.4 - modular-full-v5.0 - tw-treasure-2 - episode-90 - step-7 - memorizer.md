--- user ---
Task: Welcome to TextWorld! Here is how to play! First stop, take a trip west. Next, look and see that the passageway in the vault is wide open. If you have pulled open the passageway, try to take a trip west. And then, go to the south. Next, try to go east. And then, venture east. And then, open the gate. And then, venture south. Once you finish that, pick-up the latchkey from the floor of the cookhouse. Once that's all handled, you can stop!

History:
  Step 1: start → location = workshop
  Step 2: go west → location = vault
  Step 3: look → failure = passageway is closed
  Step 4: open passageway → passageway = open
  Step 5: go west → location = pantry
  Step 6: go south → location = salon

Memories:
  workshop: rooms = {west = vault}
  keycard: location = {room = workshop, on = desk}
  vault: rooms = {west = pantry, south = ?, east = workshop}, doors = {west = passageway, south = gateway}
  passageway: location = vault, direction = west, state = open
  gateway: location = vault, direction = south, state = open
  pantry: rooms = {east = vault, north = ?, south = salon}
  salon: rooms = {east = ?, north = ?, south = pantry}

Step: 7 of 20
Environment:
  Feedback: Look around you. Take it all in. It's not every day someone gets to be in a recreation zone. There is an open portal leading east. There is an open gateway leading north. You don't like doors? Why not try going west, that entranceway is unblocked.
  Location: Recreation Zone
  Description: Look around you. Take it all in. It's not every day someone gets to be in a recreation zone. There is an open portal leading east. There is an open gateway leading north. You don't like doors? Why not try going west, that entranceway is unblocked.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
recreation zone: rooms = {east = ?, north = ?, west = ?}
salon: rooms = {east = recreation zone, north = ?, south = pantry}

