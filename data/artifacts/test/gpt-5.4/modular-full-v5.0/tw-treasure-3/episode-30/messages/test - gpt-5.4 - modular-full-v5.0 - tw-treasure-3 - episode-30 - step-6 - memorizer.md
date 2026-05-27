--- user ---
Task: It's time to explore the amazing world of TextWorld! First stop, make an attempt to head north. And then, travel north. After that, head east. Then, travel east. Following that, attempt to travel south. If you can finish that, try to move west. Then, pick up the peanut from the floor of the laundromat. Got that? Good!

History:
  Step 1: start → location = shower
  Step 2: go north → location = workshop
  Step 3: go north → location = washroom
  Step 4: go east → location = bedchamber
  Step 5: go east → location = cubicle

Memories:
  shower: rooms = {north = workshop, east = ?, south = ?, west = ?}
  workshop: rooms = {north = washroom, east = ?, south = ?, west = shower}
  washroom: rooms = {east = ?, south = workshop, west = bedchamber}
  bedchamber: rooms = {east = cubicle, south = ?, west = washroom}
  cubicle: rooms = {north = ?, south = ?, west = bedchamber}

Step: 6 of 20
Environment:
  Feedback: Of every bedroom you could have walked into, you had to saunter into a normal one. You see a locker. You need an unguarded exit? You should try going north. You need an unblocked exit? You should try going west.
  Location: Bedroom
  Description: Of every bedroom you could have walked into, you had to saunter into a normal one. You see a locker. You need an unguarded exit? You should try going north. You need an unblocked exit? You should try going west.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
cubicle: rooms = {north = ?, south = bedroom, west = bedchamber}
bedroom: rooms = {north = ?, south = cubicle, west = ?}

