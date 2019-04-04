Originally introduced in the [3.0 update](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/pull/53), **MoreCyclopsUpgrades** can now be used as a public API, allowing other mods to integrate their own cyclops upgrade modules and have them be fully compatible with the Auxiliary Upgrade Console.

---

# Advanced Usages of the `UpgradeHandler` class

In addition to everything explained in part 2, the `UpgradeHandler` class exposes these other public members for you to make use of.

---

### Useful members for upgrades that stack.
If your upgrade module allows multiple copies that stack, you can set the value of the `MaxCount` property to limit how many copies are allowed.  
This defaults to 99 as a means of being "unlimited" since at some point, you wouldn't have any more room for upgrade consoles.
```CSharp
public int MaxCount { get; set; } = 99;
```
Paired with `MaxCount`, the `Count` property will return how many copies of this upgrade module were found across all upgrade consoles.  
The value returned by `Count` will _never_ exceed the value of `MaxCount`, so you can use it directly in your calculations.
```CSharp
public int Count { get; }
```
And to go along with upgrade modules that can be limited to a relatively low number,  
you can register a onto the `OnFirstTimeMaxCountReached` event. This method must contain no parameters and return void.  
This method will only be invoked the first time the value of `MaxCount` is reached.  
It won't be invoked again if additional copies are added that exceed the value of `MaxCount`.
```CSharp
public Action OnFirstTimeMaxCountReached;
```
---
### Prevent upgrades from being added or removed
```CSharp
public delegate bool UpgradeAllowedEvent(SubRoot cyclops, Pickupable item, bool verbose);

public UpgradeAllowedEvent IsAllowedToAdd;
public UpgradeAllowedEvent IsAllowedToRemove;
```
All `Equipment` instances in Subnautica can have an event registered to allow or disallow items to be added or removed.  
These events will be used for those checks, as well as providing a reference to the Cyclops where the event is taking place.  
The MoreCyclopsUpgrade framework will guarantee that these methods are only invoked on your `UpgradeHandler` if the item being checked is of the type it is handling.  
Return `true` from this to allow the item to be added or removed; Return `false` to disallow.  
If you do not register anything on these methods, standard behavior will be used, with basic checks in place to only allow valid Cyclops upgrades that are registered as `EquipmentType.CyclopsModule`.