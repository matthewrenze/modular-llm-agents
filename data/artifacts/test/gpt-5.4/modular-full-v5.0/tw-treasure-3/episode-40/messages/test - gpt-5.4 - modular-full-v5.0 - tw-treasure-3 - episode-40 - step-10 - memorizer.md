--- user ---
Task: Welcome to TextWorld! First step, attempt to move west. Once you manage that, travel north. Next, make an attempt to head north. Then, try to go east. Then, make an effort to go north. After that, try to head east. With that over with, go south. And then, make an attempt to take a trip south. And then, recover the mouse from the stand within the study. That's it!

History:
  Step 1: start → location = spare room
  Step 2: go west → location = launderette
  Step 3: go north → location = shower
  Step 4: go north → location = cellar
  Step 5: go east → location = bathroom
  Step 6: go north → location = basement
  Step 7: go east → location = kitchen
  Step 8: go south → location = bedroom
  Step 9: go south → location = study

Memories:
  spare room: rooms = {north = ?, east = ?, south = ?, west = launderette}
  launderette: rooms = {east = ?, north = shower, south = ?, west = spare room}
  shower: rooms = {east = ?, north = cellar, south = launderette}
  cellar: rooms = {east = bathroom, north = ?, south = shower}
  bathroom: rooms = {east = ?, north = basement, west = cellar}
  basement: rooms = {east = kitchen, south = bathroom}
  kitchen: rooms = {south = ?, west = basement, north = ?, east = ?, south = bedroom}
  bedroom: rooms = {north = study, south = kitchen, west = ?}
  study: rooms = {east = ?, north = ?, west = ?, south = bedroom}
  mouse: location = {room = study, on = stand}

Step: 10 of 20
Environment:
  Feedback: You take the mouse from the stand. Your score has just gone up by one point. *** The End *** You scored 1 out of a possible 1, in 10 turns. Would you like to RESTART, RESTORE a saved game, QUIT or UNDO the last command? >
  Location: Study
  Description: You've just sauntered into a study. You begin to take stock of what's here. You lean against the wall, inadvertently pressing a secret button. The wall opens up to reveal a case. You see a stand. The stand is normal. But the thing is empty, unfortunately. There is an open hatch leading east. You don't like doors? Why not try going north, that entranceway is unblocked. You need an unguarded exit? You should try going west.
  Inventory: You are carrying: a mouse.
  Capacity: 1 of 10 items
  Score: 1 of 1
  Done: True



--- assistant ---
mouse: location = inventory
study: rooms = {east = ?, north = ?, west = ?, south = bedroom}

