--- user ---
Task: Welcome to TextWorld! Here is how to play! First step, go to the north. After that, head west. With that over with, try to head north. After that, pick-up the pizza from the floor of the study. And if you do that, you're the winner!

History:
  Step 1: start → location = restroom
  Step 2: go north → location = bedroom
  Step 3: go west → location = garage

Memories:
  restroom: rooms = {north = bedroom}
  bedroom: rooms = {south = restroom, west = garage}
  garage: rooms = {east = bedroom, north = ?}

Step: 4 of 20
Environment:
  Feedback: You've entered a study. There is an exit to the east. Don't worry, it is unguarded. There is an unblocked exit to the south. There is a pizza on the floor.
  Location: Study
  Description: You've entered a study. There is an exit to the east. Don't worry, it is unguarded. There is an unblocked exit to the south. There is a pizza on the floor.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
garage: rooms = {east = bedroom, north = study}
study: rooms = {east = ?, south = garage}
pizza: location = {room = study, on = floor}

