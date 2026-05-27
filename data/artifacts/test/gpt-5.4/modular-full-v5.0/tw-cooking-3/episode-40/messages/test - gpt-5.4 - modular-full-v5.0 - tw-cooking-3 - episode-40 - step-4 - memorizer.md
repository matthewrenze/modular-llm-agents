--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History:
  Step 1: start → location = shed
  Step 2: open wooden door → wooden door = open
  Step 3: go north → location = backyard

Memories:
  shed: rooms = {north = backyard}, doors = {north = wooden door}
  wooden door: location = shed, direction = north, state = open
  backyard: rooms = {north = ?, south = shed, east = ?}, doors = {north = screen door, south = wooden door}
  screen door: location = backyard, direction = north, state = closed

Step: 4 of 100
Environment:
  Feedback: You make another one of your grand eccentric entrances into a garden. The room is well lit. You don't like doors? Why not try going west, that entranceway is not blocked by one. There is a green hot pepper, a tomato, a red apple and a yellow apple on the floor.
  Location: Garden
  Description: You make another one of your grand eccentric entrances into a garden. The room is well lit. You don't like doors? Why not try going west, that entranceway is not blocked by one. There is a green hot pepper, a tomato, a red apple and a yellow apple on the floor.
  Inventory: You are carrying: a yellow onion, a raw purple potato, a red hot pepper, a yellow bell pepper, a raw yellow potato, a red onion, an orange bell pepper and a white onion.
  Capacity: 8 of 5 items
  Score: 0 of 14
  Done: False



--- assistant ---
garden: rooms = {west = ?}
green hot pepper: location = {room = garden, on = floor}
tomato: location = {room = garden, on = floor}
red apple: location = {room = garden, on = floor}
yellow apple: location = {room = garden, on = floor}

