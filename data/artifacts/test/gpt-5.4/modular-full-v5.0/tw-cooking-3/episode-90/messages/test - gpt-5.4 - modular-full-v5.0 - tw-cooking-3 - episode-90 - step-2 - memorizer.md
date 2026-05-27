--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History:
  Step 1: start → location = shed

Memories:
  shed: rooms = {west = ?}, doors = {west = barn door}
  barn door: location = shed, direction = west, state = closed

Step: 2 of 96
Environment:
  Feedback: You open barn door.
  Location: Shed
  Description: You're now in a shed. If you haven't noticed it already, there seems to be something there by the wall, it's a toolbox. You make out a workbench. The workbench is wooden. The workbench appears to be empty. What, you think everything in TextWorld should have stuff on it? There is an open barn door leading west.
  Inventory: You are carrying: a carrot.
  Capacity: 1 of 5 items
  Score: 0 of 16
  Done: False



--- assistant ---
barn door: location = shed, direction = west, state = open

