Welcome to the module-4-animal-kingdom wiki!
Every object in this world is a "critter", where Critter is the super class with default behavior defined. You will be writing five classes, each representing a different type of Animal: Bear, Tiger, WhiteTiger, Giant and NinjaCat. All of the classes you right should be sub classes of Critter. On each round of the simulation, each critter is asked for 3 pieces of information:

    How should it act?
    What color is it?
    What string represents that critter?

These 3 pieces of information are provided by 3 methods present in each Critter class. You will be responsible for overriding these methods and programming their appropriate behavior:

`public Action getMove(CritterInfo info) { ... }`

`public Color getColor() { ... }`

`public String toString() { ... }`

For example, here is a Food class who would always appear as a green “F” that would try to infect whatever critter is in front of it:

```
import java.awt.*;

public class Food extends Critter { 
  public Action getMove(CritterInfo info) { 
  return Action.INFECT; 
}

public Color getColor() {
    return Color.GREEN;
}

public String toString() {
    return "F";
}

}
```