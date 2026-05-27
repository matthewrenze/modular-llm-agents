--- user ---
Task: It's time to explore the amazing world of TextWorld! Here is how to play! First of all, open the antique trunk. After that, pick up the old key from the antique trunk. With the old key, make it so that the wooden door in the bedroom is unlocked with the old key. And then, ensure that the wooden door inside the bedroom is open. After opening the wooden door, travel east. After that, travel south. After that, take the tomato plant from the couch. If you can get your hands on the tomato plant, make an attempt to venture north. After that, sit the tomato plant on the stove within the kitchen. Once that's all handled, you can stop!

History:
  Step 1: start → location = bedroom
  Step 2: open antique trunk → antique trunk = open; score += 1

Step: 3 of 20
Environment:
  Feedback: You take the old key from the antique trunk. Your score has just gone up by one point.
  Location: Bedroom
  Description: You're now in the bedroom. You can see a closed chest drawer. If you haven't noticed it already, there seems to be something there by the wall, it's an antique trunk. I mean, just wow! Isn't TextWorld just the best? What a letdown! The antique trunk is empty! You bend down to tie your shoe. When you stand up, you notice a king-size bed. The king-size bed is ordinary. But the thing hasn't got anything on it. There is a closed wooden door leading east.
  Inventory: You are carrying: an old key.
  Capacity: 1 of 10 items
  Score: 2 of 8
  Done: False
Agent:
  Thought: I have the old key and am in the bedroom facing the closed wooden door to the east; the required sequence is to unlock that door with the old key before opening it and moving on, so the best next step is to unlock the wooden door now.
  Action: unlock wooden door with old key

Step: 4 of 20
Environment:
  Feedback: You unlock wooden door. Your score has just gone up by one point.
  Location: Bedroom
  Description: You're now in the bedroom. You can see a closed chest drawer. If you haven't noticed it already, there seems to be something there by the wall, it's an antique trunk. I mean, just wow! Isn't TextWorld just the best? What a letdown! The antique trunk is empty! You bend down to tie your shoe. When you stand up, you notice a king-size bed. The king-size bed is ordinary. But the thing hasn't got anything on it. There is a closed wooden door leading east.
  Inventory: You are carrying: an old key.
  Capacity: 1 of 10 items
  Score: 3 of 8
  Done: False
Memories:
  bedroom: rooms = {east = ?}, doors = {east = wooden door}
  wooden door: location = bedroom, direction = east, state = {closed, unlocked}
  antique trunk: location = {room = bedroom}, state = {open}
  old key: location = inventory

Plan:
  - [x] Access the old key
    - [x] Open the antique trunk
    - [x] Take the old key from the antique trunk
  - [ ] Reach the room south of the eastern exit
    - [x] Unlock the wooden door with the old key
    - [ ] Open the wooden door
    - [ ] Go east
    - [ ] Go south
  - [ ] Move the tomato plant to the kitchen stove
    - [ ] Take the tomato plant from the couch
    - [ ] Go north
    - [ ] Put the tomato plant on the stove



--- assistant ---
The wooden door is now unlocked but still closed; to follow the required sequence and reach the later rooms, the best next step is to open the wooden door in the bedroom now.

