--- user ---
Task: Get ready to pick stuff up and put it in places, because you've just entered TextWorld! Here is how to play! First of all, ensure that the chest drawer within the bedroom is open. After that, take the old key from the chest drawer. Having picked up the old key, look and see that the wooden door within the bedroom is unlocked with the old key. After that, ensure that the wooden door inside the bedroom is open. Then, try to head east. After that, make sure that the refrigerator is open. Having pulled open the refrigerator, pick up the half of a bag of chips from the refrigerator. Then, rest the half of a bag of chips on the stove. And if you do that, you're the winner!

History:
  Step 1: start → location = bedroom
  Step 2: open chest drawer → chest drawer = open; score += 1
  Step 3: take old key from chest drawer → inventory += old key; score += 1
  Step 4: unlock wooden door with old key → wooden door = unlocked; score += 1

Memories:
  bedroom: rooms = {east = ?}, doors = {east = wooden door}
  wooden door: location = bedroom, direction = east, state = {closed, unlocked}
  chest drawer: location = {room = bedroom}, state = {open}
  old key: location = inventory

Step: 5 of 20
Environment:
  Feedback: You open wooden door. Your score has just gone up by one point.
  Location: Bedroom
  Description: You are in a bedroom. A typical one. You can make out an opened chest drawer. The chest drawer is empty, what a horrible day! You make out an antique trunk. You rest your hand against a wall, but you miss the wall and fall onto a king-size bed. The king-size bed is normal. But there isn't a thing on it. There is an open wooden door leading east.
  Inventory: You are carrying: an old key.
  Capacity: 1 of 10 items
  Score: 4 of 7
  Done: False



--- assistant ---
wooden door: location = bedroom, direction = east, state = open
bedroom: rooms = {east = ?}, doors = {east = wooden door}

