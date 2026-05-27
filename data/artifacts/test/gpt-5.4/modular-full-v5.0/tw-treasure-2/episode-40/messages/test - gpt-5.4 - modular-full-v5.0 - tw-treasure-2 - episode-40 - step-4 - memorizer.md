--- user ---
Task: It's time to explore the amazing world of TextWorld! Here is how to play! First stop, go south. And then, make an attempt to venture east. And then, try to travel south. Once you finish that, try to go west. If you can succeed at that, retrieve the broom from the floor of the bathroom. Alright, thanks!

History:
  Step 1: start → location = kitchen
  Step 2: go south → location = bedroom
  Step 3: go east → location = cubicle

Memories:
  kitchen: rooms = {south = bedroom, west = ?}
  bedroom: rooms = {north = kitchen, east = cubicle, south = ?, west = ?}
  cubicle: rooms = {south = ?, west = bedroom}

Step: 4 of 20
Environment:
  Feedback: You are in a scullery. A typical one. You begin to take stock of what's here. You make out a cabinet. Now that's what I call TextWorld! There is an exit to the north. Don't worry, it is unblocked. You need an unguarded exit? You should try going west.
  Location: Scullery
  Description: You are in a scullery. A typical one. You begin to take stock of what's here. You make out a cabinet. Now that's what I call TextWorld! There is an exit to the north. Don't worry, it is unblocked. You need an unguarded exit? You should try going west.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
cubicle: rooms = {south = scullery, west = bedroom}
scullery: rooms = {north = cubicle, west = ?}

