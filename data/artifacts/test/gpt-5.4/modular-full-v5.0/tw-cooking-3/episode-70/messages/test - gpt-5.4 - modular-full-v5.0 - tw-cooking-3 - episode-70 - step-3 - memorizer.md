--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History:
  Step 1: start → location = driveway
  Step 2: open fiberglass door → fiberglass door = open

Memories:
  driveway: rooms = {north = ?, east = ?}, doors = {north = fiberglass door}
  fiberglass door: location = driveway, direction = north, state = open

Step: 3 of 81
Environment:
  Feedback: You arrive in a street. An ordinary one. There is a closed sliding door leading east. There is an exit to the west.
  Location: Street
  Description: You arrive in a street. An ordinary one. There is a closed sliding door leading east. There is an exit to the west.
  Inventory: You are carrying: a yellow bell pepper, a raw purple potato, a raw white tuna, a yellow apple, a white onion, a yellow onion, a red apple and an orange bell pepper.
  Capacity: 8 of 5 items
  Score: 0 of 14
  Done: False



--- assistant ---
street: rooms = {west = driveway, east = ?}, doors = {east = sliding door}
driveway: rooms = {north = street, east = ?}, doors = {north = fiberglass door}
sliding door: location = street, direction = east, state = closed

