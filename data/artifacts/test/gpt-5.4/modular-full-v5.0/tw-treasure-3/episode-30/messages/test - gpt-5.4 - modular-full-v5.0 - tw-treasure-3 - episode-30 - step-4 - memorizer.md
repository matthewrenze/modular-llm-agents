--- user ---
Task: It's time to explore the amazing world of TextWorld! First stop, make an attempt to head north. And then, travel north. After that, head east. Then, travel east. Following that, attempt to travel south. If you can finish that, try to move west. Then, pick up the peanut from the floor of the laundromat. Got that? Good!

History:
  Step 1: start → location = shower
  Step 2: go north → location = workshop
  Step 3: go north → location = washroom

Memories:
  shower: rooms = {north = workshop, east = ?, south = ?, west = ?}
  workshop: rooms = {north = washroom, east = ?, south = ?, west = shower}
  washroom: rooms = {east = ?, south = workshop}

Step: 4 of 20
Environment:
  Feedback: You are in a bedchamber. A standard kind of place. I guess you better just go and list everything you see here. There is an unguarded exit to the east. There is an exit to the south. Don't worry, it is unguarded. There is an exit to the west. Don't worry, it is unguarded.
  Location: Bedchamber
  Description: You are in a bedchamber. A standard kind of place. I guess you better just go and list everything you see here. There is an unguarded exit to the east. There is an exit to the south. Don't worry, it is unguarded. There is an exit to the west. Don't worry, it is unguarded.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
washroom: rooms = {east = ?, south = workshop, west = bedchamber}
bedchamber: rooms = {east = ?, south = ?, west = washroom}

