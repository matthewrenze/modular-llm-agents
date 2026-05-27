--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History:
  Step 1: start → location = backyard
  Step 2: open wooden door → wooden door = open

Memories:
  backyard: rooms = {north = ?, south = ?, west = ?}, doors = {north = wooden door, south = screen door}
  wooden door: location = backyard, direction = north, state = open
  screen door: location = backyard, direction = south, state = {closed}
  bbq: location = backyard

Step: 3 of 93
Environment:
  Feedback: You're now in the shed. You see a toolbox. Is this it? Is this what you came to TextWorld to see? a toolbox? You see a workbench. But the thing is empty, unfortunately. There is an open wooden door leading south.
  Location: Shed
  Description: You're now in the shed. You see a toolbox. Is this it? Is this what you came to TextWorld to see? a toolbox? You see a workbench. But the thing is empty, unfortunately. There is an open wooden door leading south.
  Inventory: You are carrying: a yellow onion, a raw yellow potato and a white onion.
  Capacity: 3 of 5 items
  Score: 0 of 16
  Done: False



--- assistant ---
backyard: rooms = {north = shed, south = ?, west = ?}, doors = {north = wooden door, south = screen door}
shed: rooms = {south = backyard}
yellow onion: location = inventory
raw yellow potato: location = inventory
white onion: location = inventory

