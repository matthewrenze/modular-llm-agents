--- user ---
Task: Welcome to TextWorld! Here is how to play! First step, go to the north. After that, head west. With that over with, try to head north. After that, pick-up the pizza from the floor of the study. And if you do that, you're the winner!

History: N/A

Step: 1 of 20
Environment:
  Location: Restroom
  Description: You are in a restroom. You begin to take stock of what's here. There is an unguarded exit to the north.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False
Memories:
  restroom: rooms = {north = ?}

Plan:
  - [ ] Follow the route to the study
    - [ ] Go north
    - [ ] Go west
    - [ ] Go north
  - [ ] Take the pizza
    - [ ] Take the pizza



--- assistant ---
The task explicitly gives the route: north, then west, then north, then take the pizza in the study. I’m in the restroom with an exit to the north, so the best next step is to start following that route by going north.

