--- user ---
Task: Welcome to TextWorld! Here is how to play! First of all, venture north. Once you manage that, make an attempt to move north. And then, make an attempt to go west. Following that, make an attempt to head west. After that, make an effort to go to the south. With that done, make an attempt to go to the west. With that accomplished, attempt to go west. And then, move west. If you can succeed at that, make an attempt to venture north. After that, retrieve the coin from the floor of the cookhouse. And once you've done that, you win!

History:
  Step 1: start → location = closet
  Step 2: go north → location = lounge
  Step 3: go north → location = cellar
  Step 4: go west → location = bar
  Step 5: go west → location = dish-pit

Memories:
  closet: rooms = {north = lounge, west = ?}
  lounge: rooms = {north = cellar, south = closet, west = ?}
  cellar: rooms = {east = lounge, south = ?, west = bar}
  bar: rooms = {east = cellar, north = ?, west = dish-pit}
  dish-pit: rooms = {east = bar, north = ?, south = ?}

Step: 6 of 20
Environment:
  Feedback: You are in a steam room. A normal kind of place. You start to take note of what's in the room. You need an unguarded exit? You should try going north. There is an unguarded exit to the south. There is an unblocked exit to the west.
  Location: Steam Room
  Description: You are in a steam room. A normal kind of place. You start to take note of what's in the room. You need an unguarded exit? You should try going north. There is an unguarded exit to the south. There is an unblocked exit to the west.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
steam room: rooms = {north = ?, south = dish-pit, west = ?}
dish-pit: rooms = {east = bar, north = steam room, south = ?}

