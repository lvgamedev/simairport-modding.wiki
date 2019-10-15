Placeables are most objects to place down, as the name may suggest. They can reach from simple decorations up to vending machine or bar selling stuff.

# Getting started

Making placeables is rather easy, you'll only need a text editor, the system provided editor will work but we recommend some editor like Notepad++, VSCode, whatever you like that has json highlighting.

Placeables have two important parts, the placeable itself and component configs. Every placeable has to have the main placeable structure to function and can have none or a bunch of component config depending on what the object needs to do in game.

For an example placeable (and to copy the basic structure) see the [Expensive Bench example](https://github.com/lvgamedev/simairport-modding/wiki/Expensive-Bench).

For a list of component configs including examples see the [Component Configs list](https://github.com/lvgamedev/simairport-modding/wiki/Component-Configs).

# Structure of a placeable

There's a lot of configurable stuff in a placeable, we'll provide some information on the complicated ones (something like "CreatePrice" should be rather self explanatory).

Make sure that your placeable has a unique "path" value, this can be pretty much anything but is important for the game for loading, saving and finding the correct placeable, if another mod has a placeable with the same path it'll fail to load and may cause more issues downstream!

## DisplayCategories

List describing under which UI categories your placeable may be found.

```
All         = 0
Retail      = 10
Decor       = 20
Comfort     = 30
Operations  = 40
Seating     = 50
Structures  = 60
Tools       = 70
Floors      = 80
Roads       = 90
Fuel        = 100
Baggage     = 110
Food        = 120
```

## RequiredLevels

A list of tech tree levels that are needed to unlock your placeable.

We'll add a list of levels shortly.

## RequiredAdministrators

Same as levels but for admin staff (CTO, CFO, etc.).

This is a list given using the names of the admin stuff you need. E.g. "CFO", "CTO", "Foreman".

## HourlyPriceCategory

Which category your items cost should fall under, this can only be one category.

```
Undefined      = 0
Bank           = 1
Infrastructure = 2
Staff          = 3
Retail         = 4
Terminal_Fees  = 5
Runway_Fees    = 6
Airline_Fees   = 7
Land_Purchase  = 8
Transportation = 9
Materials      = 10
Research       = 11
Cheat          = 12
Fuel           = 13
Taxes          = 14
Maintenance    = 15
Advertising    = 16
Grant          = 17
```

## Properties

## BlockedBy

## Facing configuration

### Marker configuration

### Sprite configuration