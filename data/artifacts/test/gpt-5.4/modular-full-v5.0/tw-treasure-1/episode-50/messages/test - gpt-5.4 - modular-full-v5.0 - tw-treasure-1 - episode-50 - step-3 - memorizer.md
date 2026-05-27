--- user ---
Task: It's time to explore the amazing world of TextWorld! Here is how to play! First, it would be a great idea if you could move west. With that accomplished, attempt to take a trip north. Okay, and then, recover the frisbee from the floor of the cellar. And once you've done that, you win!

History:
  Step 1: start → location = basement
  Step 2: go west → location = chamber

Memories:
  basement: rooms = {east = chamber, west = ?}
  chamber: rooms = {east = ?, north = ?, west = basement}
  key: location = {room = chamber, on = floor}

Step: 3 of 20
Environment:
  Feedback: You find yourself in a cellar. A typical one. There is an exit to the north. Don't worry, it is unguarded. There is an exit to the south. Don't worry, it is unblocked. There is a frisbee on the floor.
  Location: Cellar
  Description: You find yourself in a cellar. A typical one. There is an exit to the north. Don't worry, it is unguarded. There is an exit to the south. Don't worry, it is unblocked. There is a frisbee on the floor.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
cellar: rooms = {north = ?, south = chamber}
chamber: rooms = {east = ?, north = cellar, west = basement}
frisbee: location = {room = cellar, on = floor}

