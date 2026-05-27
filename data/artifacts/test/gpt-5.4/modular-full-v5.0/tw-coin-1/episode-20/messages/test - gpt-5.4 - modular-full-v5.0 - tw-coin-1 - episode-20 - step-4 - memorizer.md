--- user ---
Task: Hey, thanks for coming over to the TextWorld today, there is something I need you to do for me. First step, try to go to the west. With that accomplished, make an effort to venture south. Then, head east. Then, move south. And then, go south. And then, move south. Okay, and then, make an attempt to go to the east. And then, make an effort to take a trip east. And then, make an attempt to venture south. That done, attempt to head west. Once you get around to doing that, move north. With that over with, move north. After that, attempt to travel east. Then, move east. And then, venture north. And then, attempt to move west. Once you do that, make an attempt to head north. With that accomplished, try to venture east. Then, move east. Then, pick-up the coin from the floor of the pantry. And once you've done that, you win!

History:
  Step 1: start → location = cookhouse
  Step 2: go west → location = laundry place
  Step 3: go south → location = garage

Memories:
  cookhouse: rooms = {west = laundry place}
  laundry place: rooms = {east = cookhouse, south = garage, west = ?}
  garage: rooms = {east = ?, north = laundry place}

Step: 4 of 30
Environment:
  Feedback: Well, here we are in the closet. There is an unguarded exit to the south. There is an exit to the west. Don't worry, it is unguarded.
  Location: Closet
  Description: Well, here we are in the closet. There is an unguarded exit to the south. There is an exit to the west. Don't worry, it is unguarded.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
closet: rooms = {south = ?, west = ?, north = garage}
garage: rooms = {east = closet, north = laundry place}

