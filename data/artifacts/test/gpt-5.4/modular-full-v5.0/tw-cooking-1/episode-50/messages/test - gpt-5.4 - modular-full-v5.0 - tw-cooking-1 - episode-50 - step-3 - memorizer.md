--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History:
  Step 1: start → location = kitchen
  Step 2: take cookbook from counter → inventory += cookbook

Memories:
  kitchen: rooms = {}
  raw egg: location = {room = kitchen, in = fridge}
  raw chicken wing: location = {room = kitchen, in = fridge}
  red apple: location = {room = kitchen, on = counter}
  red hot pepper: location = {room = kitchen, on = counter}
  yellow apple: location = {room = kitchen, on = counter}
  cookbook: location = inventory

Step: 3 of 20
Environment:
  Feedback: You open the copy of "Cooking: A Modern Approach (3rd Ed.)" and start reading: Recipe #1 --------- Gather all following ingredients and follow the directions to prepare this tasty meal. Ingredients: egg Directions: roast the egg prepare meal
  Location: Kitchen
  Description: You are in a kitchen. A standard one. You can make out a fridge. The fridge contains a raw egg and a raw chicken wing. Oh, great. Here's an oven. Empty! What kind of nightmare TextWorld is this? You make out a table. Wow, isn't TextWorld just the best? The table is massive. But the thing is empty, unfortunately. You make out a counter. The counter is vast. On the counter you make out a red apple, a red hot pepper and a yellow apple. You make out a stove. The stove is conventional. But the thing is empty. What, you think everything in TextWorld should have stuff on it?
  Inventory: You are carrying: a cookbook.
  Capacity: 1 of 10 items
  Score: 0 of 4
  Done: False



--- assistant ---
recipe 1: ingredients = {egg}, steps = {1. roast the egg, 2. prepare meal}

