Originally introduced in the [3.0 update](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/pull/53) and later refined in the [4.0 overhaul](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/pull/73),  **MoreCyclopsUpgrades** can now be used as a public API, allowing other mods to integrate their own cyclops upgrade modules and have them be fully compatible with the Auxiliary Upgrade Console.

---

# Registering your `UpgradeHandler`
Assuming you've read about the `UpgradeHandler` and how to create your own, here you'll learn how to send it over to the MoreCyclopsUpgrades API.

You may have noticed that the `UpgradeHandler` constructor requires a reference to the Cyclops `SubRoot`.
```CSharp
public UpgradeHandler(TechType techType, SubRoot cyclops)
```
You might be asking yourself, _"How can I instantiate an UpgradeHandler if I don't have the SubRoot reference?"_  
The answer to that question is: _"You don't have to. MoreCyclopsUpgrades will instantiate it for you when the Cyclops is ready."_

What you need to provide is how MoreCyclopsUpgrades can do that.  
This is known as an [Abstract Factory Pattern](https://sourcemaking.com/design_patterns/abstract_factory).

Everything starts with a call into `MCUServices.Register.CyclopsUpgradeHandler`.  
MoreCyclopsUpgrades offers a few different ways you can do this, so you can choose whichever style you find most comfortable.
The only rule is that this call **must** happen within Patch time.  
Once a Cyclops has been loaded into the game, it's too late.

### Example 1 - Create a method that returns your UpgradeHandler
```CSharp
public static class QPatch
{
    private static TechType myCyclopsUpgrade;
    public static void Patch()
    {
        // Your patching code
        ....
        MCUServices.Register.CyclopsUpgradeHandler(CreateMyUpgradeHandler);
    }

    private static CreateMyUpgradeHandler(SubRoot cyclops)
    {
        return new UpgradeHandler(myCyclopsUpgrade, cyclops)
        {
            // You could set up your UpgradeHandler right here
            ....
        };
    }
}
```


WiP