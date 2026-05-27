--- user ---
Task: Welcome to TextWorld! Here is how to play! First of all, venture north. Once you manage that, make an attempt to move north. And then, make an attempt to go west. Following that, make an attempt to head west. After that, make an effort to go to the south. With that done, make an attempt to go to the west. With that accomplished, attempt to go west. And then, move west. If you can succeed at that, make an attempt to venture north. After that, retrieve the coin from the floor of the studio. And once you've done that, you win!

History:
  Step 1: start → location = closet
  Step 2: go north → location = lounge

Memories:
  closet: rooms = {north = lounge, east = ?, west = ?}
  lounge: rooms = {east = ?, north = ?, south = closet, west = ?}

Step: 3 of 20
Environment:
  Feedback: You've entered a cellar. You don't like doors? Why not try going east, that entranceway is unblocked. You need an unblocked exit? You should try going north. There is an exit to the south. Don't worry, it is unblocked. There is an exit to the west. Don't worry, it is unblocked.
  Location: Cellar
  Description: You've entered a cellar. You don't like doors? Why not try going east, that entranceway is unblocked. You need an unblocked exit? You should try going north. There is an exit to the south. Don't worry, it is unblocked. There is an exit to the west. Don't worry, it is unblocked.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
cellar: rooms = {east = ?, north = ?, south = lounge, west = ?}
lounge: rooms = {east = ?, north = cellar, south = closet, west = ?}

