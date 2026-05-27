--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History:
  Step 1: start → location = kitchen
  Step 2: examine cookbook → failure = recipe learned
  Step 3: take knife from counter → inventory += knife
  Step 4: take tomato from counter → inventory += tomato; score += 1
  Step 5: slice tomato with knife → tomato = sliced; score += 1
  Step 6: cook tomato with oven → tomato = roasted; score += 1

Memories:
  kitchen: rooms = {}
  cookbook: location = {room = kitchen, on = table}
  tomato: location = inventory, state = {sliced, roasted}
  knife: location = inventory
  fridge: location = kitchen, state = closed
  oven: location = kitchen
  stove: location = kitchen
  recipe 1: ingredients = {tomato}, steps = {1. slice the tomato, 2. roast the tomato, 3. prepare meal}

Step: 7 of 20
Environment:
  Feedback: Adding the meal to your inventory. Your score has just gone up by one point.
  Location: Kitchen
  Description: You arrive in a kitchen. You begin to take stock of what's here. You can see a closed fridge here. As if things weren't amazing enough already, you can even see an oven. Look out! It's a- oh, never mind, it's just a table. The table is massive. On the table you can make out a cookbook. Look out! It's a- oh, never mind, it's just a counter. The counter is vast. But there isn't a thing on it. You hear a noise behind you and spin around, but you can't see anything other than a stove. I guess it's true what they say, if you're looking for a stove, go to TextWorld. The stove is conventional. But oh no! there's nothing on this piece of trash.
  Inventory: You are carrying: a meal and a knife.
  Capacity: 2 of 10 items
  Score: 4 of 5
  Done: False



--- assistant ---
meal: location = inventory
tomato: location = meal

