--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History:
  Step 1: start → location = kitchen
  Step 2: drop white onion → inventory -= white onion

Memories:
  kitchen: rooms = {}
  raw yellow potato: location = {room = kitchen, on = counter}
  yellow apple: location = {room = kitchen, on = counter}
  cookbook: location = {room = kitchen, on = counter}
  knife: location = {room = kitchen, on = counter}
  white onion: location = {room = kitchen, on = floor}
  red onion: location = inventory

Step: 3 of 27
Environment:
  Feedback: You take the cookbook from the counter.
  Location: Kitchen
  Description: You arrive in a kitchen. A normal kind of place. You bend down to tie your shoe. When you stand up, you notice a fridge. You see an oven. Oh, great. Here's a table. But there isn't a thing on it. You make out a counter. The counter is vast. On the counter you can make out a raw yellow potato, a yellow apple and a knife. You make out a stove. The stove is conventional. But there isn't a thing on it. There is a white onion on the floor.
  Inventory: You are carrying: a cookbook and a red onion.
  Capacity: 2 of 2 items
  Score: 0 of 7
  Done: False



--- assistant ---
cookbook: location = inventory

