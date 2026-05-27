--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History: N/A

Step: 1 of 20
Environment:
  Location: Kitchen
  Description: You have moved into the most ordinary of all possible kitchens. You can make out a fridge. If you haven't noticed it already, there seems to be something there by the wall, it's an oven. You see a table. The table is massive. But the thing is empty. You can make out a counter. What a coincidence, weren't you just thinking about a counter? You see a roasted red potato, a red onion, a raw yellow potato and a cookbook on the counter. Look over there! a stove. Wow, isn't TextWorld just the best? But the thing is empty, unfortunately.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 3
  Done: False
Memories:
  kitchen: rooms = {}
  red potato: location = {room = kitchen, on = counter}, state = roasted
  red onion: location = {room = kitchen, on = counter}
  yellow potato: location = {room = kitchen, on = counter}, state = raw
  cookbook: location = {room = kitchen, on = counter}

Plan:
  - [ ] Read the recipe
    - [ ] Examine the cookbook
  - [ ] Prepare the meal
    - [ ] Take the red onion
    - [ ] Take the roasted red potato
    - [ ] Prepare meal
  - [ ] Eat the meal
    - [ ] Eat meal



--- assistant ---
We need the recipe first to confirm ingredients or prep, and the cookbook is right here on the counter, so the best next step is to examine the cookbook before taking or preparing anything.

