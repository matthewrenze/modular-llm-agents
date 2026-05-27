--- user ---
Task: Hey, thanks for coming over to the TextWorld today, there is something I need you to do for me. First stop, venture north. Then, go north. And then, venture west. After that, head south. And then, retrieve the key from the floor of the attic. Once that's all handled, you can stop!

History:
  Step 1: start → location = lounge
  Step 2: go north → location = sauna

Memories:
  lounge: rooms = {north = sauna}
  sauna: rooms = {north = ?, south = lounge, west = ?}

Step: 3 of 20
Environment:
  Feedback: You're now in the spare room. You try to gain information on your surroundings by using a technique you call "looking." You don't like doors? Why not try going south, that entranceway is unguarded. You need an unguarded exit? You should try going west.
  Location: Spare Room
  Description: You're now in the spare room. You try to gain information on your surroundings by using a technique you call "looking." You don't like doors? Why not try going south, that entranceway is unguarded. You need an unguarded exit? You should try going west.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
sauna: rooms = {north = spare room, south = lounge, west = ?}
spare room: rooms = {south = ?, west = ?}

