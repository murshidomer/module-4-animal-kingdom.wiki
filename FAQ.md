
- You are not writing the main method; your code will not be in control. 
  Instead, you are defining a series of objects that become part of a larger system. 
  For example, you might find that you want to have one of your critters make several moves all at once. 
  You won’t be able to do that. The only way a critter can move is to wait for the simulator to ask it for a move. 
  The simulator is in control, not your critters.
- Critters move around in a world of finite size that is enclosed on all four sides by walls.
- You should include a constructor for each class you write as most classes need to keep track of number of moves or other variables.
- For classes that always use the same Strings/Colors, you should declare them as class constants.
- The simulator has several supporting classes that are included (CritterModel, CritterFrame, etc). 
  You can in general ignore these classes. When you compile CritterMain, these other classes will be compiled. 
  The only classes you will have to modify and recompile are CritterMain (if you change what critters to include in the simulation) 
  and your own individual Critter classes.
- Do not implement any Critter behavior in the CritterMain class. 
  The only classes that are graded are your 5 Critter classes, so if the behavior is not in that class, it is not graded.