--- user ---
Task: Welcome to TextWorld! Here is how to play! First step, go to the north. After that, head west. With that over with, try to head north. After that, pick-up the pizza from the floor of the study. And if you do that, you're the winner!

History:
  Step 1: start → location = restroom
  Step 2: go north → location = bedroom

Memories:
  restroom: rooms = {north = bedroom}
  bedroom: rooms = {south = restroom, west = ?}

Step: 3 of 20
Environment:
  Feedback: You arrive in a garage. A normal one. You can barely contain your excitement. There is an unguarded exit to the east. You need an unguarded exit? You should try going north.
  Location: Garage
  Description: You arrive in a garage. A normal one. You can barely contain your excitement. There is an unguarded exit to the east. You need an unguarded exit? You should try going north.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
bedroom: rooms = {south = restroom, west = garage}
garage: rooms = {east = bedroom, north = ?}

