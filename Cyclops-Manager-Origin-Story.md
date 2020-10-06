The [CyclopsManager](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/blob/master/MoreCyclopsUpgrades/Managers/CyclopsManager.cs) was a design pattern born out of necessity.  
When modded Buildables were newly constructed inside the Cyclops or were being loaded from save data,  
it was often the issue that the Buildable's main `Monobehavior` wasn't able to find the Cyclops `SubRoot` by looking through its own parent components.
```CSharp
// From the buildable's main MonoBehavior
private void Start()
{
    SubRoot cyclops = this.gameObject.GetComponentInParent<SubRoot>();
    // Searching from child to parent would actually return null even though the monobehavior is in a Cyclops
```

However, it _was_ possible to find the Buildable's component by starting at the Cyclops `SubRoot` and looking through its child components.
```CSharp
// From the Aux Cyclops Manager
internal void Find()
{
    SubRoot cyclops = Cyclops;
    MyCyclopsBuildable[] buildables = cyclops.GetAllComponentsInChildren<MyCyclopsBuildable>();
    // Searching from parent to child would return the monobehaviors in the Cyclops they couldn't find themselves
```

Because of these complications, a new design pattern was made to help link Buildables with their parent Cyclops.  
You will see [this pattern](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/blob/master/MoreCyclopsUpgrades/API/Buildables/BuildableManager.cs) used in the [CyclopsNuclearReactor](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/blob/master/CyclopsNuclearReactor/CyNukeManager.cs) and [CyclopsBioReactor](https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/blob/master/CyclopsBioReactor/Management/BioAuxCyclopsManager.cs).

The pattern would go on to have a few more uses, but this is where it started.