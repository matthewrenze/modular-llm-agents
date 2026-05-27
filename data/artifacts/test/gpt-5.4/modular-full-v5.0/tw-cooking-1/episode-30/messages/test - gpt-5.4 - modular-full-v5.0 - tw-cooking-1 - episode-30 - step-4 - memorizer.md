--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History:
  Step 1: start → location = kitchen
  Step 2: examine cookbook → failure = recipe requires red potato roasted then prepare meal
  Step 3: take roasted red potato from counter → inventory += roasted red potato; score += 1

Memories:
  kitchen: rooms = {}
  red potato: location = inventory, state = roasted
  red onion: location = {room = kitchen, on = counter}
  yellow potato: location = {room = kitchen, on = counter}, state = raw
  cookbook: location = {room = kitchen, on = counter}
  recipe 1: ingredients = {red potato}, steps = {1. roast the red potato, 2. prepare meal}

Step: 4 of 20
Environment:
  Feedback: Adding the meal to your inventory. Your score has just gone up by one point.
  Location: Kitchen
  Description: You have moved into the most ordinary of all possible kitchens. You can make out a fridge. If you haven't noticed it already, there seems to be something there by the wall, it's an oven. You see a table. The table is massive. But the thing is empty. You can make out a counter. What a coincidence, weren't you just thinking about a counter? You see a red onion, a raw yellow potato and a cookbook on the counter. Look over there! a stove. Wow, isn't TextWorld just the best? But the thing is empty, unfortunately.
  Inventory: You are carrying: a meal.
  Capacity: 1 of 10 items
  Score: 2 of 3
  Done: False



--- assistant ---
red potato: location = meal
meal: location = inventory

