This list does not include all available component configs but we'll mention the most important ones.

## Rest Utility

Marks the object as available for resting / sitting (e.g. a bench).

```
    {
      "$type": "POConfig_RestUtility, Assembly-CSharp",
      "moveableChair": false,
      "TimingDisplayCategory": 4,
      "acceptsQueueGeometry": false,
      "queueEnabled": false,
      "concurrency": 4
    }
```

## Ticketing utility

Your object can give tickets to passengers, helpful for going to security.

```
    {
      "$type": "POConfig_TicketingUtility, Assembly-CSharp",
      "TimingDisplayCategory": 1,
      "acceptsQueueGeometry": false,
      "queueEnabled": true,
      "concurrency": 1,
      "staffLimit": -1,
      "workSortOrder": 100,
      "requiresStaffType": 0
    }
```

## Ticketing desk

This is an advanced version of the ticketing utility, it requires to have a UtilityNetwork component on the placeable!

```
    {
      "$type": "POConfig_TicketingDesk, Assembly-CSharp",
      "TimingDisplayCategory": 1,
      "acceptsQueueGeometry": true,
      "queueEnabled": true,
      "concurrency": 1,
      "staffLimit": -1,
      "workSortOrder": 100,
      "requiresStaffType": 0
    }
```

## Utility Network

The utility network component is used to add ports to your placeable like fuel and baggage.

To know where the port should be in the world the component will use the markers starting with `na.`. For a consumer you do `na.consumer`, producer is `na.producer` and h2h is `na.h2h`. For a fuel port use `na.none` and type = 1.

The marker that is used as endpoint also has to be changed to receiverType 3, otherwise it'll not count as endpoint!

Types of ports:
```
Baggage = 0
Fuel    = 1
All     = 2
```

```
    {
      "$type": "POConfig_UtilityNetwork, Assembly-CSharp",
      "type": 0
    }
```

## Effect Emitter

Emits a need (like boredom or information) to the by-standing pax.

Effect types:
```
Environment = 0
Information = 1
```

```
    {
      "$type": "POConfig_Emitter, Assembly-CSharp",
      "affects": 1,
      "intensity": 0.35,
      "distance": 7,
      "isExponential": false,
      "minAngle": 10.0,
      "maxAngle": 170.0,
      "dualDirection": true
    }
```  

## Information Utility

Marks this object as viable for information gathering, does not actually give information need - see Effect emitter above.

```
    {
      "$type": "POConfig_InformationUtility, Assembly-CSharp",
      "isUsedDirectly": false,
      "isXL": false,
      "TimingDisplayCategory": 7,
      "acceptsQueueGeometry": false,
      "queueEnabled": true,
      "concurrency": 5,
      "staffLimit": -1,
      "workSortOrder": 100,
      "requiresStaffType": 0
    }
```

## RunwayUpgrade

Sets your placeable as a runway upgrade that can be placed either exactly on the runway `"requiresRunwayPlacement": true` or off the runway with a distance of `maxDistance` and may be placed only once per runway if set to unique.

Note: If your placeable should be possible to build more than once per runway but only a limited amount you can also use the maxAllowed property of your placeable.

```
    {
      "$type": "POConfig_RunwayUpgrade, Assembly-CSharp",
      "maxDistance": 15,
      "isUnique": true,
      "requiresRunwayPlacement": false
    }

```

## TrashContainer

Marks your placeable to store trash, needed for garbage bins or dumpsters.

```
    {
      "$type": "POConfig_TrashContainer, Assembly-CSharp"
    }
```

## TrashUtility

Marks your placeable as "drain" for trash, pax can dump stuff here.

```
    {
      "$type": "POConfig_TrashUtility, Assembly-CSharp",
      "TimingDisplayCategory": 9,
      "acceptsQueueGeometry": false,
      "queueEnabled": false,
      "concurrency": 10,
      "staffLimit": -1,
      "workSortOrder": 100,
      "requiresStaffType": 0
    }
```

## Electronics vending

A special vending machine to sell electronics (you can sell anything, it'll lower pax boredom)

```
    {
      "$type": "POConfig_ElectronicsVending, Assembly-CSharp",
      "TimingDisplayCategory": 7,
      "acceptsQueueGeometry": false,
      "queueEnabled": true,
      "concurrency": 1,
      "staffLimit": -1,
      "workSortOrder": 100,
      "requiresStaffType": 0,
    }
```

## VendingUtility

Adds the ability to sell stuff (drinks or food mainly).

```
    {
      "$type": "POConfig_VendingMachine, Assembly-CSharp",
      "RevenuePerUsage": 5.0,
      "IsVendingMachine": true,
      "sellsDrinks": true
    }

```

## HungerUtility

Marks your placeable as viable for getting food, needs a VendingUtility to actually sell it.

The property "foodType" is a list of strings, you can add to it by adding food names with quotes and separated by commas.
```"foodType": ["Coke", "Pizza"]```.

Food types available in vanilla:
```
Avocado on Toast
Coffee
Coke
Crisps
Donut
Lemonade
Pizza
Sushi
```

```
    {
      "$type": "POConfig_HungerUtility, Assembly-CSharp",
      "foodType": [],
      "TimingDisplayCategory": 6,
      "acceptsQueueGeometry": false,
      "queueEnabled": true,
      "concurrency": 1,
      "staffLimit": -1,
      "workSortOrder": 100,
      "requiresStaffType": 0
    }

```

## GateAgentDesk

Lets pax use this placeable as a way to board a plane.

```
    {
      "$type": "POConfig_GateAgentDesk, Assembly-CSharp",
      "TimingDisplayCategory": 5,
      "acceptsQueueGeometry": true,
      "queueEnabled": true,
      "concurrency": 2,
      "staffLimit": -1,
      "workSortOrder": 90,
      "requiresStaffType": 0
    }

```

## CashRegister

Used for checking out items bought in a shop or cafe.

```
    {
      "$type": "POConfig_RetailCashRegister, Assembly-CSharp",
      "TimingDisplayCategory": 6,
      "acceptsQueueGeometry": true,
      "queueEnabled": true,
      "concurrency": 1,
      "staffLimit": -1,
      "workSortOrder": 100,
      "requiresStaffType": 0
    }
```

## PA Speaker

Emits PA calls, can be connected to an amp in-game.

```
    {
      "$type": "POConfig_PASystemEmitter, Assembly-CSharp",
      "affects": 0,
      "intensity": 0.8,
      "distance": 12,
      "isExponential": true,
      "minAngle": 360.0,
      "maxAngle": 360.0,
      "dualDirection": false
    }

```

## PA Amplifier

Handles PA Speakers, must be placed in electrical zone.

```
    {
      "$type": "POConfig_PASystemAmplifier, Assembly-CSharp",
      "maxSpeakers": 4,
      "maxGates": 4
    }


```