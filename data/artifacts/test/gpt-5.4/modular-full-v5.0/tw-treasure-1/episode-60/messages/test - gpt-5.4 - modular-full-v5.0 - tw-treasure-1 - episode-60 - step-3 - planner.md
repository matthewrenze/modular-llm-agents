--- user ---
Task: I hope you're ready to go into rooms and interact with objects, because you've just entered TextWorld! First off, if it's not too much trouble, I need you to head west. And then, make an effort to travel north. With that over with, lift the nest of insects from the floor of the pantry. Alright, thanks!

History:
  Step 1: start → location = vault
  Step 2: go west → location = sauna

Memories:
  vault: rooms = {north = ?, west = sauna}
  key: location = {room = vault, on = floor}
  sauna: rooms = {east = vault, north = pantry, south = ?}
  pantry: rooms = {south = sauna}
  nest of insects: location = {room = pantry, on = floor}

Plan:
  - [ ] Reach the pantry
    - [x] Go west
    - [ ] Go north
  - [ ] Take the nest of insects
    - [ ] Take the nest of insects

Step: 2 of 20
Agent:
  Thought: The task requires going north now from the sauna, since the specified sequence is west then north before taking the nest of insects in the pantry.
  Action: go north

Step: 3 of 20
Environment:
  Feedback: You are in a pantry. A typical one. There is an unguarded exit to the south. There is a nest of insects on the floor.
  Location: Pantry
  Description: You are in a pantry. A typical one. There is an unguarded exit to the south. There is a nest of insects on the floor.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
- [x] Reach the pantry
  - [x] Go west
  - [x] Go north
- [ ] Take the nest of insects
  - [ ] Take the nest of insects

