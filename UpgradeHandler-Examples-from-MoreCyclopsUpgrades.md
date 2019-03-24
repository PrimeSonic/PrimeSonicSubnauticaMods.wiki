The following are examples straight from the source code of `MoreCyclopsUpgrades` that show how all the simple upgrade modules are registered using the same external system that is available to other mods.

---

From the `UpgradeManager` class.
```CSharp

PowerManager powerManager = this.Manager.PowerManager;

RegisterOneTimeUseHandlerCreator(() =>
{
    var efficiencyUpgrades = new TieredUpgradesHandlerCollection<int>(0)
    {
        LoggingName = "Engine Upgrades Collection"
    };
    TieredUpgradeHandler<int> engine1 = efficiencyUpgrades.CreateTier(TechType.PowerUpgradeModule, 1);
    engine1.LoggingName = "Engine Upgrade Mk1";
    TieredUpgradeHandler<int> engine2 = efficiencyUpgrades.CreateTier(CyclopsModule.PowerUpgradeMk2ID, 2);
    engine2.LoggingName = "Engine Upgrade Mk2";
    TieredUpgradeHandler<int> engine3 = efficiencyUpgrades.CreateTier(CyclopsModule.PowerUpgradeMk3ID, 3);
    engine3.LoggingName = "Engine Upgrade Mk3";

    powerManager.EngineEfficientyUpgrades = efficiencyUpgrades;
    return efficiencyUpgrades;
});

RegisterOneTimeUseHandlerCreator(() =>
{
    var speed = new UpgradeHandler(CyclopsModule.SpeedBoosterModuleID)
    {
        MaxCount = 6,
        LoggingName = "SpeedBooster",
        OnFirstTimeMaxCountReached = () =>
        {
            ErrorMessage.AddMessage(CyclopsSpeedBooster.MaxRatingAchived);
        }
    };
    powerManager.SpeedBoosters = speed;
    return speed;
});

```

From the `QPatch` class.
```CSharp

UpgradeManager.RegisterReusableHandlerCreator(() =>
{
    return new UpgradeHandler(TechType.CyclopsShieldModule)
    {
        OnClearUpgrades = (SubRoot cyclops) => { cyclops.shieldUpgrade = false; },
        OnUpgradeCounted = (SubRoot cyclops, Equipment modules, string slot) => { cyclops.shieldUpgrade = true; },
    };
});

UpgradeManager.RegisterReusableHandlerCreator(() =>
{
    return new UpgradeHandler(TechType.CyclopsSonarModule)
    {
        OnClearUpgrades = (SubRoot cyclops) => { cyclops.sonarUpgrade = false; },
        OnUpgradeCounted = (SubRoot cyclops, Equipment modules, string slot) => { cyclops.sonarUpgrade = true; },
    };
});

UpgradeManager.RegisterReusableHandlerCreator(() =>
{
    return new UpgradeHandler(TechType.CyclopsSeamothRepairModule)
    {
        OnClearUpgrades = (SubRoot cyclops) => { cyclops.vehicleRepairUpgrade = false; },
        OnUpgradeCounted = (SubRoot cyclops, Equipment modules, string slot) => { cyclops.vehicleRepairUpgrade = true; },
    };
});

UpgradeManager.RegisterReusableHandlerCreator(() =>
{
    return new UpgradeHandler(TechType.CyclopsDecoyModule)
    {
        OnClearUpgrades = (SubRoot cyclops) => { cyclops.decoyTubeSizeIncreaseUpgrade = false; },
        OnUpgradeCounted = (SubRoot cyclops, Equipment modules, string slot) => { cyclops.decoyTubeSizeIncreaseUpgrade = true; },
    };
});

UpgradeManager.RegisterReusableHandlerCreator(() =>
{
    return new UpgradeHandler(TechType.CyclopsFireSuppressionModule)
    {
        OnClearUpgrades = (SubRoot cyclops) =>
        {
            CyclopsHolographicHUD fss = cyclops.GetComponentInChildren<CyclopsHolographicHUD>();
            if (fss != null)
                fss.fireSuppressionSystem.SetActive(false);
        },
        OnUpgradeCounted = (SubRoot cyclops, Equipment modules, string slot) =>
        {
            CyclopsHolographicHUD fss = cyclops.GetComponentInChildren<CyclopsHolographicHUD>();
            if (fss != null)
                fss.fireSuppressionSystem.SetActive(true);
        },
    };
});

```

Remember, you can always inherit from `UpgradeHandler` and extend it to better fit your needs.