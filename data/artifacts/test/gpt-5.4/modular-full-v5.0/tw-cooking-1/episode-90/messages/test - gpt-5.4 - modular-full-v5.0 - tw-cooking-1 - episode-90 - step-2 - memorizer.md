--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History:
  Step 1: start → location = kitchen

Memories:
  kitchen: rooms = {}
  cookbook: location = {room = kitchen, on = table}
  yellow apple: location = {room = kitchen, on = counter}
  yellow potato: location = {room = kitchen, on = counter}, state = raw
  purple potato: location = {room = kitchen, on = counter}, state = raw
  knife: location = {room = kitchen, on = counter}
  fridge: location = kitchen, state = closed
  oven: location = kitchen, state = closed
  stove: location = kitchen

Step: 2 of 20
Environment:
  Feedback: You take the cookbook from the table.
  Location: Kitchen
  Description: You are in a kitchen. You can see a closed conventional looking fridge in the corner. You can make out a closed conventional looking oven close by. You scan the room for a table, and you find a table. The table is massive. Looks like someone's already been here and taken everything off it, though. Hm. Oh well You make out a counter. You see a yellow apple, a raw yellow potato, a raw purple potato and a knife on the counter. You see a stove. However, the stove, like an empty stove, has nothing on it. It would have been so cool if there was stuff on the stove! oh well.
  Inventory: You are carrying: a cookbook.
  Capacity: 1 of 1 items
  Score: 0 of 5
  Done: False



--- assistant ---
cookbook: location = inventory

