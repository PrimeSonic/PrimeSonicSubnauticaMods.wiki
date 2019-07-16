Originally introduced in the [3.0 update](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/pull/53) and later refined in the [4.0 overhaul](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/pull/73),  **MoreCyclopsUpgrades** can now be used as a public API, allowing other mods to integrate their own cyclops upgrade modules and have them be fully compatible with the Auxiliary Upgrade Console.

---
# Understanding the Cyclops upgrade handling cycle

Cyclops upgrades are handled differently than vehicles.  
Instead of checking when an individual upgrade module is added or removed, the Cyclops `SubRoot` class checks all upgrades during a single `Update` cycle when its `subModulesDirty` field is set to `true`.  
MoreCyclopsUpgrades makes use of this cycle and generally mimics the same process but instead of the `SubRoot` class itself handling the upgrade module effects directly, it is the `UpgradeHandler` instances that handle any effects for type of upgrades they are managing.

Cyclops upgrades are handled in this 3 step process:
1. **Clear Upgrades**  
Reset all upgrades that need to be reset to their inactive state and set their Count values to 0.  
This mimics how the Cyclops handles its original upgrade cycle.
2. **Count Upgrades**  
Check all upgrade slots, one by one, counting up which upgrades were found.  
Some simple upgrades can be enabled here.
3. **Finalize Upgrades**  
Perform any final handling needed.  
Stacking or tiered upgrade modules need to be fully counted before they can be enabled.  
Simple upgrades can be enabled here by checking if a corresponding upgrade module was found in the previous step.

Every time an upgrade module is added or removed from any Cyclops upgrade module, the `subModulesDirty` field is set to `true` and these events all happen again on the next `Update` cycle.