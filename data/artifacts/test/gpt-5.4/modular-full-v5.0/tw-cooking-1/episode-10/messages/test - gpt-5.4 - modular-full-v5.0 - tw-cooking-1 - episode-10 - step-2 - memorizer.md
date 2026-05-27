--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History:
  Step 1: start → location = kitchen

Memories:
  kitchen: rooms = {}
  raw chicken leg: location = {room = kitchen, in = fridge}
  orange bell pepper: location = {room = kitchen, in = fridge}
  cookbook: location = {room = kitchen, on = counter}
  knife: location = {room = kitchen, on = counter}
  oven: location = kitchen
  stove: location = kitchen

Step: 2 of 20
Environment:
  Feedback: You take the cookbook from the counter.
  Location: Kitchen
  Description: You arrive in a kitchen. A normal kind of place. You bend down to tie your shoe. When you stand up, you notice a fridge. The fridge contains a raw chicken leg and an orange bell pepper. Something scurries by right in the corner of your eye. Probably nothing. You see an oven. What a letdown! The oven is empty! Oh, great. Here's a table. But there isn't a thing on it. You make out a counter. The counter is vast. On the counter you can make out a knife. You make out a stove. The stove is conventional. But there isn't a thing on it.
  Inventory: You are carrying: a cookbook, a sliced fried white onion, a raw white tuna and a red onion.
  Capacity: 4 of 10 items
  Score: 0 of 2
  Done: False



--- assistant ---
cookbook: location = inventory

