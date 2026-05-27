--- user ---
Task: Welcome to TextWorld! Here is how to play! First stop, take a trip west. Next, look and see that the passageway in the vault is wide open. If you have pulled open the passageway, try to take a trip west. And then, go to the south. Next, try to go east. And then, venture east. And then, open the gate. And then, venture south. Once you finish that, pick-up the latchkey from the floor of the cookhouse. Once that's all handled, you can stop!

History:
  Step 1: start → location = workshop
  Step 2: go west → location = vault
  Step 3: look → failure = passageway is closed
  Step 4: open passageway → passageway = open
  Step 5: go west → location = pantry
  Step 6: go south → location = salon
  Step 7: go east → location = recreation zone
  Step 8: go east → location = closet
  Step 9: open gate → gate = open

Memories:
  workshop: rooms = {west = vault}
  keycard: location = {room = workshop, on = desk}
  vault: rooms = {west = pantry, south = ?, east = workshop}, doors = {west = passageway, south = gateway}
  passageway: location = vault, direction = west, state = open
  gateway: location = vault, direction = south, state = open
  pantry: rooms = {east = vault, north = ?, south = salon}
  salon: rooms = {east = recreation zone, north = ?, south = pantry}
  recreation zone: rooms = {east = closet, north = ?, west = ?}
  closet: rooms = {south = ?, west = recreation zone}, doors = {south = gate}
  gate: location = closet, direction = south, state = open

Step: 10 of 20
Environment:
  Feedback: You have stumbled into the most normal of all possible cookhouses. There is an open gate leading north. There is an open door leading west. There is a latchkey on the floor.
  Location: Cookhouse
  Description: You have stumbled into the most normal of all possible cookhouses. There is an open gate leading north. There is an open door leading west. There is a latchkey on the floor.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
cookhouse: rooms = {north = closet, west = ?}
closet: rooms = {south = cookhouse, west = recreation zone}, doors = {south = gate}
latchkey: location = {room = cookhouse, on = floor}

