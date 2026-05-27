--- user ---
Task: Welcome to TextWorld! Here is how to play! First of all, venture north. Once you manage that, make an attempt to move north. And then, make an attempt to go west. Following that, make an attempt to head west. After that, make an effort to go to the south. With that done, make an attempt to go to the west. With that accomplished, attempt to go west. And then, move west. If you can succeed at that, make an attempt to venture north. After that, retrieve the coin from the floor of the kitchen. And once you've done that, you win!

History:
  Step 1: start → location = dish-pit
  Step 2: go north → location = steam room
  Step 3: go north → location = closet
  Step 4: go west → location = study
  Step 5: go west → location = lounge
  Step 6: go south → location = parlor

Memories:
  dish-pit: rooms = {north = steam room}
  steam room: rooms = {north = closet, south = dish-pit}
  closet: rooms = {south = steam room, west = study}
  study: rooms = {east = closet, west = lounge}
  lounge: rooms = {east = study, south = parlor}
  parlor: rooms = {north = ?, west = ?, north = ?}

Step: 7 of 20
Environment:
  Feedback: You've just walked into a recreation zone. You need an unblocked exit? You should try going east. There is an exit to the west. Don't worry, it is unblocked.
  Location: Recreation Zone
  Description: You've just walked into a recreation zone. You need an unblocked exit? You should try going east. There is an exit to the west. Don't worry, it is unblocked.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
parlor: rooms = {north = lounge, west = recreation zone}
recreation zone: rooms = {east = parlor, west = ?}

