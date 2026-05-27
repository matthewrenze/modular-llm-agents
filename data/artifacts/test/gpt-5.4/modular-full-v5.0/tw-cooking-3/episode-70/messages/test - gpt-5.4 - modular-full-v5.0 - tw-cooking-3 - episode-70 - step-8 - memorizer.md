--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History:
  Step 1: start → location = driveway
  Step 2: open fiberglass door → fiberglass door = open
  Step 3: go east → location = street
  Step 4: open sliding door → sliding door = open
  Step 5: go east → location = supermarket
  Step 6: go west → location = street
  Step 7: go west → location = driveway

Memories:
  driveway: rooms = {north = street, east = ?}, doors = {north = fiberglass door}
  fiberglass door: location = driveway, direction = north, state = open
  street: rooms = {west = driveway, east = supermarket}
  sliding door: location = street, direction = east, state = open
  supermarket: rooms = {west = street}
  yellow bell pepper: location = inventory
  raw purple potato: location = inventory
  raw white tuna: location = inventory
  yellow apple: location = inventory
  white onion: location = inventory
  yellow onion: location = inventory
  red apple: location = inventory
  orange bell pepper: location = inventory

Step: 8 of 81
Environment:
  Feedback: You are in a corridor. An ordinary one. There is an open fiberglass door leading south. You don't like doors? Why not try going east, that entranceway is not blocked by one. There is an exit to the north.
  Location: Corridor
  Description: You are in a corridor. An ordinary one. There is an open fiberglass door leading south. You don't like doors? Why not try going east, that entranceway is not blocked by one. There is an exit to the north.
  Inventory: You are carrying: a yellow bell pepper, a raw purple potato, a raw white tuna, a yellow apple, a white onion, a yellow onion, a red apple and an orange bell pepper.
  Capacity: 8 of 5 items
  Score: 0 of 14
  Done: False



--- assistant ---
driveway: rooms = {north = street, east = corridor}, doors = {north = fiberglass door}
corridor: rooms = {south = driveway, north = ?, east = ?}, doors = {south = fiberglass door}

