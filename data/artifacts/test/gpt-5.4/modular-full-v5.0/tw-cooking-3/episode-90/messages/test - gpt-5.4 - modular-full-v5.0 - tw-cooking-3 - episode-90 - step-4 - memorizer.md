--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History:
  Step 1: start → location = shed
  Step 2: open barn door → barn door = open
  Step 3: go west → location = backyard

Memories:
  shed: rooms = {west = backyard}, doors = {west = barn door}
  barn door: location = shed, direction = west, state = open
  backyard: rooms = {east = shed, west = ?, north = ?}, doors = {east = barn door, west = screen door}
  screen door: location = backyard, direction = west, state = {closed}
  carrot: location = inventory

Step: 4 of 96
Environment:
  Feedback: You're now in a garden. You need an exit without a door? You should try going south. There is a raw purple potato, a raw yellow potato and a yellow onion on the floor.
  Location: Garden
  Description: You're now in a garden. You need an exit without a door? You should try going south. There is a raw purple potato, a raw yellow potato and a yellow onion on the floor.
  Inventory: You are carrying: a carrot.
  Capacity: 1 of 5 items
  Score: 0 of 16
  Done: False



--- assistant ---
backyard: rooms = {east = shed, west = ?, north = garden}, doors = {east = barn door, west = screen door}
garden: rooms = {south = backyard}, exits = {south}
purple potato: location = {room = garden, on = floor}, state = raw
yellow potato: location = {room = garden, on = floor}, state = raw
yellow onion: location = {room = garden, on = floor}

