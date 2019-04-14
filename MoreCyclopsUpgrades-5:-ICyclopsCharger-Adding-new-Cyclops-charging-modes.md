Originally introduced in the [3.1 Update](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/pull/55), the **MoreCyclopsUpgrades** public API can now be used to introduce new forms of power production that work in tandem with the main mod.

***

# How to Setup your Cyclops Charger
Due to the nature of the Cyclops recharge cycle, you will need to create your own class that implements the [`ICyclopsCharger`](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/blob/master/MoreCyclopsUpgrades/CyclopsUpgrades/CyclopsCharging/ICyclopsCharger.cs) interface.  

This interface requires 5 which you can categorize into two groups:
```CSharp
public interface ICyclopsCharger
{
    // Power Production
    float ProducePower(float requestedPower); 

    // Power Info Display
    bool HasPowerIndicatorInfo();
    Atlas.Sprite GetIndicatorSprite();
    string GetIndicatorText();
    Color GetIndicatorTextColor();
}
```

## Power Production
The `ProducePower` method will pass the current Cyclops power deficit in as `requestedPower`.  
This means that `requestedPower` will always be how many energy units the Cyclops needs to be at 100% charge.  
If your power production draws from a limited resource that can be depleted, you can check this value and adjust your code accordingly so as to avoid depleting resources when not needed. 

The `ProducePower` method expects a return value. The amount of energy produced on the current update cycle should be returned after all considerations are done.  
If your class produced now power in this cycle, you can simply return `0f`.  
You can choose to limit the amount of power produce based on `requestedPower` or you can return more if energy is being produced from an otherwise unlimited source.

The way this is used by MoreCyclopsUpgrades is fairly simple.
```CSharp
internal void RechargeCyclops()
{
    ...
    float powerDeficit = Cyclops.powerRelay.GetMaxPower() - Cyclops.powerRelay.GetPower();
    ...
    float power = 0f;
    foreach (ICyclopsCharger charger in PowerChargers)
        power += charger.ProducePower(powerDeficit);

    ChargeCyclops(power, ref powerDeficit);
}
```
Your class should only produce power when `ProducePower` is called, as there is extra handling in place to account for things like the game being paused and other factors that might change how frequently power is produced.

## Power Info Display
The remaining four methods in `ICyclopsCharger` are for communicating info to the player through the Power Indicator Icons.

The Power Indicator Icons a refreshed every 3 seconds or so, during the same event that refreshes the Cyclops Engine Room Console HUD.  
This prevents sudden changes and blinking icons as state sometimes can change rapidly frame to frame.

The `HasPowerIndicatorInfo` method is checked to see if there is any info to display.  
If you prefer not to use the Power Indicator Icons from the MoreCyclopsUpgrades mod, you can simple set this method to always return `false` and you won't have to worry about the others.  
If instead you _do_ want your info displayed along side the original recharging info, read on.

The Power Indicator Icons are simply 1 sprite and 1 line of colored text under it.  
The remaining methods request the info required to set that up and they will _only_ be called when `HasPowerIndicatorInfo` returns `true`.

The `GetIndicatorSprite` method provides the sprite to use.  
You don't always have to use the same sprite.  

The `GetIndicatorText` method provides the text to display.  
You can return `string.Empty` if you prefer not to show text.

The `GetIndicatorTextColor` method will provide the color for the text. If you don't need this to change, you can always simply return `Color.white`.

***

### Registering your ICyclopsCharger
*MoreCyclopsUpgrades* defines a delegate to use for setting up your `ICyclopsCharger` class.
```CSharp
public delegate ICyclopsCharger ChargerCreator(SubRoot cyclops);
```
This will be the _only_ time you will get a reference to the Cyclops.  
So it is recommended your class keep a reference to the cyclops in case it is necessary to determine how much power to produce.

Similar to the `UpgradeManager`, the *MoreCyclopsUpgrades* `PowerManager` class exposes some public methods and an event to use for registering new cyclops chargers.  
```CSharp
public static Action CyclopsChargersInitializing;

public static void RegisterOneTimeUseChargerCreator(ChargerCreator createEvent);
public static void RegisterReusableChargerCreator(ChargerCreator createEvent);
```
> Methods registered with `RegisterReusableHandlerCreator` will be invoked for each Cyclops.
> Methods registered with `RegisterOneTimeUseChargerCreator` will be cleared after being used.

You should review the documentation for [Registering your UpgradeHandlers](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/wiki/MoreCyclopsUpgrades-3:-Registering-your-UpgradeHandlers) as this functions exactly the same.

