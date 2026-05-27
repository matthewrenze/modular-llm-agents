--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History:
  Step 1: start → location = kitchen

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

Step: 2 of 61
Environment:
  Feedback: You open the copy of "Cooking: A Modern Approach (3rd Ed.)" and start reading: Recipe #1 --------- Gather all following ingredients and follow the directions to prepare this tasty meal. Ingredients: green hot pepper block of cheese red hot pepper white tuna yellow apple Directions: dice the green hot pepper fry the green hot pepper chop the block of cheese fry the block of cheese dice the red hot pepper fry the red hot pepper dice the white tuna fry the white tuna slice the yellow apple fry the yellow apple prepare meal
  Location: Kitchen
  Description: I am stoked to announce that you are now in the kitchen. You bend down to tie your shoe. When you stand up, you notice a fridge. You can make out an oven. You make out a table. You see a cookbook on the table. You can see a counter. Make a note of this, you might have to put stuff on or in it later on. The counter is vast. On the counter you make out a red hot pepper, a green hot pepper, a yellow apple, a raw purple potato, a tomato, an orange bell pepper, a raw yellow potato and a knife. You see a stove. However, the stove, like an empty stove, has nothing on it.
  Inventory: You are carrying nothing.
  Capacity: 0 of 5 items
  Score: 0 of 17
  Done: False



--- assistant ---
recipe 1: ingredients = {green hot pepper, block of cheese, red hot pepper, white tuna, yellow apple}, steps = {1. dice green hot pepper, 2. fry green hot pepper, 3. chop block of cheese, 4. fry block of cheese, 5. dice red hot pepper, 6. fry red hot pepper, 7. dice white tuna, 8. fry white tuna, 9. slice yellow apple, 10. fry yellow apple, 11. prepare meal}
fridge: location = kitchen
oven: location = kitchen
table: location = kitchen
counter: location = kitchen
stove: location = kitchen

