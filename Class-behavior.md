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

