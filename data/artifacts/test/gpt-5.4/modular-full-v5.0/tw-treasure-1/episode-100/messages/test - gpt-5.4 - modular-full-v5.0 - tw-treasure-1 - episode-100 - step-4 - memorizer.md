--- user ---
Task: Hey, thanks for coming over to the TextWorld today, there is something I need you to do for me. First stop, venture north. Then, go north. And then, venture west. After that, head south. And then, retrieve the key from the floor of the attic. Once that's all handled, you can stop!

History:
  Step 1: start → location = lounge
  Step 2: go north → location = sauna
  Step 3: go north → location = spare room

Memories:
  lounge: rooms = {north = sauna}
  sauna: rooms = {north = spare room, south = lounge, west = ?}
  spare room: rooms = {south = ?, west = ?}

Step: 4 of 20
Environment:
  Feedback: Well, here we are in a shower. There is an exit to the east. Don't worry, it is unblocked. You need an unblocked exit? You should try going south.
  Location: Shower
  Description: Well, here we are in a shower. There is an exit to the east. Don't worry, it is unblocked. You need an unblocked exit? You should try going south.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
spare room: rooms = {south = sauna, west = shower}
shower: rooms = {east = spare room, south = ?}

