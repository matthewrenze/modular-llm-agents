--- user ---
Task: Welcome to another fast paced game of TextWorld! Here is how to play! First step, venture west. Then, make an effort to head south. Okay, and then, make an attempt to go to the west. After that, move north. Okay, and then, recover the passkey from the floor of the vault. That's it!

History:
  Step 1: start → location = salon

Memories:
  salon: rooms = {west = ?}
  keycard: location = {room = salon, on = floor}

Step: 2 of 20
Environment:
  Feedback: You're now in a workshop. You can barely contain your excitement. There is an exit to the east. Don't worry, it is unblocked. You don't like doors? Why not try going south, that entranceway is unguarded. You don't like doors? Why not try going west, that entranceway is unblocked.
  Location: Workshop
  Description: You're now in a workshop. You can barely contain your excitement. There is an exit to the east. Don't worry, it is unblocked. You don't like doors? Why not try going south, that entranceway is unguarded. You don't like doors? Why not try going west, that entranceway is unblocked.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
salon: rooms = {west = workshop}
workshop: rooms = {east = salon, south = ?, west = ?}

