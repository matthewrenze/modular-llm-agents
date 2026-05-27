--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History: N/A

Step: 1 of 40
Environment:
  Location: Kitchen
  Description: You arrive in a kitchen. A standard one. Look out! It's a- oh, never mind, it's just a fridge. You can see an oven. You make out a table. Wow, isn't TextWorld just the best? The table is massive. But the thing is empty. This always happens, here in TextWorld! You see a counter. The counter is vast. On the counter you see a raw yellow potato, a tomato, a red hot pepper, a red onion, a green hot pepper, a raw purple potato, a cookbook and a knife. Wow! Just like in the movies! You make out a stove. But the thing is empty. Hopefully, this discovery doesn't ruin your TextWorld experience!
  Inventory: You are carrying: a yellow onion, a yellow apple and a white onion.
  Capacity: 3 of 3 items
  Score: 0 of 10
  Done: False
Memories:
  kitchen: rooms = {}
  raw yellow potato: location = {room = kitchen, on = counter}, state = raw
  tomato: location = {room = kitchen, on = counter}
  red hot pepper: location = {room = kitchen, on = counter}
  red onion: location = {room = kitchen, on = counter}
  green hot pepper: location = {room = kitchen, on = counter}
  raw purple potato: location = {room = kitchen, on = counter}, state = raw
  cookbook: location = {room = kitchen, on = counter}
  knife: location = {room = kitchen, on = counter}
  yellow onion: location = inventory
  yellow apple: location = inventory
  white onion: location = inventory

Plan:
  - [ ] Read the cookbook
    - [ ] Examine the cookbook
  - [ ] Free inventory space
    - [ ] Drop the yellow apple
  - [ ] Gather recipe items and tool
    - [ ] Take the knife
    - [ ] Take the raw yellow potato
    - [ ] Take the tomato
    - [ ] Take the red hot pepper
    - [ ] Take the red onion
    - [ ] Take the green hot pepper
    - [ ] Take the raw purple potato
  - [ ] Prepare ingredients as directed
    - [ ] Prepare meal
  - [ ] Cook ingredients as directed
    - [ ] Cook meal with stove
  - [ ] Eat the meal
    - [ ] Eat meal



--- assistant ---
We need the recipe first to know which ingredients and prep/cooking actions are required, but inventory is full and examining usually doesn’t require taking the object, so the best next step is to examine the cookbook on the counter before dropping anything.

