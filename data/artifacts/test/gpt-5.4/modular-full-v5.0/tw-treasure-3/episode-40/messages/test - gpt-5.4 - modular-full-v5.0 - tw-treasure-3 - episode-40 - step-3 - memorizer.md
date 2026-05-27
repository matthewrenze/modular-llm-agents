--- user ---
Task: Welcome to TextWorld! First step, attempt to move west. Once you manage that, travel north. Next, make an attempt to head north. Then, try to go east. Then, make an effort to go north. After that, try to head east. With that over with, go south. And then, make an attempt to take a trip south. And then, recover the mouse from the stand within the study. That's it!

History:
  Step 1: start → location = spare room
  Step 2: go west → location = launderette

Memories:
  spare room: rooms = {north = ?, east = ?, south = ?, west = launderette}
  launderette: rooms = {east = ?, north = ?, south = ?, west = spare room}

Step: 3 of 20
Environment:
  Feedback: Well how about that, you are in a place we're calling a shower. There is an exit to the east. Don't worry, it is unguarded. There is an exit to the north. Don't worry, it is unguarded. There is an exit to the south. Don't worry, it is unguarded.
  Location: Shower
  Description: Well how about that, you are in a place we're calling a shower. There is an exit to the east. Don't worry, it is unguarded. There is an exit to the north. Don't worry, it is unguarded. There is an exit to the south. Don't worry, it is unguarded.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
shower: rooms = {east = ?, north = ?, south = launderette}
launderette: rooms = {east = ?, north = shower, south = ?, west = spare room}

