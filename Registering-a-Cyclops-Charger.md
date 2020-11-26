This is very similar to [Registering Upgrade Handlers](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/wiki/Registering-your-UpgradeHandler)

Use the `MCUServices` Register method during your main Patching code
```CS
// Registered using a simple lambda expression
MCUServices.Register.CyclopsCharger<MyCyclopsCharger>((SubRoot cyclops) =>
{
    return new MyCyclopsCharger(cyclops);
});
```

That's all you need to do.  
Assuming the code in your [Cyclops Charger](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/wiki/Creating-a-Cyclops-Charger) is fully self-contained and does not need anything else, you're done!

For sample code, you can check out the main patching code in the [Cyclops Simple Solar Charger](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/blob/master/CyclopsSimpleSolar/MainPatcher.cs#L49).