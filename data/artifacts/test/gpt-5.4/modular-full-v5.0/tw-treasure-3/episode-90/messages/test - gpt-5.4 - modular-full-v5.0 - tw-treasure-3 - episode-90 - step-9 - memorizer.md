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

Memories:
  spare room: rooms = {east = garage}
  type M locker: location = spare room, state = open
  type M key: location = inventory
  keycard: location = inventory
  garage: rooms = {west = spare room, north = ?}, doors = {north = portal}
  portal: location = garage, direction = north, state = open

Step: 9 of 27
Environment:
  Feedback: You find yourself in a restroom. A standard kind of place. You can make out a table. The table appears to be empty. It would have been so cool if there was stuff on the table. There is an open portal leading south. You need an unblocked exit? You should try going north. There is an unblocked exit to the west.
  Location: Restroom
  Description: You find yourself in a restroom. A standard kind of place. You can make out a table. The table appears to be empty. It would have been so cool if there was stuff on the table. There is an open portal leading south. You need an unblocked exit? You should try going north. There is an unblocked exit to the west.
  Inventory: You are carrying: a keycard and a type M key.
  Capacity: 2 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
garage: rooms = {west = spare room, north = restroom}, doors = {north = portal}
restroom: rooms = {south = garage, north = ?, west = ?}

