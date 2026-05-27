--- user ---
Task: Welcome to TextWorld! Here is how to play! First stop, take a trip west. Next, look and see that the passageway in the vault is wide open. If you have pulled open the passageway, try to take a trip west. And then, go to the south. Next, try to go east. And then, venture east. And then, open the gate. And then, venture south. Once you finish that, pick-up the latchkey from the floor of the cookhouse. Once that's all handled, you can stop!

History: N/A

Step: 1 of 20
Environment:
  Location: Workshop
  Description: You've just shown up in a workshop. You see an opened safe close by. What a letdown! The safe is empty! You can make out a desk. The desk is usual. On the desk you make out a keycard. I mean, just wow! Isn't TextWorld just the best? You need an unblocked exit? You should try going west.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False
Memories:
  workshop: rooms = {west = ?}
  keycard: location = {room = workshop, on = desk}

Plan:
  - [ ] Reach the cookhouse
    - [ ] Go west
    - [ ] Look
    - [ ] Go west
    - [ ] Go south
    - [ ] Go east
    - [ ] Go east
    - [ ] Open the gate
    - [ ] Go south
  - [ ] Take the latchkey
    - [ ] Take the latchkey



--- assistant ---
The task gives an explicit route starting from the workshop, and the room description also says the exit to use is west, so the best next step is to go west toward the vault.

