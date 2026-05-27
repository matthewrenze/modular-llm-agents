--- user ---
Task: Welcome to TextWorld! Here is how to play! First of all, make an attempt to venture east. Once you accomplish that, doublecheck that the door is wide open. After you have pulled open the door, head south. With that accomplished, move west. And then, head west. And then, make an effort to go to the west. After that, venture south. Once you finish that, take the pear from the cabinet. And once you've done that, you win!

History:
  Step 1: start → location = bar
  Step 2: go east → location = vault
  Step 3: open door → door = open
  Step 4: go south → location = scullery
  Step 5: go west → location = launderette
  Step 6: go west → location = bedroom

Memories:
  bar: rooms = {east = vault}
  vault: rooms = {west = bar, south = scullery}, doors = {south = door}
  door: location = vault, direction = south, state = open
  scullery: rooms = {north = vault, west = launderette}
  launderette: rooms = {east = scullery, west = bedroom}
  bedroom: rooms = {east = launderette, north = ?, south = ?, west = ?}

Step: 7 of 20
Environment:
  Feedback: Well, here we are in a garage. There is an unguarded exit to the east. You need an unblocked exit? You should try going north. There is an unguarded exit to the south.
  Location: Garage
  Description: Well, here we are in a garage. There is an unguarded exit to the east. You need an unblocked exit? You should try going north. There is an unguarded exit to the south.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
bedroom: rooms = {east = launderette, north = ?, south = ?, west = garage}
garage: rooms = {east = bedroom, north = ?, south = ?}

