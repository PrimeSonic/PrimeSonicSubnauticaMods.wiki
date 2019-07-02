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
1. `MCUServices.CrossMod`: Provides a few tools for better cross-compatibility between mods that all want to affect the Cyclops in similar ways.  
    - While this will certainly expand as new features are added, at the time of writing this wiki, the only tools here are for dealing with the **Cyclops Fabricator** and the **Cyclops Power Rating**.
2. `MCUServices.Register`: Provides the methods to register your own custom code to be used within the framework of MoreCyclopsUpgrades.  
Here you can register the following:
    - **Cyclops Chargers**: Defines new ways for the Cyclops to recharge itself.
    - **Cyclops Upgrade Handlers**: Defines how the Cyclops will respond to your new upgrade module.
    - **Aux Cyclops Managers**: Defines a general catch-all class you can use for whatever you need. As with Chargers and Upgrade Handlers, MoreCyclopsUpgrades will create Aux Managers at the right time and will keep them referenced and ready to find with nothing more than a reference to the `SubRoot` instance. (keep reading).
3. `MCUServices.Find`: Allows you to find all the above custom classes you've registered once they've been instantiated.  
You can even search for all instances of these classes across all Cyclops subs in the game world if needed.  
Very useful if you're having trouble linking up some new `Monobehavior` to the Cyclops `SubRoot`.
