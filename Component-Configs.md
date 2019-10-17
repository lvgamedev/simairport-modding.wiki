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

## Ticketing desk

Your object can give tickets to passengers, helpful for going to security.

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