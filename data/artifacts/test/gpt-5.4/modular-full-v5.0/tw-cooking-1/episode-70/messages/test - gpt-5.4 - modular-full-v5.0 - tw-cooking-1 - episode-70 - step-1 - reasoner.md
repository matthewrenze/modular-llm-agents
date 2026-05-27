--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History: N/A

Step: 1 of 20
Environment:
  Location: Kitchen
  Description: I am sorry to announce that you are now in the kitchen. The room is well lit. You make out a closed fridge, which looks conventional, nearby. You hear a noise behind you and spin around, but you can't see anything other than an oven. You scan the room for a table, and you find a table. Make a note of this, you might have to put stuff on or in it later on. On the table you can make out a cookbook. You make out a counter. But the thing hasn't got anything on it. Hm. Oh well What's that over there? It looks like it's a stove. The stove is conventional. Looks like someone's already been here and taken everything off it, though. Hm. Oh well
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 4
  Done: False
Memories:
  kitchen: rooms = {}
  fridge: location = {room = kitchen}, state = closed
  oven: location = {room = kitchen}
  table: location = {room = kitchen}
  cookbook: location = {room = kitchen, on = table}
  counter: location = {room = kitchen}
  stove: location = {room = kitchen}

Plan:
  - [ ] Read the recipe
    - [ ] Examine the cookbook
  - [ ] Gather the required ingredients and tools
    - [ ] Open the fridge
    - [ ] Take the required ingredient from the fridge
    - [ ] Take the required tool from the kitchen
  - [ ] Prepare and cook the meal
    - [ ] Prepare the required ingredient
    - [ ] Cook the prepared ingredient with the required tool
    - [ ] Prepare meal
  - [ ] Eat the meal
    - [ ] Eat the meal



--- assistant ---
To know exactly what meal to make, I should read the recipe first by examining the cookbook on the table.

