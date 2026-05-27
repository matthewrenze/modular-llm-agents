--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History:
  Step 1: start → location = backyard
  Step 2: open wooden door → wooden door = open
  Step 3: go north → location = shed

Memories:
  backyard: rooms = {north = shed, south = ?, west = ?}, doors = {north = wooden door, south = screen door}
  wooden door: location = backyard, direction = north, state = open
  screen door: location = backyard, direction = south, state = {closed}
  bbq: location = backyard
  shed: rooms = {south = backyard}
  yellow onion: location = inventory
  raw yellow potato: location = inventory
  white onion: location = inventory

Step: 4 of 93
Environment:
  Feedback: You find yourself in a backyard. A standard one. You decide to start listing off everything you see in the room, as if you were in a text adventure. You hear a noise behind you and spin around, but you can't see anything other than a patio chair. The patio chair is stylish. The patio chair appears to be empty. You make a mental note to not get your hopes up the next time you see a patio chair in a room. You lean against the wall, inadvertently pressing a secret button. The wall opens up to reveal a patio table. But the thing is empty. You see a BBQ. There is an open wooden door leading north. There is a closed screen door leading south. There is an exit to the west. Don't worry, there is no door.
  Location: Backyard
  Description: You find yourself in a backyard. A standard one. You decide to start listing off everything you see in the room, as if you were in a text adventure. You hear a noise behind you and spin around, but you can't see anything other than a patio chair. The patio chair is stylish. The patio chair appears to be empty. You make a mental note to not get your hopes up the next time you see a patio chair in a room. You lean against the wall, inadvertently pressing a secret button. The wall opens up to reveal a patio table. But the thing is empty. You see a BBQ. There is an open wooden door leading north. There is a closed screen door leading south. There is an exit to the west. Don't worry, there is no door.
  Inventory: You are carrying: a yellow onion, a raw yellow potato and a white onion.
  Capacity: 3 of 5 items
  Score: 0 of 16
  Done: False



--- assistant ---
backyard: rooms = {north = shed, south = ?, west = ?}, doors = {north = wooden door, south = screen door}

