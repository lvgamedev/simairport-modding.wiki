# Mod Details

Mod Details define dependent mods, mod info, authors, description, minimum SimAirport version ect.

### Example of `moddetails.json` file:

```json
{
   "Author":[
      "<author>"
    ],
   "Description":"<description>",
   "MinRequiredVersion":"0001-01-01T00:00:00",
   "Dependencies":[],
   "Build":0,
   "Version":"<version>",
   "SteamId":0
}
```

### Example filled out:

```json
{
   "Author":[
      "cal3432"
    ],
   "Description":"Infinite Expansion",
   "MinRequiredVersion":"2020-02-10T00:00:00", // February update release date (YEAR MONTH DAY)
   "Dependencies":[],
   "Build":1522,
   "Version":"2.1",
   "SteamId": 1941472368
}
```