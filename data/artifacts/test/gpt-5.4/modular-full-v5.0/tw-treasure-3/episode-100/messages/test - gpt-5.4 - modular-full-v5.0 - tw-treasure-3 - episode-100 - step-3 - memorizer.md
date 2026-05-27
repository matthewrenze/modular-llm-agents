--- user ---
Task: Hey, thanks for coming over to the TextWorld today, there is something I need you to do for me. First of all, you could, like, make an attempt to go to the south. Next, travel south. Then, take a trip east. And then, recover the passkey from the floor of the sauna. And once you've done that, you win!

History:
  Step 1: start → location = parlor
  Step 2: go south → location = shower

Memories:
  parlor: rooms = {north = ?, south = shower, east = ?, west = ?}, doors = {east = door}
  door: location = parlor, direction = east, state = {closed}
  key: location = inventory
  shower: rooms = {north = parlor, east = ?, south = ?, west = ?}

Step: 3 of 20
Environment:
  Feedback: You're now in the attic. You decide to just list off a complete list of everything you see in the room, because hey, why not? You make out a workbench. But the thing is empty, unfortunately. You need an unguarded exit? You should try going east. There is an exit to the north. Don't worry, it is unblocked.
  Location: Attic
  Description: You're now in the attic. You decide to just list off a complete list of everything you see in the room, because hey, why not? You make out a workbench. But the thing is empty, unfortunately. You need an unguarded exit? You should try going east. There is an exit to the north. Don't worry, it is unblocked.
  Inventory: You are carrying: a key.
  Capacity: 1 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
attic: rooms = {north = ?, east = ?, south = shower}
shower: rooms = {north = parlor, east = attic, south = ?, west = ?}

