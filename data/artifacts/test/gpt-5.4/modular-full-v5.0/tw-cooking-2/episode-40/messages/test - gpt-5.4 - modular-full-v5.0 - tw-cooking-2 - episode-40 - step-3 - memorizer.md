--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History:
  Step 1: start → location = kitchen
  Step 2: drop red hot pepper → inventory -= red hot pepper

Memories:
  kitchen: rooms = {}
  raw yellow potato: location = {room = kitchen, on = counter}
  tomato: location = {room = kitchen, on = counter}
  green hot pepper: location = {room = kitchen, on = counter}
  cookbook: location = {room = kitchen, on = counter}
  knife: location = {room = kitchen, on = counter}
  oven: location = kitchen, state = closed
  red hot pepper: location = {room = kitchen, on = floor}
  raw purple potato: location = inventory
  block of cheese: location = inventory
  raw white tuna: location = inventory

Step: 3 of 42
Environment:
  Feedback: You take the cookbook from the counter.
  Location: Kitchen
  Description: You find yourself in a kitchen. A standard one. You rest your hand against a wall, but you miss the wall and fall onto a fridge. You make out a closed oven here. You hear a noise behind you and spin around, but you can't see anything other than a table. The table is massive. But oh no! there's nothing on this piece of trash. Oh, great. Here's a counter. The counter is vast. On the counter you can see a raw yellow potato, a tomato, a green hot pepper and a knife. You scan the room, seeing a stove! The stove is conventional. But the thing hasn't got anything on it. What, you think everything in TextWorld should have stuff on it? There is a red hot pepper on the floor.
  Inventory: You are carrying: a cookbook, a raw purple potato, a block of cheese and a raw white tuna.
  Capacity: 4 of 4 items
  Score: 0 of 10
  Done: False



--- assistant ---
cookbook: location = inventory

