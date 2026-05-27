--- user ---
Task: Get ready to pick stuff up and put it in places, because you've just entered TextWorld! First thing I need you to do is to travel north. After that, make an effort to venture east. After that, recover the gummy bear from the floor of the cookhouse. Once that's all handled, you can stop!

History:
  Step 1: start → location = shower
  Step 2: go north → location = laundry place

Memories:
  shower: rooms = {north = laundry place, east = ?}
  laundry place: rooms = {north = ?, east = ?, south = shower}

Step: 3 of 20
Environment:
  Feedback: I am sorry to announce that you are now in the cookhouse. You decide to start listing off everything you see in the room, as if you were in a text adventure. You need an unblocked exit? You should try going east. There is an exit to the west. Don't worry, it is unblocked. There is a gummy bear on the floor.
  Location: Cookhouse
  Description: I am sorry to announce that you are now in the cookhouse. You decide to start listing off everything you see in the room, as if you were in a text adventure. You need an unblocked exit? You should try going east. There is an exit to the west. Don't worry, it is unblocked. There is a gummy bear on the floor.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
laundry place: rooms = {north = ?, east = cookhouse, south = shower}
cookhouse: rooms = {east = ?, west = laundry place}
gummy bear: location = {room = cookhouse, on = floor}

