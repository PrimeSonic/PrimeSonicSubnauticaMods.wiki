**Check the sidebar for the full list of articles and guides**

# CustomBatteries API

For creating **Text Pack Plugins** _(without doing any programming)_ check out [Text-Pack-Patching](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/wiki/Text-Pack-Patching).

For creating custom batteries from a **C# mod**, check out [CbItem-Patching](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/wiki/CbItem-Patching) instead.

# MoreCyclopsUpgrades API Quick Start 

Originally introduced in the [3.0 update](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/pull/53) and later refined in the [4.0 overhaul](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/pull/73),  **MoreCyclopsUpgrades** can now be used as a public API, allowing other mods to integrate their own cyclops upgrade modules and have them be fully compatible with the Auxiliary Upgrade Console.

---

## How to Add your own Custom Cyclops Upgrades
1. [Understand how upgrades are handled in the Cyclops](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/wiki/Understanding-The-Cyclops-Upgrade-Cycle)
2. [Create an upgrade handler](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/wiki/UpgradeHandler-Basics)  
   - (Advanced) [Create an upgrade handler for a collection of upgrades](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/wiki/Grouped-Upgrade-Handlers)
3. [Register your UpgradeHandler](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/wiki/Registering-your-UpgradeHandler)
   - (Optional) [Find your UpgradeHandler during game time](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/wiki/Finding-Registered-UpgradeHandlers)

#### (Optional) Add informative text overlays to your upgrade module when it is viewed from the PDA
1. [Create your info overlay](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/wiki/Making-PDA-Overlay-Icons)
2. [Register your info overlay](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/wiki/Registering-your-Icon-Overlay)

#### (Optional) Add extra status icons to your mod that can display small bits of info from the Cyclops HUDs.
1. [Creating Status Icons](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/wiki/Creating-a-Standalone-Cyclops-Status-Icon)
2. [Registering Status Icons](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/wiki/Registering-a-Standalone-Cyclops-Status-Icon)
---


## How to Add your own buildable Cyclops Upgrade Console
- [Implement the AuxiliaryUpgradeConsole monobehavior](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/wiki/Creating-your-own-Auxiliary-Upgrade-Console)