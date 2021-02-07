## Your Five Classes’ Behavior:
### Bear
- Bear Constructor `public Bear(boolean polar)`: `getColor Color.WHITE` for a polar bear (when polar is true), `Color.BLACK` otherwise (when `polar` is `false`)
- `toString`: Should alternate on each different move between a slash character (/) and a backslash character () starting with a slash. 
- `getMove`: always infect if an enemy is in front, otherwise hop if possible, otherwise turn left.

### Tiger
- Tiger Constructor `public Tiger()`: `getColor` Randomly picks one of three colors (`Color.RED, Color.GREEN, Color.BLUE`) and uses that color for three moves, then randomly picks one of those colors again for the next three moves, then randomly picks another one of those colors for the next three moves, and so on. 
- `toString`:`"TGR"` getMove always infect if an enemy is in front, otherwise if a wall is in front or to the right, then turn left, otherwise if a fellow Tiger is in front, then turn right, otherwise hop.

### White Tiger
- WhiteTiger Constructor `public WhiteTiger()`: `getColor` Always `Color.WHITE`. 
- `toString`: `"tgr"` if it hasn’t infected another Critter yet, `“TGR”` if it has infected. 
- `getMove`: Same as a Tiger. Note: you’ll have to override this method to figure out if it has infected another Critter.

### Giant
- Giant Constructor `public Giant()`: `getColor Color.GRAY` 
- `toString`: "fee" for 6 moves, then "fie" for 6 moves, then "foe" for 6 moves, then "fum" for 6 moves, then repeat. 
- `getMove`: always infect if an enemy is in front, otherwise hop if possible, otherwise turn right.

### Ninja cat
- NinjaCat Constructor `public NinjaCat() getColor` 
- You decide `toString`
- You decide `getMove` 

## Methods description

### `getColor()` 
As the simplest method, we suggest you start writing the `getColor()` method first. For `getColor` you should return whatever color you want the simulator to use when drawing your critter. Colors are represented like `"Color.WHITE"`. For the random colors, each possible choice must be equally likely. You may use either a Random object or the `Math.random()` method. If your color changes based on moves, you will want some way to count how many moves a critter has made. This state should only be updated in the `getMove` method, and simply referenced in others (like `getColor` or `toString`).

### `toString()`
For the toString method, you should return whatever text you want the simulator to use when displaying your critter (normally a single character). Remember, that if your String changes based on moves you might need to keep track of the critter’s number of moves. For this assignment, do not worry about integer overflow (we won’t run the simulation that long).

### `getMove()` 
The `getMove` method can return only 4 different things: 
- `Action.HOP` Move forward one square in its current direction 
- `Action.LEFT` Turn left (rotate 90 degrees counter-clockwise) 
- `Action.RIGHT` Turn right (rotate 90 degrees clockwise) 
- `Action.INFECT` Infect the critter in front of you

This is why your return type is `“Action”`. You will need to use information about the area around your Critter to determine which Action to return. 
For example, Bear, Tiger, WhiteTiger and NinjaCat should all return `Action.INFECT` if an enemy is in front of them. You can tell what is around your critter based on the `CritterInfo` object parameter
