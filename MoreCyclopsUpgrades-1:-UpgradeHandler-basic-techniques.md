Originally introduced in the [3.0 update](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/pull/53), **MoreCyclopsUpgrades** can now be used as a public API, allowing other mods to integrate their own cyclops upgrade modules and have them be fully compatible with the Auxiliary Upgrade Console.

---
# Understanding the Cyclops upgrade handling cycle

Cyclops upgrades are handled differently than vehicles.  
Instead of checking when an individual upgrade module is added or removed, the Cyclops `SubRoot` class checks all upgrades during a single `Update` cycle when its `subModulesDirty` field is set to `true` .  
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

