--- user ---
Task: Welcome to TextWorld! Here is how to play! First stop, take a trip west. Next, look and see that the passageway in the vault is wide open. If you have pulled open the passageway, try to take a trip west. And then, go to the south. Next, try to go east. And then, venture east. And then, open the gate. And then, venture south. Once you finish that, pick-up the latchkey from the floor of the cookhouse. Once that's all handled, you can stop!

History:
  Step 1: start → location = workshop
  Step 2: go west → location = vault
  Step 3: look → failure = passageway is closed

Memories:
  workshop: rooms = {west = vault}
  keycard: location = {room = workshop, on = desk}
  vault: rooms = {west = ?, south = ?, east = workshop}, doors = {west = passageway, south = gateway}
  passageway: location = vault, direction = west, state = closed
  gateway: location = vault, direction = south, state = open

Step: 4 of 20
Environment:
  Feedback: You open passageway.
  Location: Vault
  Description: You find yourself in a vault. A normal kind of place. You make out a locked coffer. There is an open passageway leading west. There is an open gateway leading south. You don't like doors? Why not try going east, that entranceway is unblocked.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
passageway: location = vault, direction = west, state = open

