Your Cyclops Charger is a new class where you will add all the code that will provide energy for the Cyclops to consume.

Create a new class that inherits from `CyclopsCharger`.
```CS
using MoreCyclopsUpgrades.API;
using MoreCyclopsUpgrades.API.Charging;

internal class MySubCharger : CyclopsCharger
{
}
```

There are 6 `abstract` members you will need to implement from here.
Member|Notes
-|-
TotalReserveEnergy|If the charger has its own store of energy, return the total available reserve power; Otherwise return `0f`.
GenerateNewEnergy|Produce power for the Cyclops using energy from the environment.
DrainReserveEnergy|Produce power for the Cyclops taking energy from the limited, internal reserves of this charger.
StatusSprite|The sprite to use for the power indicator icon. Only displayed when `ShowStatusIcon` is true.
StatusText|Any short text to display under the power indicator icon. Only displayed when `ShowStatusIcon` is true.
StatusTextColor|The color to use for the text displayed under the power indicator icon. Only displayed when `ShowStatusIcon` is true.

Implementing this class will get your charger working with the MCU Power Indicator Icons, which display realtime info about which chargers are currently providing the cyclops with energy.