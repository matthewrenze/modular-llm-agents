--- user ---
Task: Hey, thanks for coming over to the TextWorld today, there is something I need you to do for me. First off, if it's not too much trouble, I need you to attempt to travel west. After that, move north. Then, take a trip west. And then, go north. After that, recover the burger from the rack inside the laundry place. That's it!

History:
  Step 1: start → location = spare room
  Step 2: go west → location = scullery
  Step 3: go north → location = office
  Step 4: go west → location = studio

Step: 5 of 20
Environment:
  Feedback: You are in a laundry place. A normal one. You can make out a rack. The rack is ordinary. On the rack you see a burger. You need an unblocked exit? You should try going east. You don't like doors? Why not try going north, that entranceway is unguarded. You need an unguarded exit? You should try going south.
  Location: Laundry Place
  Description: You are in a laundry place. A normal one. You can make out a rack. The rack is ordinary. On the rack you see a burger. You need an unblocked exit? You should try going east. You don't like doors? Why not try going north, that entranceway is unguarded. You need an unguarded exit? You should try going south.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False
Agent:
  Thought: I’m at the laundry place and the burger is visible on the rack, so the route is complete; the next step is to take the burger from the rack to finish the task.
  Action: take burger from rack

Step: 6 of 20
Environment:
  Feedback: You take the burger from the rack. Your score has just gone up by one point. *** The End *** You scored 1 out of a possible 1, in 6 turns. Would you like to RESTART, RESTORE a saved game, QUIT or UNDO the last command? >
  Location: Laundry Place
  Description: You are in a laundry place. A normal one. You can make out a rack. The rack is ordinary. However, the rack, like an empty rack, has nothing on it. It would have been so cool if there was stuff on the rack. You need an unblocked exit? You should try going east. You don't like doors? Why not try going north, that entranceway is unguarded. You need an unguarded exit? You should try going south.
  Inventory: You are carrying: a burger.
  Capacity: 1 of 10 items
  Score: 1 of 1
  Done: True
Memories:
  spare room: rooms = {north = ?, south = ?, west = scullery}
  scullery: rooms = {east = spare room, north = office, south = ?, west = ?}
  office: rooms = {south = scullery, west = studio}
  studio: rooms = {east = office, north = laundry place, south = ?, west = ?}
  laundry place: rooms = {east = studio, north = ?, south = ?}
  burger: location = inventory

Plan:
  - [x] Follow the route to the laundry place
    - [x] Go west
    - [x] Go north
    - [x] Go west
    - [x] Go north
  - [x] Recover the burger from the rack
    - [x] Take the burger from the rack



--- assistant ---
The task is complete and the game is prompting for an end-of-episode choice, so the best next action is to quit.

