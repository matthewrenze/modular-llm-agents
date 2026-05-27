--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History:
  Step 1: start → location = kitchen

Memories:
  kitchen: rooms = {}
  carrot: location = {room = kitchen, in = fridge}
  parsley: location = {room = kitchen, in = fridge}
  oven: location = kitchen
  knife: location = {room = kitchen, on = table}
  yellow apple: location = {room = kitchen, on = counter}
  cookbook: location = {room = kitchen, on = counter}
  stove: location = kitchen

Step: 2 of 20
Environment:
  Feedback: You take the cookbook from the counter.
  Location: Kitchen
  Description: You arrive in a kitchen. An usual one. Let's see what's in here. You can make out an opened fridge. The fridge contains a carrot and a parsley. You can see an oven. The oven is empty! What a waste of a day! You make out a table. The table is massive. On the table you can make out a knife. You can make out a counter. The counter is vast. On the counter you see a yellow apple. If you haven't noticed it already, there seems to be something there by the wall, it's a stove. But oh no! there's nothing on this piece of trash.
  Inventory: You are carrying: a cookbook.
  Capacity: 1 of 10 items
  Score: 0 of 4
  Done: False



--- assistant ---
cookbook: location = inventory

