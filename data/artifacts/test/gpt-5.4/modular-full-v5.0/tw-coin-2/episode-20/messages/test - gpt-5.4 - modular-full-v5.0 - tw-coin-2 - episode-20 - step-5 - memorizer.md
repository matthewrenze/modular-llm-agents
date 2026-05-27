--- user ---
Task: Hey, thanks for coming over to the TextWorld today, there is something I need you to do for me. First step, try to go to the west. With that accomplished, make an effort to venture south. Then, head east. Then, move south. And then, go south. And then, move south. Okay, and then, make an attempt to go to the east. And then, make an effort to take a trip east. And then, make an attempt to venture south. That done, attempt to head west. Once you get around to doing that, move north. With that over with, move north. After that, attempt to travel east. Then, move east. And then, venture north. And then, attempt to move west. Once you do that, make an attempt to head north. With that accomplished, try to venture east. Then, move east. Then, pick-up the coin from the floor of the canteen. And once you've done that, you win!

History:
  Step 1: start → location = cookhouse
  Step 2: go west → location = laundry place
  Step 3: go south → location = vault
  Step 4: go east → location = bedroom

Memories:
  cookhouse: rooms = {north = ?, west = laundry place}
  laundry place: rooms = {east = cookhouse, south = vault, west = ?}
  vault: rooms = {east = bedroom, north = ?, west = laundry place}
  bedroom: rooms = {north = ?, south = ?, west = vault}

Step: 5 of 30
Environment:
  Feedback: You arrive in a steam room. A normal one. You need an unblocked exit? You should try going east. There is an exit to the north. Don't worry, it is unblocked. There is an unguarded exit to the south.
  Location: Steam Room
  Description: You arrive in a steam room. A normal one. You need an unblocked exit? You should try going east. There is an exit to the north. Don't worry, it is unblocked. There is an unguarded exit to the south.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
steam room: rooms = {north = ?, south = ?, east = ?, north = ?, south = ?, east = ?}
bedroom: rooms = {north = steam room, south = ?, west = vault}

