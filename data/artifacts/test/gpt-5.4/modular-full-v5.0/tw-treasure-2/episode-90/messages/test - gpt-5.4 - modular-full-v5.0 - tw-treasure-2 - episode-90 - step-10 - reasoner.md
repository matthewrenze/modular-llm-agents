--- user ---
Task: Welcome to TextWorld! Here is how to play! First stop, take a trip west. Next, look and see that the passageway in the vault is wide open. If you have pulled open the passageway, try to take a trip west. And then, go to the south. Next, try to go east. And then, venture east. And then, open the gate. And then, venture south. Once you finish that, pick-up the latchkey from the floor of the cookhouse. Once that's all handled, you can stop!

History:
  Step 1: start → location = workshop
  Step 2: go west → location = vault
  Step 3: look → failure = passageway is closed
  Step 4: open passageway → passageway = open
  Step 5: go west → location = pantry
  Step 6: go south → location = salon
  Step 7: go east → location = recreation zone
  Step 8: go east → location = closet

Step: 9 of 20
Environment:
  Feedback: You open gate.
  Location: Closet
  Description: You're now in a closet. Let's see what's in here. You can see a closed typical looking case here. You make out a table. But the thing hasn't got anything on it. There is an open gate leading south. There is an open portal leading west.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False
Agent:
  Thought: The gate is open and the walkthrough’s next required step is to go south from the closet, which should move us closer to the cookhouse where the latchkey is located.
  Action: go south

Step: 10 of 20
Environment:
  Feedback: You have stumbled into the most normal of all possible cookhouses. There is an open gate leading north. There is an open door leading west. There is a latchkey on the floor.
  Location: Cookhouse
  Description: You have stumbled into the most normal of all possible cookhouses. There is an open gate leading north. There is an open door leading west. There is a latchkey on the floor.
  Inventory: You are carrying nothing.
  Capacity: 0 of 10 items
  Score: 0 of 1
  Done: False
Memories:
  workshop: rooms = {west = vault}
  keycard: location = {room = workshop, on = desk}
  vault: rooms = {west = pantry, south = ?, east = workshop}, doors = {west = passageway, south = gateway}
  passageway: location = vault, direction = west, state = open
  gateway: location = vault, direction = south, state = open
  pantry: rooms = {east = vault, north = ?, south = salon}
  salon: rooms = {east = recreation zone, north = ?, south = pantry}
  recreation zone: rooms = {east = closet, north = ?, west = ?}
  closet: rooms = {south = cookhouse, west = recreation zone}, doors = {south = gate}
  gate: location = closet, direction = south, state = open
  cookhouse: rooms = {north = closet, west = ?}
  latchkey: location = {room = cookhouse, on = floor}

Plan:
  - [x] Reach the cookhouse
    - [x] Go west
    - [x] Look
    - [x] Open the passageway
    - [x] Go west
    - [x] Go south
    - [x] Go east
    - [x] Go east
    - [x] Open the gate
    - [x] Go south
  - [ ] Take the latchkey
    - [ ] Take the latchkey



--- assistant ---
We’re in the cookhouse and the walkthrough’s final required step is to pick up the latchkey, which is visible on the floor. Taking it should complete the task.

