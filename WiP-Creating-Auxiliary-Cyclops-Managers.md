https://github.com/PrimeSonic/PrimeSonicSubnauticaMods/blob/master/MoreCyclopsUpgrades/API/General/IAuxCyclopsManager.cs

```CSharp
MCUServices.Register.AuxCyclopsManager<Zapper>((SubRoot cyclops) =>
{
    return new Zapper(zapper.TechType, cyclops);
});
```

```CSharp
internal class Zapper : IAuxCyclopsManager
```