--- user ---
Task: Hey, thanks for coming over to the TextWorld today, there is something I need you to do for me. First step, attempt to travel west. Then, venture south. Then, venture west. Okay, and then, retrieve the grape from the floor of the laundry place. Alright, thanks!

History:
  Step 1: start → location = cookery

Memories:
  cookery: rooms = {north = ?, west = ?}

Step: 2 of 20
Environment:
  Feedback: Well, here we are in a pantry. You don't like doors? Why not try going east, that entranceway is unguarded. There is an exit to the south. Don't worry, it is unblocked.
  Location: Pantry
  Description: Well, here we are in a pantry. You don't like doors? Why not try going east, that entranceway is unguarded. There is an exit to the south. Don't worry, it is unblocked.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
cookery: rooms = {north = ?, west = pantry}
pantry: rooms = {east = cookery, south = ?}

