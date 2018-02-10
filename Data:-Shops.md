# Shops

The file `./game/data(.new)/shops.json` contains all the available shops in the game.

## Shop Object Composition

We will use the Pawn Shop example below as reference from this point forward. The Pawn Shop shop object has the following structure:

```json
{
    "id": "pawnshop",
    "name": "Pawn Shop",
    "description": "They will buy and sell just about anything.",
    "sell": {
        "enabled": true,
        "sellPricePercent": 1.0,
        "list": [
            { "expRequired": 224, "shopQuantity": -1, "id": "cellphone"}
            ... etc
        ]
    },
    "buy": {
        "enabled": true,
        "resell": true,
        "buyPricePercent": 0.25,
        "list": [],
        "ignoreType": [], 
        "ignoreSubtype": ["drug"]
    }
}
```

## General Details

The following details are required for every shop, unless otherwise specified:

* `id`: A unique ID for the shop, must be a string
* `name`: The shop name shown to players.
* `description`: (optional, but recommended) The description of the shop, which is shown to players.


## Selling

If the shop will be selling things, you will need to specify that in the `sell` object.

The `sell` object consists of the following: 

* `enabled`: If this is set to false the shop will not sell anything and the rest of the object is ignored.
* `sellPricePercent`: Item sell price multiplier. Eg. if an item's base cost is 100, and the multiplier is 1.5, the sell price would be 150. 
* `list`: An array with all the items the shop will sell.

### Sell Item Object

Items the shop well be selling has a specific structure. The structure is:

* `expRequired`: The amount of EXP (reputation) the player needs to be able to buy the item.
* `shopQuantity`: How many of if item the shop has in stock. -1 is considered unlimited.
* `id`: The ID of the item being sold.

## Buying

If the shop will be buying items from players, you will need to specify that in the `buy` object.

The `buy` object consists of the following: 

* `enabled`: If this is set to false the shop will not be buying things from players.
* `resell`: If set/true, items sold to the shop will be put up for sale in the shop for others to re-buy.
* `buyPricePercent`: Item purchase price multiplier. Eg. if an item's base cost is 100, and the multiplier is 1.5, the shop will buy the item for 150. 
* `list`: If set, the shop is only buy items specified in this list, ignoring the "ignore" settings. The list if a simple array containing the item IDs of the items the shop will buy.
* `ignoreType`: If set, the shop will not buy any items of the specific type(s)
* `ignoreSubtype`: If set, the shop will not buy any items of the specific subtype(s)