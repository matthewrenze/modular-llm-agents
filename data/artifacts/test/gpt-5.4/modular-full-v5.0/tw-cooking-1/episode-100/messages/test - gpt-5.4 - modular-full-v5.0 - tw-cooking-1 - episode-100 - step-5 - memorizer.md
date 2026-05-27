--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History:
  Step 1: start → location = kitchen
  Step 2: examine cookbook → failure = recipe revealed
  Step 3: take knife from counter → inventory += knife
  Step 4: drop knife → inventory -= knife

Memories:
  kitchen: rooms = {}
  red hot pepper: location = {room = kitchen, on = counter}
  red onion: location = {room = kitchen, on = counter}
  orange bell pepper: location = {room = kitchen, on = counter}
  knife: location = {room = kitchen, on = floor}
  cookbook: location = {room = kitchen, on = table}
  recipe 1: ingredients = {red hot pepper}, steps = {1. dice the red hot pepper, 2. fry the red hot pepper, 3. prepare meal}

Step: 5 of 20
Environment:
  Feedback: You take the red hot pepper from the counter. Your score has just gone up by one point.
  Location: Kitchen
  Description: You make another one of your grand eccentric entrances into a kitchen. What's that over there? It looks like it's a fridge, so there's that. You see an oven. You see a table. I guess it's true what they say, if you're looking for a table, go to TextWorld. You see a cookbook on the table. You can make out a counter. The counter is vast. On the counter you can make out a red onion and an orange bell pepper. You make out a stove. Make a note of this, you might have to put stuff on or in it later on. Unfortunately, there isn't a thing on it. It would have been so cool if there was stuff on the stove. There is a knife on the floor.
  Inventory: You are carrying: a red hot pepper.
  Capacity: 1 of 1 items
  Score: 1 of 5
  Done: False



--- assistant ---
red hot pepper: location = inventory

