--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History: N/A

Step: 1 of 61
Environment:
  Location: Kitchen
  Description: I am stoked to announce that you are now in the kitchen. You bend down to tie your shoe. When you stand up, you notice a fridge. You can make out an oven. You make out a table. You see a cookbook on the table. You can see a counter. Make a note of this, you might have to put stuff on or in it later on. The counter is vast. On the counter you make out a red hot pepper, a green hot pepper, a yellow apple, a raw purple potato, a tomato, an orange bell pepper, a raw yellow potato and a knife. You see a stove. However, the stove, like an empty stove, has nothing on it.
  Inventory: You are carrying nothing.
  Capacity: 0 of 5 items
  Score: 0 of 17
  Done: False
Memories:
  kitchen: rooms = {}
  cookbook: location = {room = kitchen, on = table}
  red hot pepper: location = {room = kitchen, on = counter}
  green hot pepper: location = {room = kitchen, on = counter}
  yellow apple: location = {room = kitchen, on = counter}
  purple potato: location = {room = kitchen, on = counter}, state = raw
  tomato: location = {room = kitchen, on = counter}
  orange bell pepper: location = {room = kitchen, on = counter}
  yellow potato: location = {room = kitchen, on = counter}, state = raw
  knife: location = {room = kitchen, on = counter}

Plan:
  - [ ] Read the recipe
    - [ ] Examine the cookbook
  - [ ] Gather the required ingredients and tools
    - [ ] Take the knife
  - [ ] Prepare the ingredients
  - [ ] Cook the meal
  - [ ] Prepare the meal
    - [ ] Prepare meal
  - [ ] Eat the meal
    - [ ] Eat the meal



--- assistant ---
First I need the recipe to know which ingredients and preparations are required, and the cookbook is right here on the table, so the best next step is to examine the cookbook.

