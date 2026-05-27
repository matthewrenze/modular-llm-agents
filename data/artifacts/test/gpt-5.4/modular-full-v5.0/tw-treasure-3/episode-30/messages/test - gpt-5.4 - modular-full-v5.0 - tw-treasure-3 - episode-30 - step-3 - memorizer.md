--- user ---
Task: It's time to explore the amazing world of TextWorld! First stop, make an attempt to head north. And then, travel north. After that, head east. Then, travel east. Following that, attempt to travel south. If you can finish that, try to move west. Then, pick up the peanut from the floor of the laundromat. Got that? Good!

History:
  Step 1: start → location = shower
  Step 2: go north → location = workshop

Memories:
  shower: rooms = {north = workshop, east = ?, south = ?, west = ?}
  workshop: rooms = {north = ?, east = ?, south = ?, west = shower}

Step: 3 of 20
Environment:
  Feedback: You have come into a washroom. Not the washroom you'd expect. No, this is a washroom. The room is well lit. You need an unblocked exit? You should try going east. There is an unguarded exit to the south.
  Location: Washroom
  Description: You have come into a washroom. Not the washroom you'd expect. No, this is a washroom. The room is well lit. You need an unblocked exit? You should try going east. There is an unguarded exit to the south.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
workshop: rooms = {north = washroom, east = ?, south = ?, west = shower}
washroom: rooms = {east = ?, south = workshop}

