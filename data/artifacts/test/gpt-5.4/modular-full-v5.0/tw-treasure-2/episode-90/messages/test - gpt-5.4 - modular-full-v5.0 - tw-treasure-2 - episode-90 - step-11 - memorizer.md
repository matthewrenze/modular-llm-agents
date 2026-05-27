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
  Step 10: go south → location = cookhouse

Memories:
  workshop: rooms = {west = vault}
  keycard: location = {room = workshop, on = desk}
  vault: rooms = {west = pantry, south = ?, east = workshop}, doors = {west = passageway, south = gateway}
  passageway: location = vault, direction = west, state = open
  gateway: location = vault, direction = south, state = open
  pantry: rooms = {east = vault, north = ?, south = salon}
  salon: rooms = {east = recreation zone, north = ?, south = pantry}
  recreation zone: rooms = {east = closet, north = ?, west = ?}
  closet: rooms = {south = cookhouse, west = recreation zone}, doors = {south = gate}
  gate: location = closet, direction = south, state = open
  cookhouse: rooms = {north = closet, west = ?}
  latchkey: location = {room = cookhouse, on = floor}

Step: 11 of 20
Environment:
  Feedback: You pick up the latchkey from the ground. Your score has just gone up by one point. *** The End *** You scored 1 out of a possible 1, in 11 turns. Would you like to RESTART, RESTORE a saved game, QUIT or UNDO the last command? >
  Location: Cookhouse
  Description: You have stumbled into the most normal of all possible cookhouses. There is an open gate leading north. There is an open door leading west.
  Inventory: You are carrying: a latchkey.
  Capacity: 1 of 10 items
  Score: 1 of 1
  Done: True



--- assistant ---
latchkey: location = inventory
cookhouse: rooms = {north = closet, west = ?}, doors = {north = gate, west = door}

