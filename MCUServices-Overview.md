Originally introduced in the [3.0 update](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/pull/53) and later refined in the [4.0 overhaul](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/pull/73),  **MoreCyclopsUpgrades** can now be used as a public API, allowing other mods to integrate their own cyclops upgrade modules and have them be fully compatible with the Auxiliary Upgrade Console.

---
# MCUServices

MoreCyclopsUpgrades offers an easy to use, single point of entry for all the services it provides to other mods.  
You will find everything starts in the class `MCUServices`.
```CSharp
// Make use you include this in your using statements to gain access to the MCUServices class.
using MoreCyclopsUpgrades.API;
```
**At this time, `MCUServices` branches off into 3 service collections.**
1. `MCUServices.CrossMod`: Provides a few tools for better cross-compatibility between mods
   - Useful for mods that all want to affect the Cyclops in similar ways.
   - Useful for mods that want to have optional interactions with other mods or vanilla upgrades.
   - This part of the API will grow over time as new features are added once a need for them is identified. 
2. `MCUServices.Register`: Provides the methods to register your own custom code to be used within the framework of MoreCyclopsUpgrades.  
Here you can register the following:
    - **CyclopsCharger**s: Defines new ways for the Cyclops to recharge itself.  
These provide compatibility with the Power Info Icons.
    - **UpgradeHandler**s: Defines how the Cyclops will respond to your new upgrade module.  
These provide compatibility with the Auxiliary Upgrade Console along with a bunch of other features.
    - **PdaIconOverlay**: Defines additional text info that can be overlayed on top the upgrade module's icon when viewed in the PDA Equipment screen.  
Allows you to display some info about the module's status without having to show it via ErrorMessage text.
    - **AuxCyclopsManager**s: Defines a general catch-all class to attach to the Cyclops without it being a MonoBehavior.  
Useful if you have lots of different parts involved in your upgrade and you need a single class to keep everything connected.
3. `MCUServices.Find`: Allows you to find all the above custom classes you've registered once they've been instantiated.  
You can even search for all instances of these classes across all Cyclops subs in the game world if needed.  
Very useful if you're having trouble linking up some new `Monobehavior` to the Cyclops `SubRoot`.
