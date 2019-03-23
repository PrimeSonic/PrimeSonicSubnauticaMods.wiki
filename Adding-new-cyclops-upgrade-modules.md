Originally introduced in [Pull Request 53](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/pull/53), MoreCyclopsUpgrades now allows other mods to integrate their own upgrade modules and have them be fully compatible with the Auxiliary Upgrade Console.

This is done using the new `UpgradeHandler` class.  

The `UpgradeHandler` defines everything that could need to be done when Cyclops upgrades are updated.
There are public 3 event fields where you can define what actions to take during upgrade handling.  
Every time an upgrade is added or removed from any Cyclops upgrade module, these events all happen in this order.
1. `OnClearUpgrades`
This event is invoked when upgrades are cleared right before being re-counted.  
This happens every time upgrades are changed and only once per each type of upgrade.  
Events should have this delegate signature:  
`void UpgradeEvent(SubRoot cyclops)`
2. `OnUpgradeCounted`
This event is invoked when an matching upgrade module is found and counted.  
This will happen for each copy found in the cyclops.  
Events should have this delegate signature:  
`UpgradeEventSlotBound(SubRoot cyclops, Equipment modules, string slot);`
3. `OnFinishedUpgrades`
This event is invoked after all upgrade modules have been found and counted.  
This instance's event will be called only if at least 1 matching upgrade module was found.  
Events should have this delegate signature:  
`void UpgradeEvent(SubRoot cyclops)`

Because a new instance needs to be created for each `UpgradeManager` (each Cyclops has its own UpgradeManager) we need to be able to create new copies of the `UpgradeHandler` classes on demand.

External mods should create a method that matches the `HandlerCreator` delegate signature (takes no parameters and returns a new `UpgradeHandler` instance) and register it with the static methods `UpgradeManager.RegisterOneTimeUseHandlerCreator` or `UpgradeManager.RegisterReusableHandlerCreator`.  
All methods registered this way will be executed when a new `UpgradeManager` is initialized.  
Methods registered with `RegisterOneTimeUseHandlerCreator` will be cleared after being used.
This can even be done with anonymous methods, like this:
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

If your upgrade handler can be defined fully from a static context (such as a patch method), this you should use `UpgradeManager.RegisterReusableHandlerCreator`.

If instead your upgrade handler needs access to specific object instances that are not available in the parameters provided by the delegates, then use `UpgradeManager.RegisterOneTimeUseHandlerCreator` instead.

You can attach an event handler to the event `UpgradeManager.UpgradeManagerInitializing`, which will be invoked whenever a new `UpgradeManager` is being initialized, and use this event to send requests into `UpgradeManager.RegisterOneTimeUseHandlerCreator`.