## Template with explanation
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
        {
          "Position": {
            "x": -3.5521,
            "y": 10.8852,
            "z": 527.0432  
          },
          "LookDir": 0  // look direction, 
                        // acceptable value: 0 (forward), 1 (backward), 2 (left), 3 (right)
                        // default: 0
        }
      ]
    }
  ]
}
```