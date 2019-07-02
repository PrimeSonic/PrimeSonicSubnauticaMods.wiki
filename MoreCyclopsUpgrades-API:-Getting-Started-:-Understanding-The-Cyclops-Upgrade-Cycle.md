Originally introduced in the [3.0 update](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/pull/53) and later refined in the [4.0 overhaul](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/pull/73),  **MoreCyclopsUpgrades** can now be used as a public API, allowing other mods to integrate their own cyclops upgrade modules and have them be fully compatible with the Auxiliary Upgrade Console.

---
# Understanding the Cyclops upgrade handling cycle

Cyclops upgrades are handled differently than vehicles.  
Instead of checking when an individual upgrade module is added or removed, the Cyclops `SubRoot` class checks all upgrades during a single `Update` cycle when its `subModulesDirty` field is set to `true` .  
So cyclops upgrades are handled in this 3 step process:
1. Reset all Upgrades that need to be reset to their inactive state.
2. Check all upgrade slots, counting up which upgrades were found and enabling any simple upgrades.
3. Perform any final handling for any stacking or tiered upgrade modules that need to be fully counted before they can be enabled.

Every time an upgrade module is added or removed from any Cyclops upgrade module, the `subModulesDirty` field is set to `true` and these events all happen again on the next `Update` cycle.