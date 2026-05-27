--- user ---
Task: Who's got a virtual machine and is about to play through an profound round of TextWorld? You do! Here is your task for today. First off, if it's not too much trouble, I need you to make an effort to go to the west. With that accomplished, attempt to head north. After that, open the door within the bedchamber. Then, try to travel east. Then, make an effort to go north. Following that, lift the cushion from the floor of the salon. And if you do that, you're the winner!

History:
  Step 1: start → location = vault

Memories:
  vault: rooms = {north = ?, east = ?, west = ?}

Step: 2 of 20
Environment:
  Feedback: You're now in the sauna. You make out an opened safe nearby. The safe is empty! What a waste of a day! There is an exit to the east. Don't worry, it is unblocked. There is an exit to the north. Don't worry, it is unguarded. There is a towel on the floor.
  Location: Sauna
  Description: You're now in the sauna. You make out an opened safe nearby. The safe is empty! What a waste of a day! There is an exit to the east. Don't worry, it is unblocked. There is an exit to the north. Don't worry, it is unguarded. There is a towel on the floor.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
vault: rooms = {north = ?, east = ?, west = sauna}
sauna: rooms = {east = ?, north = ?, west = vault}

