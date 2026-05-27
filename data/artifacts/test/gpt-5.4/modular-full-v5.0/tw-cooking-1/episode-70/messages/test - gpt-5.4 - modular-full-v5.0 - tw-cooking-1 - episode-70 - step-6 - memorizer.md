--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History:
  Step 1: start → location = kitchen
  Step 2: examine cookbook → failure = recipe revealed: chicken wing must be fried then meal prepared
  Step 3: open fridge → fridge = open
  Step 4: take raw chicken wing from fridge → inventory += raw chicken wing; score += 1
  Step 5: cook chicken wing with stove → chicken wing = fried; score += 1

Memories:
  kitchen: rooms = {}
  fridge: location = {room = kitchen}, state = open
  oven: location = {room = kitchen}
  table: location = {room = kitchen}
  cookbook: location = {room = kitchen, on = table}
  counter: location = {room = kitchen}
  stove: location = {room = kitchen}
  recipe 1: ingredients = {chicken wing}, steps = {1. fry the chicken wing, 2. prepare meal}
  chicken wing: location = inventory, state = fried

Step: 6 of 20
Environment:
  Feedback: Adding the meal to your inventory. Your score has just gone up by one point.
  Location: Kitchen
  Description: I am sorry to announce that you are now in the kitchen. The room is well lit. You make out an opened fridge, which looks conventional, nearby. The fridge contains a raw chicken leg. You shudder, but continue examining the room. You hear a noise behind you and spin around, but you can't see anything other than an oven. You scan the room for a table, and you find a table. Make a note of this, you might have to put stuff on or in it later on. On the table you can make out a cookbook. You make out a counter. But the thing hasn't got anything on it. Hm. Oh well What's that over there? It looks like it's a stove. The stove is conventional. Looks like someone's already been here and taken everything off it, though. Hm. Oh well
  Inventory: You are carrying: a meal.
  Capacity: 1 of 10 items
  Score: 3 of 4
  Done: False



--- assistant ---
chicken wing: location = inventory, state = in meal
meal: location = inventory

