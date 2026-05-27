--- user ---
Task: I hope you're ready to go into rooms and interact with objects, because you've just entered TextWorld! First thing I need you to do is to try to go to the north. And then, go west. Following that, head west. Then, open the hatch within the chamber. And then, make an attempt to go to the south. If you can get around to doing that, lift the cloak from the floor of the attic. Once that's all handled, you can stop!

History:
  Step 1: start → location = dish-pit
  Step 2: go north → location = laundry place

Memories:
  dish-pit: rooms = {north = laundry place}
  laundry place: rooms = {east = ?, west = ?, north = ?, south = dish-pit}

Step: 3 of 20
Environment:
  Feedback: You are in a basement. An ordinary kind of place. You make out a closed locker. There is an open gate leading east. There is an open gateway leading west.
  Location: Basement
  Description: You are in a basement. An ordinary kind of place. You make out a closed locker. There is an open gate leading east. There is an open gateway leading west.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
laundry place: rooms = {east = basement, west = ?, north = ?, south = dish-pit}
basement: rooms = {east = ?, west = ?, north = laundry place}

