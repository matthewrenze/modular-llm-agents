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
  Step 10: go west → location = lounge
  Step 11: go north → location = canteen
  Step 12: go east → location = cookhouse
  Step 13: go north → location = salon
  Step 14: take formless passkey → inventory += formless passkey

Memories:
  spare room: rooms = {east = garage}
  type M locker: location = spare room, state = open
  type M key: location = inventory
  keycard: location = inventory
  garage: rooms = {west = spare room, north = restroom}, doors = {north = portal}
  portal: location = garage, direction = north, state = open
  restroom: rooms = {south = garage, north = ?, west = lounge}
  lounge: rooms = {east = canteen, north = ?, south = ?, west = restroom}
  canteen: rooms = {east = ?, north = cookhouse, south = ?, west = lounge}
  formless box: location = canteen, state = {closed, locked}
  cookhouse: rooms = {north = salon, south = canteen, west = ?}
  salon: rooms = {south = cookhouse, west = ?}
  formless passkey: location = inventory

Step: 15 of 27
Environment:
  Feedback: You are in a closet. An usual kind of place. Hey, want to see a chest? Look over there, a chest. The chest is empty, what a horrible day! You scan the room, seeing a trunk. The trunk is empty! This is the worst thing that could possibly happen, ever! You can see a toolbox. The light flickers for a second, but nothing else happens. There is an exit to the east. Don't worry, it is unguarded. There is an exit to the south. Don't worry, it is unblocked. You don't like doors? Why not try going west, that entranceway is unblocked.
  Location: Closet
  Description: You are in a closet. An usual kind of place. Hey, want to see a chest? Look over there, a chest. The chest is empty, what a horrible day! You scan the room, seeing a trunk. The trunk is empty! This is the worst thing that could possibly happen, ever! You can see a toolbox. The light flickers for a second, but nothing else happens. There is an exit to the east. Don't worry, it is unguarded. There is an exit to the south. Don't worry, it is unblocked. You don't like doors? Why not try going west, that entranceway is unblocked.
  Inventory: You are carrying: a formless passkey, a keycard and a type M key.
  Capacity: 3 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
closet: rooms = {east = ?, south = ?, west = salon}
salon: rooms = {south = cookhouse, west = closet}

