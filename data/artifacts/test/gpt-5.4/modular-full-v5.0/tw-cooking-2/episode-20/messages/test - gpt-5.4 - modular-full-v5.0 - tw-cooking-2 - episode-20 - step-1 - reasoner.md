--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History: N/A

Step: 1 of 33
Environment:
  Location: Kitchen
  Description: You arrive in a kitchen. A typical one. I guess you better just go and list everything you see here. You can see a fridge. Classic TextWorld. You see an oven. You bend down to tie your shoe. When you stand up, you notice a table! The table is massive. On the table you make out a cookbook. Classic TextWorld. You rest your hand against a wall, but you miss the wall and fall onto a counter. The counter is vast. On the counter you can see a tomato, a green hot pepper, a raw purple potato and a knife. You see a stove. The stove is conventional. But there isn't a thing on it.
  Inventory: You are carrying: a white onion, a yellow apple and a raw yellow potato.
  Capacity: 3 of 3 items
  Score: 0 of 8
  Done: False
Memories:
  kitchen: rooms = {}
  cookbook: location = {room = kitchen, on = table}
  tomato: location = {room = kitchen, on = counter}
  green hot pepper: location = {room = kitchen, on = counter}
  purple potato: location = {room = kitchen, on = counter}, state = raw
  knife: location = {room = kitchen, on = counter}
  white onion: location = inventory
  yellow apple: location = inventory
  yellow potato: location = inventory, state = raw

Plan:
  - [ ] Read the recipe
    - [ ] Examine the cookbook
  - [ ] Free inventory space
    - [ ] Drop the yellow apple
  - [ ] Gather and prepare ingredients
    - [ ] Take the knife
    - [ ] Take the tomato
    - [ ] Take the green hot pepper
    - [ ] Take the purple potato
    - [ ] Slice the white onion with the knife
    - [ ] Chop the tomato with the knife
    - [ ] Chop the green hot pepper with the knife
    - [ ] Cook the yellow potato with the stove
    - [ ] Cook the purple potato with the stove
  - [ ] Prepare and eat the meal
    - [ ] Prepare meal
    - [ ] Eat meal



--- assistant ---
First I need the exact recipe from the cookbook, but inventory is full and examining doesn't require carrying anything, so the best next step is to examine the cookbook on the table to confirm the required preparation and cooking steps before dropping or handling ingredients.

