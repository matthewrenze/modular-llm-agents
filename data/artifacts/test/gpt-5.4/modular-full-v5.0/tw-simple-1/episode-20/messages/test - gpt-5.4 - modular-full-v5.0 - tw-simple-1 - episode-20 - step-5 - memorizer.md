--- user ---
Task: Hey, thanks for coming over to the TextWorld today, there is something I need you to do for me. First of all, you could, like, ensure that the chest drawer in the bedroom is open. Then, take the old key from the chest drawer in the bedroom. Once you have picked up the old key, unlock the wooden door in the bedroom. After that, doublecheck that the wooden door within the bedroom is open. Then, make an attempt to travel east. With that over with, open the screen door. And then, head east. With that accomplished, move south. With that over with, lift the bell pepper from the floor of the garden. Then, attempt to travel north. Then, move west. And then, rest the bell pepper on the stove. And once you've done that, you win!

History:
  Step 1: start → location = bedroom
  Step 2: open chest drawer → chest drawer = open; score += 1
  Step 3: take old key from chest drawer → inventory += old key; score += 1
  Step 4: unlock wooden door with old key → wooden door = unlocked; score += 1

Memories:
  bedroom: rooms = {east = ?}, doors = {east = wooden door}
  wooden door: location = bedroom, direction = east, state = {closed, unlocked}
  old key: location = inventory

Step: 5 of 20
Environment:
  Feedback: You open wooden door. Your score has just gone up by one point.
  Location: Bedroom
  Description: You find yourself in a bedroom. A normal one. You make out a chest drawer. What a letdown! The chest drawer is empty! You can make out an antique trunk. You see a king-size bed. The king-size bed is normal. Looks like someone's already been here and taken everything off it, though. There is an open wooden door leading east.
  Inventory: You are carrying: an old key.
  Capacity: 1 of 10 items
  Score: 4 of 10
  Done: False



--- assistant ---
wooden door: location = bedroom, direction = east, state = open

