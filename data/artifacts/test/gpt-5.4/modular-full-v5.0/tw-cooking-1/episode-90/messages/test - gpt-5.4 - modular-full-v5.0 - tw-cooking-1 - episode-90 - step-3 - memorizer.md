--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History:
  Step 1: start → location = kitchen
  Step 2: take cookbook from table → inventory += cookbook

Memories:
  kitchen: rooms = {}
  cookbook: location = inventory
  yellow apple: location = {room = kitchen, on = counter}
  yellow potato: location = {room = kitchen, on = counter}, state = raw
  purple potato: location = {room = kitchen, on = counter}, state = raw
  knife: location = {room = kitchen, on = counter}
  fridge: location = kitchen, state = closed
  oven: location = kitchen, state = closed
  stove: location = kitchen

Step: 3 of 20
Environment:
  Feedback: You open the copy of "Cooking: A Modern Approach (3rd Ed.)" and start reading: Recipe #1 --------- Gather all following ingredients and follow the directions to prepare this tasty meal. Ingredients: red onion Directions: slice the red onion roast the red onion prepare meal
  Location: Kitchen
  Description: You are in a kitchen. You can see a closed conventional looking fridge in the corner. You can make out a closed conventional looking oven close by. You scan the room for a table, and you find a table. The table is massive. Looks like someone's already been here and taken everything off it, though. Hm. Oh well You make out a counter. You see a yellow apple, a raw yellow potato, a raw purple potato and a knife on the counter. You see a stove. However, the stove, like an empty stove, has nothing on it. It would have been so cool if there was stuff on the stove! oh well.
  Inventory: You are carrying: a cookbook.
  Capacity: 1 of 1 items
  Score: 0 of 5
  Done: False



--- assistant ---
recipe 1: ingredients = {red onion}, steps = {1. slice the red onion, 2. roast the red onion, 3. prepare meal}

