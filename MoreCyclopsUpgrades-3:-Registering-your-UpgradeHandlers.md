Originally introduced in the [3.0 update](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/pull/53), **MoreCyclopsUpgrades** can now be used as a public API, allowing other mods to integrate their own cyclops upgrade modules and have them be fully compatible with the Auxiliary Upgrade Console.

---

# Adding your UpgradeHandler to the UpgradeManager

Once you have defined how your `UpgradeHandler` will behave, it's time to register it with the `UpgradeManager`.  
The `UpgradeManager` is a companion class added to each Cyclops `SubRoot` instance that deals with all upgrades across both the engine room upgrade console and all auxiliary upgrade consoles.

> The `UpgradeManager` is **NOT** a `MonoBehaviour`.  
It is just a class and `MoreCyclopsUpgrades` handles how it stays referenced to the Cyclops.

Because each Cyclops `SubRoot` instance gets its own `UpgradeManager`, we need to be able to create a new instance of each `UpgradeHandler` class on demand.  

For this, you will find than there is another delegate that was defined just for this purpose.  
```CSharp
public delegate UpgradeHandler HandlerCreator();
```
This method signature takes no parameters and returns an `UpgradeHandler` instance.  
The method provided will be invoked by the `UpgradeManager` when it first initializes.

External mods should create a method that matches the `HandlerCreator` delegate signature (takes no parameters and returns a new `UpgradeHandler` instance) and register it with the static methods `UpgradeManager.RegisterOneTimeUseHandlerCreator` or `UpgradeManager.RegisterReusableHandlerCreator`.  

# Registering upgrades from a static context
If your `UpgradeHandler` can be fully defined from a `static` context, such as a patch method,  
then you should use `UpgradeManager.RegisterReusableHandlerCreator`.

This can be done with anonymous methods, like this:
```CSharp
UpgradeManager.RegisterReusableHandlerCreator(() =>
{
    return new UpgradeHandler(TechType.CyclopsSonarModule)
    {
        OnClearUpgrades = (SubRoot cyclops) => { cyclops.sonarUpgrade = false; },
        OnUpgradeCounted = (SubRoot cyclops, Equipment modules, string slot) => { cyclops.sonarUpgrade = true; },
    };
});
```
Or instead you can create a method that returns the `UpgradeHandler` and just pass the method name in like this.
```CSharp
private static UpgradeHandler DecoyUpgradeHandler()
{
    return new UpgradeHandler(TechType.CyclopsDecoyModule)
    {
        OnClearUpgrades = (SubRoot cyclops) => { cyclops.decoyTubeSizeIncreaseUpgrade = false; },
        OnUpgradeCounted = (SubRoot cyclops, Equipment modules, string slot) => { cyclops.decoyTubeSizeIncreaseUpgrade = true; },
    };
}

// Somewhere in your patch method
UpgradeManager.RegisterReusableHandlerCreator(DecoyUpgradeHandler);
```
> Methods registered with `RegisterReusableHandlerCreator` will be invoked for each Cyclops.

# Registering upgrades from a non-static context
If instead your upgrade handler needs access to a specific object instance that is not available in the parameters already provided by the delegates, then use `UpgradeManager.RegisterOneTimeUseHandlerCreator` instead.

Usage is the same as above, for example
```CSharp
private void SetupPowerManagerUpgrades()
{
    PowerManager powerManager = this.Manager.PowerManager;

    RegisterOneTimeUseHandlerCreator(() =>
    {
        var efficiencyUpgrades = new TieredUpgradesHandlerCollection<int>(0);
        TieredUpgradeHandler<int> engine1 = efficiencyUpgrades.CreateTier(TechType.PowerUpgradeModule, 1);
        TieredUpgradeHandler<int> engine2 = efficiencyUpgrades.CreateTier(CyclopsModule.PowerUpgradeMk2ID, 2);
        TieredUpgradeHandler<int> engine3 = efficiencyUpgrades.CreateTier(CyclopsModule.PowerUpgradeMk3ID, 3);

        powerManager.EngineEfficientyUpgrades = efficiencyUpgrades; // The PowerManager needs this reference
        return efficiencyUpgrades;
    });
...
```
> Methods registered with `RegisterOneTimeUseHandlerCreator` will be cleared after being used.

To make it easy to know when a new `UpgradeManager` is being initialized so that your mod can call into `UpgradeManager.RegisterOneTimeUseHandlerCreator`, a static event was added that is invoked whenever a new `UpgradeManager` is being initialized.

You can attach an event handler to the static field `UpgradeManager.UpgradeManagerInitializing` and use this event to send requests into `UpgradeManager.RegisterOneTimeUseHandlerCreator`.
```CSharp
// When a new UpgradeManager is initialized, we can register all the one time use UpgradeHandler creation methods.
UpgradeManager.UpgradeManagerInitializing += SetupPowerManagerUpgrades;
```
Remember to de-register your method from the event if you don't want that same one being invoked again when there is another Cyclops added to the game space.




