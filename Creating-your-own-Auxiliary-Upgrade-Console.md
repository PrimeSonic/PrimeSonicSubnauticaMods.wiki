> Coming in version **5.0**, you can now add your own Auxiliary Upgrade Consoles, in whatever size or shape you want.

# **`AuxiliaryUpgradeConsole`** - Your very own upgrade console made easy

The new class `AuxiliaryUpgradeConsole` will provide most everything your aux upgrade console will need to interact with the Cyclops and the MoreCyclopsUpgrades API.  

Here are the parts of the `AuxiliaryUpgradeConsole` you will interact with:
```CS
namespace MoreCyclopsUpgrades.API.Buildables // Add this to your using statements
{
    /// <summary>
    /// The core functionality of an Auxiliary Upgrade Console.<para/>
    /// Handles basic player interaction, save data, and connecting with the Cyclops sub.
    /// </summary>
    /// <seealso cref="HandTarget" />
    /// <seealso cref="IHandTarget" />
    /// <seealso cref="IProtoEventListener" />
    /// <seealso cref="ICyclopsBuildable" />
    public abstract class AuxiliaryUpgradeConsole : HandTarget, ICyclopsBuildable, IUpgradeSlots // HandTarget implements MonoBehaviour
    {
        /// <summary>
        /// The total number of upgrade slots. This value is constant.
        /// </summary>
        public const int TotalSlots = 6;

        /// <summary>
        /// A read-only collection of the upgrade slot names. These will be used to set up upgrade slots in <see cref="Modules"/>.
        /// </summary>
        public static readonly IEnumerable<string> SlotNames = new string[TotalSlots]
        {
            "Module1",
            "Module2",
            "Module3",
            "Module4",
            "Module5",
            "Module6"
        };

        /// <summary>
        /// Gets the text to display when the player's cursor hovers over this upgrade console.<para/>
        /// By default, this will display the same text as the original AuxUpgradeConsole.
        /// </summary>
        /// <value>
        /// The on hover text to display.
        /// </value>
        protected virtual string OnHoverText { get; } // Overriding this is optional

        /// <summary>
        /// Invoked after <see cref="OnEquip(string, InventoryItem)"/> has finished handling the added item.
        /// </summary>
        public virtual void OnSlotEquipped(string slot, InventoryItem item) { } // You're encouraged to override this to handle things like visual feedback on your upgrade console

        /// <summary>
        /// Invoked after <see cref="OnUnequip(string, InventoryItem)"/> has finished handling the removed item.
        /// </summary>
        public virtual void OnSlotUnequipped(string slot, InventoryItem item) { } // You're encouraged to override this to handle things like visual feedback on your upgrade console

        /// <summary>
        /// The root object container for the <see cref="Equipment"/> modules.
        /// </summary>
        public ChildObjectIdentifier ModulesRoot;

        /// <summary>
        /// Gets the equipment modules.
        /// </summary>
        public Equipment Modules { get; }

        /// <summary>
        /// Gets a value indicating whether this buildable is connected to the Cyclops.
        /// </summary>
        /// <value>
        ///   <c>true</c> if this buildable is connected to cyclops; otherwise, <c>false</c>.
        /// </value>
        /// <see cref="ICyclopsBuildable"/>
        /// <seealso cref="BuildableManager{BuildableMono}.ConnectWithManager(BuildableMono)" />
        public bool IsConnectedToCyclops { get; }

        /// <summary>
        /// Gets the upgrade slots for this upgrade console.
        /// </summary>
        /// <remarks>Value not initialized until after <see cref="Awake"/> is run.</remarks>
        public IEnumerable<UpgradeSlot> UpgradeSlots { get; } // In case you need to check over all of the upgrade slots
    }
}
```
To get started creating your own Auxiliary Upgrade Console Component, create yourself a class that implements `AuxiliaryUpgradeConsole`.
```CS
using MoreCyclopsUpgrades.API.Buildables;

internal class MyCyclopsUpgradeConsole : AuxiliaryUpgradeConsole
{
    // Override any of virtual methods and customize your upgrade console
}
```
# So what will [AuxiliaryUpgradeConsole]() do for me?
This base class will actually handle a lot of things for you, such as:
- Manage the `Equipment` and upgrade modules
- Handle player interaction via the `HandTarget` methods
- Deal with reading and writing of the custom save data for the console and its installed upgrade modules
- And most importantly, connect with MoreCyclopsUpgrades so it functions just like the original Auxiliary Upgrade Console
All this is to say that the only thing you will _really_ need to take care of yourself is how you want your aux upgrade console to look and how that look will change when upgrade modules are added and removed.

# **Remember the Constructable!**
Like any [Buildable](https://github.com/SubnauticaModding/SMLHelper/wiki/Adding-items-the-easier-way) item you mod into the game, your aux upgrade console must have a `Constructable` component.  
If your prefab didn't include one already, you will need to add it yourself.  
And don't forget to set the `allowedInSub` value of the `Constructable` component to `true`.  
You can use the original [AuxCyUpgradeConsole](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/blob/master/MoreCyclopsUpgrades/AuxConsole/AuxCyUpgradeConsole.cs) as an example.

# Just add it like any other custom component
Once you have your `buildable` set up, remember to add your aux upgrade console component to the `GameObject`.  
The code in the `AuxiliaryUpgradeConsole` base class will take action once you build your custom console in the Cyclops.  

# Six Upgrade Slots Only
To maintain some consistency and prevent any one upgrade console from being too powerful,  
all upgrade consoles are limited to **six** slots. No more, no less.