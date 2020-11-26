Because of the public members on the [Cyclops Charger](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/wiki/Creating-a-Cyclops-Charger), you may want to reuse this data somewhere else in your mod.

One common example is linking a Cyclops Charger to a Cyclops Upgrade and displaying the info from the [PDA Icon Overlay](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/wiki/Making-PDA-Overlay-Icons).

Finding your Cyclops Charger is made simple through `MCUServices`.
```CS
// Will return the requested Charger, by type, in the Cyclops SubRoot instance passed to it.
MyCharger charger = MCUServices.Find.CyclopsCharger<MyCharger>(subroot);
```

From here you can do all sorts of things with the data.  
For sample code, check out the PDA Overlay system of the [Cyclops Simple Solar Charger](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/blob/master/CyclopsSimpleSolar/SolarPdaOverlay.cs).