# OOP — Fantasy Football Example

Imagine a small fantasy football app that keeps a squad of players. This example is only about how to organise the code; it does not try to copy the official Fantasy Premier League rules or scoring.

## Start with the difference

| Pillar | Plain meaning | In the fantasy squad |
|---|---|---|
| **Abstraction** | Give the user a simple set of things they can do. | Call `team.addPlayer(...)` without needing to know how the team stores its players. |
| **Encapsulation** | Keep the object's data under its own control. | The `players` list is private; the rest of the program changes it through methods. |
| **Inheritance** | Make a more specific type from a general type. | A `Goalkeeper` and a `Midfielder` are both kinds of `Player`. |
| **Polymorphism** | Call the same method through a shared type and get behaviour for the actual object. | A `Player` list can hold both types; `position()` returns the right position for each one. |

![Abstraction: a simple team interface](figures/fantasy-abstraction.svg)

*Abstraction is the simple set of operations the rest of the program uses.*

![Encapsulation: team data stays inside the team](figures/fantasy-encapsulation.svg)

*Encapsulation keeps the player list private and controls how it changes.*

![Inheritance: specific player types share Player](figures/fantasy-inheritance.svg)

*Inheritance captures the “Goalkeeper is a Player” relationship.*

![Polymorphism: same call, type-specific result](figures/fantasy-polymorphism.svg)

*Polymorphism lets the same `position()` call behave according to the actual player type.*

## A small Java example

This fits in one file called `FantasyExample.java`. Only `FantasyExample` is public; the other classes are package-private so they can sit beside it in this short example.

```java
import java.util.ArrayList;
import java.util.List;

abstract class Player {
    private final String name; // Each player keeps its own name.

    Player(String name) {
        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException("Player name is required");
        }
        this.name = name;
    }

    public String getName() {
        return name; // Other classes can read the name, but cannot replace the field.
    }

    public abstract String position(); // Every specific player type supplies its own answer.
}

class Goalkeeper extends Player {
    Goalkeeper(String name) {
        super(name); // Run Player's constructor to set and check the shared name.
    }

    @Override
    public String position() {
        return "Goalkeeper"; // Goalkeeper's version of the shared method.
    }
}

class Midfielder extends Player {
    Midfielder(String name) {
        super(name);
    }

    @Override
    public String position() {
        return "Midfielder"; // Same method name, different implementation.
    }
}

class FantasyTeam {
    private final List<Player> players = new ArrayList<>(); // The list is private to the team.

    public void addPlayer(Player player) {
        if (player == null) {
            throw new IllegalArgumentException("Player cannot be null");
        }
        players.add(player); // Callers add through this method instead of editing the list.
    }

    public void printSquad() {
        for (Player player : players) { // Each item is handled through the shared Player type.
            System.out.println(player.getName() + " - " + player.position());
            // Java calls Goalkeeper.position() or Midfielder.position() for the actual object.
        }
    }
}

public class FantasyExample {
    public static void main(String[] args) {
        FantasyTeam team = new FantasyTeam();
        team.addPlayer(new Goalkeeper("Alex"));
        team.addPlayer(new Midfielder("Jamie"));
        team.printSquad();
    }
}
```

`Player` holds the shared name and requires every concrete player type to provide `position()`. `FantasyTeam` exposes `addPlayer()` and `printSquad()` instead of exposing its list. In the loop, `player` is declared as `Player`, but Java still calls the implementation for the object's real type. That's the key idea behind polymorphism.

The exception checks keep invalid values out of the objects. In a real project, tests would check normal construction and the invalid cases too.

## When OOP fits — and when it doesn't

OOP is useful when the program has things with data and behaviour that belong together, especially when there are a few related kinds of thing. A player has a name and a position; a team keeps and works with players.

It is not necessary to make a class for every noun. A one-off calculation with no state may just be a method. Inheritance is a good fit when one type really is a more specific kind of another; it is a poor fit when it is being used only to share a few lines of code. If two unrelated types need the same behaviour, an interface may be clearer.

## How this connects to the project brief

The brief asks for a small scenario, inheritance and polymorphism, exceptions for invalid method input, and unit tests. It also asks for a runnable `main` method rather than console prompts, plus a README with a project overview, class diagram, run instructions, and possible next steps.

A fantasy football squad is one possible scenario. The classes above are only a learning example; the actual project code can live in your IntelliJ project.
