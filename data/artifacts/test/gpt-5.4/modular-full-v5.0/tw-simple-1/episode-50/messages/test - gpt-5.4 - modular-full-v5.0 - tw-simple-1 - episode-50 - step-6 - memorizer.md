--- user ---
Task: Get ready to pick stuff up and put it in places, because you've just entered TextWorld! First of all, you could, like, make sure that the antique trunk is wide open. After that, retrieve the old key from the antique trunk. And then, check that the wooden door in the bedroom is unlocked with the old key. After that, open the wooden door. After pulling open the wooden door, go east. And then, ensure that the refrigerator in the kitchen is open. And then, pick up the apple from the refrigerator inside the kitchen. If you can get your hands on the apple, rest the apple on the stove. Once that's all handled, you can stop!

History:
  Step 1: start → location = bedroom
  Step 2: open antique trunk → antique trunk = open
  Step 3: take old key from antique trunk → inventory += old key
  Step 4: unlock wooden door with old key → wooden door = unlocked
  Step 5: open wooden door → wooden door = open

Memories:
  bedroom: rooms = {east = ?}, doors = {east = wooden door}
  wooden door: location = bedroom, direction = east, state = open
  antique trunk: location = {room = bedroom}, state = {open}
  old key: location = inventory

Step: 6 of 20
Environment:
  Feedback: You are in a kitchen. A normal kind of place. You can barely contain your excitement. You see a refrigerator. You rest your hand against a wall, but you miss the wall and fall onto a counter. The counter is usual. But the thing is empty, unfortunately. You move on, clearly angry about your TextWorld experience. You hear a noise behind you and spin around, but you can't see anything other than a stove. Looks like someone's already been here and taken everything off it, though. You make out a kitchen island! The kitchen island is standard. On the kitchen island you make out a note. There is a closed screen door leading east. There is an open wooden door leading west. There is an exit to the north. Don't worry, it is unblocked. There is an exit to the south. Don't worry, it is unguarded. Your score has just gone up by one point.
  Location: Kitchen
  Description: You are in a kitchen. A normal kind of place. You can barely contain your excitement. You see a refrigerator. You rest your hand against a wall, but you miss the wall and fall onto a counter. The counter is usual. But the thing is empty, unfortunately. You move on, clearly angry about your TextWorld experience. You hear a noise behind you and spin around, but you can't see anything other than a stove. Looks like someone's already been here and taken everything off it, though. You make out a kitchen island! The kitchen island is standard. On the kitchen island you make out a note. There is a closed screen door leading east. There is an open wooden door leading west. There is an exit to the north. Don't worry, it is unblocked. There is an exit to the south. Don't worry, it is unguarded.
  Inventory: You are carrying: an old key.
  Capacity: 1 of 10 items
  Score: 1 of 3
  Done: False



--- assistant ---
bedroom: rooms = {east = kitchen}, doors = {east = wooden door}
kitchen: rooms = {west = bedroom, north = ?, south = ?, east = ?}, doors = {west = wooden door, east = screen door}
screen door: location = kitchen, direction = east, state = {closed}

