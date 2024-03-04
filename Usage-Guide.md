# 1. Creating a serializable config
To begin, we will create a new config class (or edit your existing one) and make it inherit from `SyncedConfig`.<br>
We must then add the `[DataContract]` attribute for this to be synced with clients.

```cs
[DataContract]
public class ExampleConfig : SyncedConfig<ExampleConfig>
```

Within this class, we can begin writing out our config entries that we want to sync using `SyncedEntry`.<br>
We must also mark them with the `[DataMember]` attribute for the serializer to recognize them.

```cs
[DataContract]
public class ExampleConfig : SyncedConfig<ExampleConfig> {
    public ConfigEntry<float> DISPLAY_DEBUG_INFO { get; private set; }

    [DataMember] public SyncedEntry<float> MOVEMENT_SPEED { get; private set; }
    [DataMember] public SyncedEntry<float> CLIMB_SPEED { get; private set; }
}
```

# 2. Binding config entries
Before binding, we must do a few things.<br>
To begin, make sure your config constructor implements `base()` with the GUID of your mod.
```cs
public ExampleConfig(ConfigFile cfg) : base("MyModName")
```

Then, add the following line at the top of this constructor.
```cs
ConfigManager.Register(this);
```

We can now bind our entries to the BepInEx config file like usual, however we will use the dedicated `BindSyncedEntry` instead - this is an extension method provided by CSync.

```cs
public ExampleConfig(ConfigFile cfg) : base("MyModName") {
    ConfigManager.Register(this);

    MOVEMENT_SPEED = cfg.BindSyncedEntry("Movement", "fMovementSpeed", 4.1f,
        "The base speed at which the player moves."
    );
}
```

3. Specify BepInEx dependency
It is recommended you inform **BepInEx** that you depend upon **CSync**.<br>
You can do this by adding a `BepInDependency` attribute and specifying the GUID of this library. 

```cs
[BepInPlugin(PluginInfo.Guid, PluginInfo.Name, PluginInfo.Version)]
[BepInDependency("io.github.CSync")]
public class MyPlugin : BaseUnityPlugin
```