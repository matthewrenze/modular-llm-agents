--- user ---
Task: You are hungry! Let's cook a delicious meal. Check the cookbook in the kitchen for the recipe. Once done, enjoy your meal!

History:
  Step 1: start → location = kitchen

Step: 1 of 20
Agent:
  Thought: The first priority is to learn the recipe so we know which ingredients and prep steps are actually required; the cookbook is on the counter, so we should take it first.
  Action: take cookbook from counter

Step: 2 of 20
Environment:
  Feedback: You take the cookbook from the counter.
  Location: Kitchen
  Description: You are in a kitchen. A standard one. You can make out a fridge. The fridge contains a raw egg and a raw chicken wing. Oh, great. Here's an oven. Empty! What kind of nightmare TextWorld is this? You make out a table. Wow, isn't TextWorld just the best? The table is massive. But the thing is empty, unfortunately. You make out a counter. The counter is vast. On the counter you make out a red apple, a red hot pepper and a yellow apple. You make out a stove. The stove is conventional. But the thing is empty. What, you think everything in TextWorld should have stuff on it?
  Inventory: You are carrying: a cookbook.
  Capacity: 1 of 10 items
  Score: 0 of 4
  Done: False



--- assistant ---
take cookbook from counter → inventory += cookbook

