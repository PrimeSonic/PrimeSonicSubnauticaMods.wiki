Originally introduced in the [3.0 update](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/pull/53) and later refined in the [4.0 overhaul](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/pull/73),  **MoreCyclopsUpgrades** can now be used as a public API, allowing other mods to integrate their own cyclops upgrade modules and have them be fully compatible with the Auxiliary Upgrade Console.

---

# Adding Info Overlays to your Upgrade Modules
One of the nifty new features added in the 4.0 overhaul was a simple to use system for having upgrade module icons display text when the PDA screen is open and viewing the upgrade console equipment screen.  
This works for both the original engine room upgrade console or any auxiliary upgrade console.

Same as with the UpgradeHandlers and CyclopsChargers, the IconOverlays are also implement an [Abstract Factory Design Pattern](https://sourcemaking.com/design_patterns/abstract_factory).  
This means that MoreCyclosUpgrades will handle when your IconOverlay class will be constructed and updated.

## Creating your Icon Overlay Class
Your custom icon overlay class starts by inheriting from the abstract [IconOverlay](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/blob/master/MoreCyclopsUpgrades/API/PDA/IconOverlay.cs) class.
```CSharp
internal class MyOverlay : IconOverlay
{
    public EngineOverlay(uGUI_ItemIcon icon, InventoryItem upgradeModule) : base(icon, upgradeModule)
    { 
        // Constructor logic goes here
    }

    public override void UpdateText()
    {
        // This methods is where you can update the text elements provided in the base class
    }
}
```
Remember, all text updates must happen in the `UpdateText` method.  
MoreCyclopsUpgrades will call this method at regular intervals while the PDA is displayed and whenever an upgrade module is added or removed.  
Once the PDA is closed, the icons will be cleared away and no more update calls will be made.  

> You'll notice there is nothing in the `Find` APIs to locate your registered icon overlay classes.  
This is intentional as these class instances are created and destroyed on demand.  
They don't persist like `UpgradeHandlers` and there can even be multiple instances of the same icon over lay class if there are multiple instances of the same type of upgrade being viewed in the same upgrade console.  

### What the `IconOverlay` base class gives you

The base `IconOverlay` class creates 3 [Unity Text](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/blob/master/MoreCyclopsUpgrades/API/PDA/IconOverlayText.cs) elements and offers a [simplified interface](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/blob/master/MoreCyclopsUpgrades/API/PDA/IIconOverlayText.cs) to manage them.  
You can access these interfaces like this:
```CSharp
base.UpperText
base.MiddleText
base.LowerText
```
You also have access to:
1. The Cyclops `SubRoot` instances where this is all taking place
```CSharp
base.Cyclops
````
2. The exact `InventoryItem` that the icon represents (for accessing any additional components on the item)
```CSharp
base.Item
```
3. The `TechType` of the upgrade module (for quicker access than going through the InventoryItem)
```CSharp
base.TechType
```
4. The actual `uGUI_ItemIcon` element that is displaying the icon itself (for advanced users)
```CSharp
base.Icon
```

Ultimately, what you do with your icon overlay class is entirely up to you.  
The base class provides you with a ton of tools to work with.  
But since this is about displaying some relevant info about your custom cyclops upgrade, you might consider starting with a call to `MCUServices.Find.CyclopsUpgradeHandler` to locate the `UpgradeHandler` associated to this module and use that to drive what the text says.  
Here's just some examples of this in action:
- [Cyclops Auto Defense System](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/blob/master/CyclopsAutoZapper/ZapperIconOverlay.cs)
- [Cyclops Bioreactor Booster](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/blob/master/CyclopsBioReactor/Management/BoosterOverlay.cs)
- [Cyclops Engine Efficiency Modules](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/blob/master/CyclopsEngineUpgrades/Handlers/EngineOverlay.cs)
- [Cyclops Speed Booster](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/blob/master/CyclopsSpeedUpgrades/SpeedOverlay.cs)

And that's it. Now go make something great! 