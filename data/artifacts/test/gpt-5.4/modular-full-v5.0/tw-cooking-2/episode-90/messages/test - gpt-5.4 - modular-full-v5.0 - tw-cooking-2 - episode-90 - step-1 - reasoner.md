--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History: N/A

Step: 1 of 61
Environment:
  Location: Kitchen
  Description: You arrive in a kitchen. A typical kind of place. You make out a closed fridge. You can make out an oven. As if things weren't amazing enough already, you can even see a table. On the table you can make out a cookbook. Suddenly, you bump your head on the ceiling, but it's not such a bad bump that it's going to prevent you from looking at objects and even things. You rest your hand against a wall, but you miss the wall and fall onto a counter. The counter is vast. On the counter you make out a red hot pepper, a green hot pepper, a yellow apple, a tomato, a raw yellow potato, an orange bell pepper, a raw purple potato and a knife. You smell an interesting smell, and follow it to a stove. You wonder idly who left that here. The stove is conventional. But the thing is empty, unfortunately.
  Inventory: You are carrying: a red onion and a white onion.
  Capacity: 2 of 5 items
  Score: 0 of 16
  Done: False
Memories:
  kitchen: rooms = {}
  cookbook: location = {room = kitchen, on = table}
  red hot pepper: location = {room = kitchen, on = counter}
  green hot pepper: location = {room = kitchen, on = counter}
  yellow apple: location = {room = kitchen, on = counter}
  tomato: location = {room = kitchen, on = counter}
  yellow potato: location = {room = kitchen, on = counter}, state = raw
  orange bell pepper: location = {room = kitchen, on = counter}
  purple potato: location = {room = kitchen, on = counter}, state = raw
  knife: location = {room = kitchen, on = counter}
  red onion: location = inventory
  white onion: location = inventory

Plan:
  - [ ] Read the cookbook
    - [ ] Examine the cookbook
  - [ ] Gather the recipe items
    - [ ] Take the knife
  - [ ] Prepare the ingredients
  - [ ] Cook the meal
  - [ ] Prepare and eat the meal
    - [ ] Prepare meal
    - [ ] Eat the meal



--- assistant ---
We need the recipe before choosing ingredients or prep, and the cookbook is right here on the table, so the best next step is to examine the cookbook to learn exactly which items, cuts, and cooking methods are required.

