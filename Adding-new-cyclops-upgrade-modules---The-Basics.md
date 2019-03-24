Originally introduced in the [3.0 update](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/pull/53), **MoreCyclopsUpgrades** now allows other mods to integrate their own cyclops upgrade modules and have them be fully compatible with the Auxiliary Upgrade Console.

---
# Understanding the Cyclops upgrade handling cycle

Cyclops upgrades are handled differently than vehicles.  
Instead of checking when an individual upgrade module is added or removed, instead the Cyclops `SubRoot` class checks all upgrades during a single `Update` cycle when its `subModulesDirty` field is set to `true`.  
So cyclops upgrades are handled in this 3 step process:
1. Reset all Upgrades that need to be reset to their inactive state.
2. Check all upgrade slots, counting up which upgrades were found and enabling any simple upgrades.
3. Perform any final handling for any stacking or tiered upgrade modules that need to be fully counted before they can be enabled.

Every time an upgrade module is added or removed from any Cyclops upgrade module, the `subModulesDirty` field is set to `true` and these events all happen again on the next `Update` cycle.

---

# Introducing the UpgradeHandler class
The `UpgradeHandler` defines everything that could need to be done when Cyclops upgrades are updated.

There are several public `event` fields where you can register what actions to take during upgrade handling.  
These here are the most basic ones you will want to be aware of as they correspond to the upgrade cycle explained above.

1. `OnClearUpgrades` : `void UpgradeEvent(SubRoot cyclops)`
  - This event is invoked when upgrades are cleared right before being re-counted.
  - This happens every time upgrades are changed and only once per each type of upgrade.
  - If your upgrade acts as a toggle, you should set it to `false` in this event.
2. `OnUpgradeCounted` : `UpgradeEventSlotBound(SubRoot cyclops, Equipment modules, string slot);`
  - This event is invoked when an matching upgrade module is found and counted.
  - This will happen for each copy found in the cyclops.
This will have all the necessary information to identify where the upgrade module is in the cyclops.
  - If your upgrade acts a a simple toggle, you can set it to `true` in this event without issue.
  - Remember: If more than one copy of the upgrade module is found, then this event will be invoked for each one of those copies.
3. `OnFinishedUpgrades` : `void UpgradeEvent(SubRoot cyclops)`
 - This event is invoked after all upgrade modules have been found and counted.  
 - For simplicity, this event is always invoked, no matter how many copies were found or not.  
   - This is so if your upgrade needs special handling for the zero case, such as with depth modules and tiered engine efficiency upgrades, that can be handled as well.
  - It is up to you to check the `Count` property and respond accordingly.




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