--- user ---
Task: Welcome to TextWorld! Here is how to play! First of all, you could, like, open the passageway. After that, make an effort to head south. If you can get through with that, look and see that the hatch in the bedroom is opened. Then, move south. Following that, make an effort to go to the west. With that done, make an attempt to go to the west. Then, head south. And then, move east. And then, try to head east. Once you accomplish that, retrieve the broccoli from the floor of the bedchamber. Alright, thanks!

History:
  Step 1: start → location = canteen
  Step 2: open passageway → passageway = open

Memories:
  canteen: rooms = {south = ?, west = ?}, doors = {south = passageway}
  passageway: location = canteen, direction = south, state = open

Step: 3 of 20
Environment:
  Feedback: I just think it's great that you've just entered a bedroom. You decide to start listing off everything you see in the room, as if you were in a text adventure. There is an open passageway leading north. There is a closed hatch leading south.
  Location: Bedroom
  Description: I just think it's great that you've just entered a bedroom. You decide to start listing off everything you see in the room, as if you were in a text adventure. There is an open passageway leading north. There is a closed hatch leading south.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
canteen: rooms = {south = bedroom, west = ?}, doors = {south = passageway}
bedroom: rooms = {north = canteen, south = ?}, doors = {north = passageway, south = hatch}
hatch: location = bedroom, direction = south, state = closed

