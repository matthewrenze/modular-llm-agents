--- user ---
Task: It's time to explore the amazing world of TextWorld! First stop, make an attempt to head north. And then, travel north. After that, head east. Then, travel east. Following that, attempt to travel south. If you can finish that, try to move west. Then, pick up the peanut from the floor of the laundromat. Got that? Good!

History:
  Step 1: start → location = shower
  Step 2: go north → location = workshop
  Step 3: go north → location = washroom
  Step 4: go east → location = bedchamber
  Step 5: go east → location = cubicle
  Step 6: go south → location = bedroom

Memories:
  shower: rooms = {north = workshop, east = ?, south = ?, west = ?}
  workshop: rooms = {north = washroom, east = ?, south = ?, west = shower}
  washroom: rooms = {east = ?, south = workshop, west = bedchamber}
  bedchamber: rooms = {east = cubicle, south = ?, west = washroom}
  cubicle: rooms = {north = ?, south = bedroom, west = bedchamber}
  bedroom: rooms = {north = ?, south = cubicle, west = ?}

Step: 7 of 20
Environment:
  Feedback: You've just walked into a laundromat. There is an unguarded exit to the east. There is an exit to the north. Don't worry, it is unguarded. There is an unguarded exit to the south. You need an unblocked exit? You should try going west. There is a peanut on the floor.
  Location: Laundromat
  Description: You've just walked into a laundromat. There is an unguarded exit to the east. There is an exit to the north. Don't worry, it is unguarded. There is an unguarded exit to the south. You need an unblocked exit? You should try going west. There is a peanut on the floor.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
laundromat: rooms = {north = ?, east = ?, south = ?, west = bedroom}
bedroom: rooms = {north = ?, south = cubicle, east = laundromat, west = ?}
peanut: location = {room = laundromat, on = floor}

