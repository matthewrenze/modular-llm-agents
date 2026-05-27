--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History: N/A

Step: 1 of 20
Environment:
  Location: Kitchen
  Description: You arrive in a kitchen. A typical one. I guess you better just go and list everything you see here. You can see a fridge. Classic TextWorld. The fridge contains a chopped parsley, a red onion, a red hot pepper, a white onion, a raw egg, a carrot and some water. You see an oven. The oven is empty! This is the worst thing that could possibly happen, ever! You bend down to tie your shoe. When you stand up, you notice a table! The table is massive. On the table you make out a cookbook. Classic TextWorld. You rest your hand against a wall, but you miss the wall and fall onto a counter. The counter is vast. On the counter you can see a knife. You see a stove. The stove is conventional. But there isn't a thing on it.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 3
  Done: False
Memories:
  kitchen: rooms = {}
  fridge: location = kitchen
  oven: location = kitchen
  table: location = kitchen
  counter: location = kitchen
  stove: location = kitchen
  cookbook: location = {room = kitchen, on = table}
  knife: location = {room = kitchen, on = counter}
  chopped parsley: location = {room = kitchen, in = fridge}
  red onion: location = {room = kitchen, in = fridge}
  red hot pepper: location = {room = kitchen, in = fridge}
  white onion: location = {room = kitchen, in = fridge}
  raw egg: location = {room = kitchen, in = fridge}
  carrot: location = {room = kitchen, in = fridge}
  water: location = {room = kitchen, in = fridge}

Plan:
  - [ ] Read the recipe
    - [ ] Examine the cookbook
  - [ ] Prepare the meal
    - [ ] Take the raw egg from the fridge
    - [ ] Take the water from the fridge
    - [ ] Prepare meal
  - [ ] Eat the meal
    - [ ] Eat the meal



--- assistant ---
I need the exact recipe before preparing anything, and the cookbook is right here on the table, so the best next step is to examine the cookbook.

