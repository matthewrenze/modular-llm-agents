--- user ---
Task: Who's got a virtual machine and is about to play through an exciting round of TextWorld? You do! First off, take a trip east. And then, attempt to take a trip east. With that over with, lift the pillow from the floor of the lounge. And if you do that, you're the winner!

History:
  Step 1: start → location = kitchenette
  Step 2: go east → location = parlor

Memories:
  kitchenette: rooms = {north = ?, east = parlor, south = ?, west = ?}
  parlor: rooms = {east = ?, north = ?, west = kitchenette}

Step: 3 of 20
Environment:
  Feedback: You've entered a lounge. You start to take note of what's in the room. You make out a coffer. You don't like doors? Why not try going north, that entranceway is unguarded. You need an unguarded exit? You should try going west. There is a pillow on the floor.
  Location: Lounge
  Description: You've entered a lounge. You start to take note of what's in the room. You make out a coffer. You don't like doors? Why not try going north, that entranceway is unguarded. You need an unguarded exit? You should try going west. There is a pillow on the floor.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
parlor: rooms = {east = lounge, north = ?, west = kitchenette}
lounge: rooms = {north = ?, west = ?}
pillow: location = {room = lounge, on = floor}

