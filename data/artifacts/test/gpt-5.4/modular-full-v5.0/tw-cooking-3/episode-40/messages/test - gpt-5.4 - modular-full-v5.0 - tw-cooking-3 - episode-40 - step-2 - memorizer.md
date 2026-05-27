--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History:
  Step 1: start → location = shed

Memories:
  shed: rooms = {north = ?}, doors = {north = wooden door}
  wooden door: location = shed, direction = north, state = {closed}

Step: 2 of 100
Environment:
  Feedback: You open wooden door.
  Location: Shed
  Description: You are in a shed. An usual one. You start to take note of what's in the room. You can make out a toolbox. Oh, great. Here's a workbench. The workbench is wooden. But oh no! there's nothing on this piece of garbage. There is an open wooden door leading north.
  Inventory: You are carrying: a yellow onion, a raw purple potato, a red hot pepper, a yellow bell pepper, a raw yellow potato, a red onion, an orange bell pepper and a white onion.
  Capacity: 8 of 5 items
  Score: 0 of 14
  Done: False



--- assistant ---
shed: rooms = {north = ?}, doors = {north = wooden door}
wooden door: location = shed, direction = north, state = open

