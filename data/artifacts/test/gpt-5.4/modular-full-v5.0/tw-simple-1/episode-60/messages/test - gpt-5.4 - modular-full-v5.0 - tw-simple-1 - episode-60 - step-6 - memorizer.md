--- user ---
Task: Welcome to TextWorld! First of all, you could, like, look and see that the chest drawer in the bedroom is open. After that, take the old key from the chest drawer. And then, assure that the wooden door is unlocked. Then, ensure that the wooden door is open. After that, head east. And then, assure that the refrigerator is wide open. Once you have opened the refrigerator, retrieve the milk from the refrigerator. After you have picked up the milk, place the milk on the stove. That's it!

History:
  Step 1: start → location = bedroom
  Step 2: take old key from chest drawer → failure = can't see old key
  Step 3: open chest drawer → chest drawer = open
  Step 4: take old key from chest drawer → inventory += old key
  Step 5: unlock wooden door with old key → wooden door = unlocked

Memories:
  bedroom: rooms = {east = ?}, doors = {east = wooden door}
  wooden door: location = bedroom, direction = east, state = {closed, unlocked}
  chest drawer: location = bedroom, state = open
  old key: location = inventory

Step: 6 of 20
Environment:
  Feedback: You open wooden door.
  Location: Bedroom
  Description: You arrive in a bedroom. A typical one. You see a chest drawer. What a letdown! The chest drawer is empty! You smell a great smell, and follow it to an antique trunk. There's something strange about this thing being here, but you don't have time to worry about that now. Oh, great. Here's a king-size bed. Looks like someone's already been here and taken everything off it, though. There is an open wooden door leading east.
  Inventory: You are carrying: an old key.
  Capacity: 1 of 10 items
  Score: 0 of 3
  Done: False



--- assistant ---
wooden door: location = bedroom, direction = east, state = open

