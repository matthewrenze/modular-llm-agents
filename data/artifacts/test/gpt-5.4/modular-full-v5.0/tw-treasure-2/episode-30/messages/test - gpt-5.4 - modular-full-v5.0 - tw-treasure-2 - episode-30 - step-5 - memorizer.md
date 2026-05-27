--- user ---
Task: Welcome to TextWorld! Here is your task for today. First stop, make an attempt to travel east. Once you get through with that, ensure that the gate in the kitchenette is open. Then, make an attempt to head east. Okay, and then, lift the licorice strip from the floor of the office. Once that's all handled, you can stop!

History:
  Step 1: start → location = bathroom
  Step 2: go east → location = kitchenette
  Step 3: open gate → gate = open
  Step 4: go east → location = office

Memories:
  bathroom: rooms = {east = kitchenette, south = ?}
  kitchenette: rooms = {west = bathroom, east = office}, doors = {east = gate}
  gate: location = kitchenette, direction = east, state = open
  office: rooms = {west = kitchenette, south = ?, north = ?}
  licorice strip: location = {room = office, on = floor}

Step: 5 of 20
Environment:
  Feedback: You pick up the licorice strip from the ground. Your score has just gone up by one point. *** The End *** You scored 1 out of a possible 1, in 5 turns. Would you like to RESTART, RESTORE a saved game, QUIT or UNDO the last command? >
  Location: Office
  Description: You find yourself in an office. An usual kind of place. There is an open gate leading west. There is an open portal leading south. You need an unguarded exit? You should try going north.
  Inventory: You are carrying: a licorice strip.
  Capacity: 1 of 10 items
  Score: 1 of 1
  Done: True



--- assistant ---
licorice strip: location = inventory

