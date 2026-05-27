--- user ---
Task: Hey, thanks for coming over to the TextWorld today, there is something I need you to do for me. First thing I need you to do is to lift the type M key from the floor of the spare room. Then, doublecheck that the type M locker within the spare room is unlocked. And then, ensure that the type M locker within the spare room is open. Then, retrieve the keycard from the type M locker within the spare room. And then, make an attempt to go east. Then, make it so that the portal is unlocked. After that, open the portal. After that, make an effort to go to the north. Then, attempt to move west. After that, try to travel north. And then, head east. Then, make an effort to take a trip north. Next, retrieve the formless passkey from the floor of the salon. And then, travel west. After that, head south. And then, check that the formless box is unlocked with the formless passkey. And then, ensure that the formless box within the canteen is open. After pulling open the formless box, take the key from the formless box. That's it!

History:
  Step 1: start → location = spare room
  Step 2: take type M key → inventory += type M key
  Step 3: unlock type M locker with type M key → type M locker = unlocked
  Step 4: open type M locker → type M locker = open
  Step 5: take keycard from type M locker → inventory += keycard
  Step 6: go east → location = garage
  Step 7: unlock portal with keycard → portal = unlocked
  Step 8: open portal → portal = open
  Step 9: go north → location = restroom

Memories:
  spare room: rooms = {east = garage}
  type M locker: location = spare room, state = open
  type M key: location = inventory
  keycard: location = inventory
  garage: rooms = {west = spare room, north = restroom}, doors = {north = portal}
  portal: location = garage, direction = north, state = open
  restroom: rooms = {south = garage, north = ?, west = ?}

Step: 10 of 27
Environment:
  Feedback: If you're wondering why everything seems so typical all of a sudden, it's because you've just shown up in the lounge. You decide to start listing off everything you see in the room, as if you were in a text adventure. You can see an opened dresser in the corner. The dresser is empty! This is the worst thing that could possibly happen, ever! You don't like doors? Why not try going east, that entranceway is unblocked. There is an exit to the north. Don't worry, it is unguarded.
  Location: Lounge
  Description: If you're wondering why everything seems so typical all of a sudden, it's because you've just shown up in the lounge. You decide to start listing off everything you see in the room, as if you were in a text adventure. You can see an opened dresser in the corner. The dresser is empty! This is the worst thing that could possibly happen, ever! You don't like doors? Why not try going east, that entranceway is unblocked. There is an exit to the north. Don't worry, it is unguarded.
  Inventory: You are carrying: a keycard and a type M key.
  Capacity: 2 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
restroom: rooms = {south = garage, north = ?, west = lounge}
lounge: rooms = {east = ?, north = ?, east = ?, south = ?, west = restroom}

