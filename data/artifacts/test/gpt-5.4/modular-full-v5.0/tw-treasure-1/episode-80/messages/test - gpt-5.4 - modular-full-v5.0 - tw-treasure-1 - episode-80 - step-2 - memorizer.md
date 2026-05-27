--- user ---
Task: Welcome to TextWorld! Here is how to play! First step, go to the north. After that, head west. With that over with, try to head north. After that, pick-up the pizza from the floor of the study. And if you do that, you're the winner!

History:
  Step 1: start → location = restroom

Memories:
  restroom: rooms = {north = ?}

Step: 2 of 20
Environment:
  Feedback: You've entered a bedroom. There is an unblocked exit to the south. You need an unblocked exit? You should try going west.
  Location: Bedroom
  Description: You've entered a bedroom. There is an unblocked exit to the south. You need an unblocked exit? You should try going west.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
restroom: rooms = {north = bedroom}
bedroom: rooms = {south = restroom, west = ?}

