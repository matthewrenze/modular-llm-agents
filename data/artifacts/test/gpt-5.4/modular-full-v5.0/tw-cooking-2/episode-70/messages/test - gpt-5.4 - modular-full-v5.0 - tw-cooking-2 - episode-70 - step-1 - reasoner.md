--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History: N/A

Step: 1 of 51
Environment:
  Location: Kitchen
  Description: You find yourself in a kitchen. A standard kind of place. You begin to take stock of what's in the room. You make out a closed fridge. You can see a closed oven. You make out a table. You see a cookbook on the table. You can make out a counter. On the counter you can see a raw yellow potato and a knife. Hmmm... what else, what else? You see a stove! The stove is conventional. Looks like someone's already been here and taken everything off it, though. Hm. Oh well
  Inventory: You are carrying: a yellow apple, an orange bell pepper, a raw purple potato, a raw white tuna and a red hot pepper.
  Capacity: 5 of 5 items
  Score: 0 of 12
  Done: False
Memories:
  kitchen: rooms = {}
  yellow potato: location = {room = kitchen, on = counter}, state = raw
  knife: location = {room = kitchen, on = counter}
  cookbook: location = {room = kitchen, on = table}
  fridge: location = kitchen, state = closed
  oven: location = kitchen, state = closed
  stove: location = kitchen
  yellow apple: location = inventory
  orange bell pepper: location = inventory
  purple potato: location = inventory, state = raw
  white tuna: location = inventory, state = raw
  red hot pepper: location = inventory

Plan:
  - [ ] Read the cookbook
    - [ ] Examine the cookbook
  - [ ] Free inventory space
    - [ ] Drop the yellow apple
  - [ ] Gather and prepare the required ingredients
    - [ ] Take the knife
    - [ ] Take the yellow potato
    - [ ] Prepare the recipe ingredients
  - [ ] Cook the meal
    - [ ] Cook the recipe ingredients
    - [ ] Prepare meal
  - [ ] Eat the meal
    - [ ] Eat the meal



--- assistant ---
First I need the recipe, and the cookbook is right here on the table; since my inventory is full, examining it is the best immediate step because it doesn't require carrying anything and will tell us what ingredients and preparations are needed before dropping anything.

