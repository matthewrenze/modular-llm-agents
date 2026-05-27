--- user ---
Task: Welcome to TextWorld! Here is how to play! First of all, venture north. Once you manage that, make an attempt to move north. And then, make an attempt to go west. Following that, make an attempt to head west. After that, make an effort to go to the south. With that done, make an attempt to go to the west. With that accomplished, attempt to go west. And then, move west. If you can succeed at that, make an attempt to venture north. After that, retrieve the coin from the floor of the studio. And once you've done that, you win!

History:
  Step 1: start → location = closet
  Step 2: go north → location = lounge
  Step 3: go north → location = cellar

Memories:
  closet: rooms = {north = lounge, east = ?, west = ?}
  lounge: rooms = {east = ?, north = cellar, south = closet, west = ?}
  cellar: rooms = {east = ?, north = ?, south = lounge, west = ?}

Step: 4 of 20
Environment:
  Feedback: You arrive in a bar. An usual kind of place. You need an unblocked exit? You should try going east. There is an exit to the north. Don't worry, it is unblocked. You need an unguarded exit? You should try going south. You need an unblocked exit? You should try going west.
  Location: Bar
  Description: You arrive in a bar. An usual kind of place. You need an unblocked exit? You should try going east. There is an exit to the north. Don't worry, it is unblocked. You need an unguarded exit? You should try going south. You need an unblocked exit? You should try going west.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
bar: rooms = {north = ?, east = ?, south = ?, west = ?}
cellar: rooms = {east = ?, north = ?, south = lounge, west = bar}

