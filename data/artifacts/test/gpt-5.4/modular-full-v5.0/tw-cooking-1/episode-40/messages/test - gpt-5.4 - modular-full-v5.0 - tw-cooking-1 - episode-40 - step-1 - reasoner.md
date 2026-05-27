--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History: N/A

Step: 1 of 20
Environment:
  Location: Kitchen
  Description: You find yourself in a kitchen. An ordinary kind of place. You see a fridge. What a letdown! The fridge is empty! You can make out an oven. The oven is empty! This is the worst thing that could possibly happen, ever! What's that over there? It looks like it's a table. But oh no! there's nothing on this piece of junk. You hear a noise behind you and spin around, but you can't see anything other than a counter. The counter is vast. On the counter you can see a diced red hot pepper, a red apple, a green hot pepper and a cookbook. You make out a stove. The stove is conventional. Looks like someone's already been here and taken everything off it, though.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 4
  Done: False
Memories:
  kitchen: rooms = {}
  diced red hot pepper: location = {room = kitchen, on = counter}
  red apple: location = {room = kitchen, on = counter}
  green hot pepper: location = {room = kitchen, on = counter}
  cookbook: location = {room = kitchen, on = counter}

Plan:
  - [ ] Read the recipe
    - [ ] Examine the cookbook
  - [ ] Gather the needed ingredients
    - [ ] Take the diced red hot pepper
    - [ ] Take the red apple
    - [ ] Take the green hot pepper
  - [ ] Prepare and eat the meal
    - [ ] Prepare meal
    - [ ] Eat meal



--- assistant ---
We need the recipe before acting on ingredients, and the cookbook is right here on the counter, so the best next step is to examine the cookbook to learn exactly what meal to prepare and avoid unnecessary actions.

