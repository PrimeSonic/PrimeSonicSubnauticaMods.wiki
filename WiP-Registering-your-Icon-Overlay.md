Originally introduced in the [3.0 update](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/pull/53) and later refined in the [4.0 overhaul](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/pull/73),  **MoreCyclopsUpgrades** can now be used as a public API, allowing other mods to integrate their own cyclops upgrade modules and have them be fully compatible with the Auxiliary Upgrade Console.

---

# Registering your custom Icon Overlay class
Now that you've defined how your class works and how it updates, the last step is to simply register your icon overlay.
You'll find this very similar to the way [UpgadeHandlers are registered](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/wiki/Registering-your-UpgradeHandler).  
Since you're probably already familiar with that, we'll just dive right into the examples.


### Option 1 - Using a *method* that returns your `IconOverlay`
This form takes in a `TechType` and a [`CreateIconOverlay`](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/blob/master/MoreCyclopsUpgrades/API/PDA/IconOverlayCreator.cs) delegate method as its one parameter.  
The `CreateIconOverlay` delegate defines this pattern: 
```CSharp
IconOverlay CreateIconOverlay(uGUI_ItemIcon icon, InventoryItem upgradeModule);
```
This means that method to be used here.  
1. Must take in one `ItemIcon` and one `InventoryItem` as its only parameters (in that order)
2. Must return an object that is or inherits from `IconOverlay`.
> It is expected that you will pass the `ItemIcon` and `InventoryItem` parameters to your Icon Overlay constructor.
```CSharp
public static class QPatch
{
    private static TechType myCyclopsUpgrade;
    public static void Patch()
    {
        // Your patching code
        ....
        // In this pattern, you can pass the method by name
        MCUServices.Register.CyclopsUpgradeHandler(CreateMyUpgradeHandlerMethod);
    }

    private static CreateMyUpgradeHandlerMethod(TechType techType, CreateIconOverlay createEvent)
    {
        return new UpgradeHandler(myCyclopsUpgrade, cyclops)
        {
            // You could set up your UpgradeHandler right here
            ....
        };
    }
}
```
This can also be done using anonymous methods.  
As long as the anonymous method follows the same requirements, it doesn't have to have a name.
```CSharp
public static class QPatch
{
    private static TechType myCyclopsUpgrade;
    public static void Patch()
    {
        // Your patching code
        ....
        // In this pattern, you can pass the method by name
        MCUServices.Register.PdaIconOverlay(myCyclopsUpgrade, (uGUI_ItemIcon icon, InventoryItem upgradeModule) =>
        {
            return new MyIconOverlay(icon, upgradeModule);
        });
    }
```

---

### Option 2 - Using a class that implements the `IUpgradeHandlerCreator` *interface*
If passing methods as a parameter feels a little too weird to you, this alternative might serve you better.  
This interface requires a class to implement a method named `CreateUpgradeHandler`.  
Just as before, this `CreateUpgradeHandler` must
1. Take in a `SubRoot cyclops` as its only parameter
2. return an object that is or inherits from `UpgradeHandler`.
> It is expected that you will pass the `SubRoot cyclops` reference to the `UpgradeHandler` constructor.
```CSharp
public static class QPatch
{
    private static TechType myCyclopsUpgrade;
    public static void Patch()
    {
        // Your patching code
        ....        
        var myMaker = new MyUpgradeHandlerMaker()
        MCUServices.Register.CyclopsUpgradeHandler(myMaker);
    }
}

internal class MyUpgradeHandlerMaker : IUpgradeHandlerCreator
{
    public UpgradeHandler CreateUpgradeHandler(SubRoot cyclops)
    {
        return new MyUpgradeHandler(cyclops);
    }
}

internal class MyUpgradeHandler : UpgradeHandler
{
    // You could also create your UpgradeHandler as a new class
    internal MyUpgradeHandler(SubRoot cyclops) 
         : base(QPatch.myCyclopsUpgrade, cyclop)
    {
    }
    ....
}
```

