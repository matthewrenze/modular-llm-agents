--- user ---
Task: Get ready to pick stuff up and put it in places, because you've just entered TextWorld! Here is how to play! First of all, ensure that the chest drawer within the bedroom is open. After that, take the old key from the chest drawer. Having picked up the old key, look and see that the wooden door within the bedroom is unlocked with the old key. After that, ensure that the wooden door inside the bedroom is open. Then, try to head east. After that, make sure that the refrigerator is open. Having pulled open the refrigerator, pick up the half of a bag of chips from the refrigerator. Then, rest the half of a bag of chips on the stove. And if you do that, you're the winner!

History:
  Step 1: start → location = bedroom
  Step 2: open chest drawer → chest drawer = open; score += 1
  Step 3: take old key from chest drawer → inventory += old key; score += 1
  Step 4: unlock wooden door with old key → wooden door = unlocked; score += 1
  Step 5: open wooden door → wooden door = open; score += 1
  Step 6: go east → location = kitchen; score += 1
  Step 7: open refrigerator → refrigerator = open; score += 1
  Step 8: take half of a bag of chips from refrigerator → inventory += half of a bag of chips; score += 1

Memories:
  bedroom: rooms = {east = kitchen}, doors = {east = wooden door}
  wooden door: location = bedroom, direction = east, state = open
  chest drawer: location = {room = bedroom}, state = {open}
  old key: location = inventory
  kitchen: rooms = {west = bedroom, east = ?, north = ?, south = ?}, doors = {east = screen door, west = wooden door}
  screen door: location = kitchen, direction = east, state = {closed}
  refrigerator: location = {room = kitchen}, state = {open}
  half of a bag of chips: location = inventory

Step: 9 of 20
Environment:
  Feedback: You put the half of a bag of chips on the stove. Your score has just gone up by one point. *** The End *** You scored 7 out of a possible 7, in 9 turns. Would you like to RESTART, RESTORE a saved game, QUIT or UNDO the last command? >
  Location: Kitchen
  Description: You've just shown up in a kitchen. You make out an opened refrigerator. The refrigerator contains an apple. Look out! It's a- oh, never mind, it's just a counter. The counter is normal. But the thing is empty. You bend down to tie your shoe. When you stand up, you notice a stove. You see a half of a bag of chips on the stove. You make out a kitchen island. You see a note on the kitchen island. There is a closed screen door leading east. There is an open wooden door leading west. You need an unblocked exit? You should try going north. There is an exit to the south. Don't worry, it is unguarded.
  Inventory: You are carrying: an old key.
  Capacity: 1 of 10 items
  Score: 7 of 7
  Done: True



--- assistant ---
half of a bag of chips: location = {room = kitchen, on = stove}

