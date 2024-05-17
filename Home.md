This plugins allows you to perform dimension warp in the same dimension, warp to arbitrary position in other dimension.

# Template with explanation
```
{
  "MainLevelLayout": 0,
  "Definitions": [
    {
      // name of this dimension warp location definition.
      // required for executing dimension warp warden event
      "WorldEventObjectFilter": "O4_1_GARDEN_END", 

      // Dimension to warp to
      // You can perform warping in a single dimension
      "DimensionIndex": "Reality",

      // configuration on warping to this location
      "OnWarp": {
        // When executing 'WarpTeam' events, warp all warpable big pickup items as well.
        // default: true
        "WarpTeam_WarpAllWarpableBigPickupItems": true,

        // When executing 'WarpRange' events, if a player is to be warped 
        // but has his sentry gun deployed outside the specified range,
        // automatically pick up the deployed sentry gun for the player. 
        // default: true
        "WarpRange_WarpDeployedSentryOutsideRange": true,

        // When executing 'WarpItemsInZone' events, only warp warpable items.
        // default: true
        "WarpItemsInZone_OnlyWarpWarpable": true
      },
      "Locations": [
        // list of warp positions,
        // at least 1 position required. In most scenario you should fill in 4 positions.
       
        // warp location for player in the first slot
        {
          "Position": {
            "x": -3.5521,
            "y": 10.8852,
            "z": 527.0432  
          },
          "LookDir": 0  // look direction, 
                        // acceptable value: 0 (forward), 1 (backward), 2 (left), 3 (right)
                        // default: 0
        },

        // warp location for player in the second slot
        {
            // .........
        },

        // warp location for player in the third slot
        {
            // .........
        },

        // warp location for player in the fourth slot
        {
            // .........
        }
      ]
    }
  ]
}
```

# Predefined warden events
## Warp Team [`"Type": 160`]

Warp the full teams to the specified locations.

Deployed sentries would be picked up automatically.

By setting `WarpTeam_WarpAllWarpableBigPickupItems` in the warp location definition, you could decide if you want to warp warpable big pickup items as well.

```
{
  "Type": 160, 
  "WorldEventObjectFilter": "O5_1_HSU_WARP", // warp to the defined locations
  "SoundID": 1998147319, // dimension warp sound
                         // if you dont have any actual dimension, you'll need this SoundID
  "Delay": 0.0
}
```

## Warp Range [`"Type": 161`]
Warp players, warpable big pickup items in the specified range.

_'Range'_ is essentially a sphere, defined by its `origin position` and `radius`.

NOTE: it is possible to have 2 different groups of player separated in 2 different dimensions.

If a player has his sentry deployed outside of the specified range, you could decide if it should automatically pickup the sentry for the player to be warped by setting `WarpRange_WarpDeployedSentryOutsideRange`. 

```
{ 
  "Type": 161, 

  // location to warp to
  "WorldEventObjectFilter": "O5_1_R_Z11",
  
   // origin position
   "Position": {
    "x": -64.6,
    "y": -0.4,
    "z": -30.0
  },

  // range 
  "FogTransitionDuration": 2.5 
}
```

## Warp Items In Zone [`"Type": 162`]

Warp warpable (and possibly also yet-warpable) big pickup items in the specified zone.

This event is mostly used with the previous 2 events to achieve desired big pickup warping behavior.

```
{ 
  "Type": 162,
  "WorldEventObjectFilter": "O5_1_R_Z11",
  
  // warp big pickup item in this zone.
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 6
}
```