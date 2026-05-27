--- user ---
Task: Welcome to TextWorld! Here is how to play! First of all, you could, like, open the passageway. After that, make an effort to head south. If you can get through with that, look and see that the hatch in the bedroom is opened. Then, move south. Following that, make an effort to go to the west. With that done, make an attempt to go to the west. Then, head south. And then, move east. And then, try to head east. Once you accomplish that, retrieve the broccoli from the floor of the bedchamber. Alright, thanks!

History:
  Step 1: start → location = canteen
  Step 2: open passageway → passageway = open
  Step 3: go south → location = bedroom
  Step 4: open hatch → hatch = open

Memories:
  canteen: rooms = {south = bedroom, west = ?}, doors = {south = passageway}
  passageway: location = canteen, direction = south, state = open
  bedroom: rooms = {north = canteen, south = ?}, doors = {north = passageway, south = hatch}
  hatch: location = bedroom, direction = south, state = open

Step: 5 of 20
Environment:
  Feedback: Look around you. Take it all in. It's not every day someone gets to be in a spare room. You can barely contain your excitement. You see a case. The case is empty! This is the worst thing that could possibly happen, ever! You bend down to tie your shoe. When you stand up, you notice a table. The table is ordinary. But the thing hasn't got anything on it. What, you think everything in TextWorld should have stuff on it? There is an open hatch leading north. There is an unguarded exit to the south. There is an exit to the west. Don't worry, it is unguarded.
  Location: Spare Room
  Description: Look around you. Take it all in. It's not every day someone gets to be in a spare room. You can barely contain your excitement. You see a case. The case is empty! This is the worst thing that could possibly happen, ever! You bend down to tie your shoe. When you stand up, you notice a table. The table is ordinary. But the thing hasn't got anything on it. What, you think everything in TextWorld should have stuff on it? There is an open hatch leading north. There is an unguarded exit to the south. There is an exit to the west. Don't worry, it is unguarded.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
spare room: rooms = {north = bedroom, south = ?, west = ?}, doors = {north = hatch}
bedroom: rooms = {north = canteen, south = spare room}, doors = {north = passageway, south = hatch}
hatch: location = bedroom, direction = south, state = open

