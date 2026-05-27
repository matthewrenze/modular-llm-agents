--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History: N/A

Step: 1 of 20
Environment:
  Location: Kitchen
  Description: You make another one of your grand eccentric entrances into a kitchen. What's that over there? It looks like it's a fridge, so there's that. You see an oven. You see a table. I guess it's true what they say, if you're looking for a table, go to TextWorld. You see a cookbook on the table. You can make out a counter. The counter is vast. On the counter you can make out a red hot pepper, a red onion, an orange bell pepper and a knife. You make out a stove. Make a note of this, you might have to put stuff on or in it later on. Unfortunately, there isn't a thing on it. It would have been so cool if there was stuff on the stove.
  Inventory: You are carrying nothing.
  Capacity: 0 of 1 items
  Score: 0 of 5
  Done: False
Memories:
  kitchen: rooms = {}
  red hot pepper: location = {room = kitchen, on = counter}
  red onion: location = {room = kitchen, on = counter}
  orange bell pepper: location = {room = kitchen, on = counter}
  knife: location = {room = kitchen, on = counter}
  cookbook: location = {room = kitchen, on = table}

Plan:
  - [ ] Read the recipe
    - [ ] Examine the cookbook
  - [ ] Gather the ingredients and tool
    - [ ] Take the knife
    - [ ] Take the red hot pepper
    - [ ] Take the red onion
    - [ ] Take the orange bell pepper
  - [ ] Prepare the ingredients
    - [ ] Slice the red hot pepper with the knife
    - [ ] Chop the red onion with the knife
    - [ ] Dice the orange bell pepper with the knife
  - [ ] Cook the ingredients
    - [ ] Cook the red hot pepper with the stove
    - [ ] Cook the red onion with the stove
    - [ ] Cook the orange bell pepper with the stove
  - [ ] Make and eat the meal
    - [ ] Prepare meal
    - [ ] Eat meal



--- assistant ---
First I need the exact recipe, and the cookbook is already visible on the table, so the best next step is to examine the cookbook before picking anything up, especially since inventory capacity is only 1.

