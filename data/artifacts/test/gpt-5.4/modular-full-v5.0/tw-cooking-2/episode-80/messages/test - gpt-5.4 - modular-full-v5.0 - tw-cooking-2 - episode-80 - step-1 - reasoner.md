--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History: N/A

Step: 1 of 64
Environment:
  Location: Kitchen
  Description: You've entered a kitchen. You hear a noise behind you and spin around, but you can't see anything other than a fridge. You can see a closed oven. You can see a table. On the table you see a cookbook. You can see a counter. The counter is vast. On the counter you see a yellow apple, a tomato, a red hot pepper, a green hot pepper and a knife. Something scurries by right in the corner of your eye. Probably nothing. You rest your hand against a wall, but you miss the wall and fall onto a stove. But the thing is empty, unfortunately. Silly stove, silly, empty, good for nothing stove.
  Inventory: You are carrying: a yellow onion, a raw purple potato, a white onion, a raw yellow potato, a raw white tuna and a red onion.
  Capacity: 6 of 5 items
  Score: 0 of 15
  Done: False
Memories:
  yellow onion: location = inventory
  purple potato: location = inventory, state = raw
  white onion: location = inventory
  yellow potato: location = inventory, state = raw
  white tuna: location = inventory, state = raw
  red onion: location = inventory
  cookbook: location = {room = kitchen, on = table}
  yellow apple: location = {room = kitchen, on = counter}
  tomato: location = {room = kitchen, on = counter}
  red hot pepper: location = {room = kitchen, on = counter}
  green hot pepper: location = {room = kitchen, on = counter}
  knife: location = {room = kitchen, on = counter}

Plan:
  - [ ] Read the recipe
    - [ ] Examine the cookbook
  - [ ] Prepare the meal ingredients
    - [ ] Take the knife
    - [ ] Cut the yellow onion with the knife
    - [ ] Cut the white onion with the knife
    - [ ] Cut the red onion with the knife
    - [ ] Cook the purple potato with the oven
    - [ ] Cook the yellow potato with the oven
    - [ ] Cook the white tuna with the stove
  - [ ] Prepare the meal
    - [ ] Prepare meal
  - [ ] Eat the meal
    - [ ] Eat the meal



--- assistant ---
First I should confirm the recipe, since the task explicitly says to check the cookbook and that may specify exact prep verbs or ingredients; the cookbook is on the table here, so examining it is the best next step before doing any cutting or cooking.

