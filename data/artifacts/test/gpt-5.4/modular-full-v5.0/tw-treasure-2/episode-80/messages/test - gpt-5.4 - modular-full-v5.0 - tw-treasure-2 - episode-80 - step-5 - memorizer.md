--- user ---
Task: Welcome to TextWorld! Here is how to play! First of all, make an attempt to venture east. Once you accomplish that, doublecheck that the door is wide open. After you have pulled open the door, head south. With that accomplished, move west. And then, head west. And then, make an effort to go to the west. After that, venture south. Once you finish that, take the pear from the cabinet. And once you've done that, you win!

History:
  Step 1: start → location = bar
  Step 2: go east → location = vault
  Step 3: open door → door = open
  Step 4: go south → location = scullery

Memories:
  bar: rooms = {east = vault}
  vault: rooms = {west = bar, south = scullery}, doors = {south = door}
  door: location = vault, direction = south, state = open
  scullery: rooms = {north = vault, west = ?}

Step: 5 of 20
Environment:
  Feedback: You've entered a launderette. Okay, just remember what you're here to do, and everything will go great. There is an open portal leading east. There is an open passageway leading west.
  Location: Launderette
  Description: You've entered a launderette. Okay, just remember what you're here to do, and everything will go great. There is an open portal leading east. There is an open passageway leading west.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
scullery: rooms = {north = vault, west = launderette}
launderette: rooms = {east = scullery, west = ?}

