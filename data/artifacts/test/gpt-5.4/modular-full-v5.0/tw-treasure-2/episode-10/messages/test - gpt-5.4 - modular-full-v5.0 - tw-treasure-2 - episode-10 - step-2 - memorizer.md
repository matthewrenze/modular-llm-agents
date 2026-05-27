--- user ---
Task: Welcome to TextWorld! Here is how to play! Your first objective is to make an attempt to travel north. Then, lift the coffee cup from the floor of the kitchen. Alright, thanks!

History:
  Step 1: start → location = steam room

Memories:
  steam room: rooms = {north = ?, west = ?}
  case: location = steam room, state = {closed, locked}

Step: 2 of 20
Environment:
  Feedback: You've entered a kitchen. You don't like doors? Why not try going south, that entranceway is unguarded. There is a coffee cup on the floor.
  Location: Kitchen
  Description: You've entered a kitchen. You don't like doors? Why not try going south, that entranceway is unguarded. There is a coffee cup on the floor.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False



--- assistant ---
steam room: rooms = {north = kitchen, west = ?}
kitchen: rooms = {south = steam room}
coffee cup: location = {room = kitchen, on = floor}

