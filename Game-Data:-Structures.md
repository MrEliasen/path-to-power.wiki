# Structures

The file `./game/data(.new)/structures.json` contains all the available structures which are in the game.

## Structure Object Composition

Structures are generally quite simple, as they only refer to other objects by ID, like shops and commands.

Each structure object is defined by a unique ID, for the given structure. We will use the hospital structure as an example below:

```json
"hospital": {
    "name": "Hospital",
    "colour": "#1769ed",
    "shops": [
        "pharmacy"
    ],
    "commands": {
        "/heal": {
            "cost": 1
        }
    }
}
```

## General Details

The following details are required for every structure, unless otherwise specified:

* `name`: The name of the building, which will be shown to the player
* `colour`: The colour of the building's name, in the location information, client-side
* `shops`: An array of shops (defined by their ID) which are available at the structure
* `commands`: An object defining the commands which can be executed at the strcuture location.

### Commands

Each command is defined by the command itself (without parameters). In the above example, the `/heal` command is the difinition, and the values in the object are the modifiers for the command (for more information, see the [Data: Commands](https://github.com/MrEliasen/path-to-power-server/wiki/Data:-Commands) page).