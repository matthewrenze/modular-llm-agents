--- user ---
Task: It's time to explore the amazing world of TextWorld! First stop, make an attempt to head north. And then, travel north. After that, head east. Then, travel east. Following that, attempt to travel south. If you can finish that, try to move west. Then, pick up the peanut from the floor of the laundromat. Got that? Good!

History:
  Step 1: start → location = shower
  Step 2: go north → location = workshop
  Step 3: go north → location = washroom
  Step 4: go east → location = bedchamber

Memories:
  shower: rooms = {north = workshop, east = ?, south = ?, west = ?}
  workshop: rooms = {north = washroom, east = ?, south = ?, west = shower}
  washroom: rooms = {east = ?, south = workshop, west = bedchamber}
  bedchamber: rooms = {east = ?, south = ?, west = washroom}

Step: 5 of 20
Environment:
  Feedback: You've just walked into a cubicle. Let's see what's in here. Oh, great. Here's a bureau. You idly wonder how they came up with the name TextWorld for this place. It's pretty fitting. The bureau is empty, what a horrible day! There is an open door leading north. There is an unguarded exit to the south. You need an unblocked exit? You should try going west.
  Location: Cubicle
  Description: You've just walked into a cubicle. Let's see what's in here. Oh, great. Here's a bureau. You idly wonder how they came up with the name TextWorld for this place. It's pretty fitting. The bureau is empty, what a horrible day! There is an open door leading north. There is an unguarded exit to the south. You need an unblocked exit? You should try going west.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
cubicle: rooms = {north = ?, south = ?, west = bedchamber}
bedchamber: rooms = {east = cubicle, south = ?, west = washroom}

