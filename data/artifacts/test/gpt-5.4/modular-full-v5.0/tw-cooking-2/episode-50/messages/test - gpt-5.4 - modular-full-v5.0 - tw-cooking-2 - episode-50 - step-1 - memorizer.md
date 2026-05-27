--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History: N/A

Memories: N/A

Step: 1 of 52
Environment:
  Location: Kitchen
  Description: You arrive in a kitchen. An ordinary kind of place. You can barely contain your excitement. You see a gleam over in a corner, where you can see a fridge. You see an oven. You can make out a table. But the thing is empty, unfortunately. You see a counter. You see a cookbook and a knife on the counter. You shudder, but continue examining the room. You see a stove. But the thing hasn't got anything on it. Oh! Why couldn't there just be stuff on it?
  Inventory: You are carrying: a red hot pepper, a raw purple potato, an orange bell pepper, a raw yellow potato and a red onion.
  Capacity: 5 of 4 items
  Score: 0 of 12
  Done: False



--- assistant ---
kitchen: rooms = {}
fridge: location = kitchen
oven: location = kitchen
table: location = kitchen
counter: location = kitchen
cookbook: location = {room = kitchen, on = counter}
knife: location = {room = kitchen, on = counter}
stove: location = kitchen
red hot pepper: location = inventory
purple potato: location = inventory, state = raw
orange bell pepper: location = inventory
yellow potato: location = inventory, state = raw
red onion: location = inventory

