# Allow host to control syncing.
Some mod authors may want to let the host decide if the clients can use their own configs.\
To do this, you can use the `EnableHostSyncControl` method.

> [!NOTE]
> This feature is only available in v2.2.0 and above.

```cs
[DataMember] public SyncedEntry<bool> SYNC_TO_CLIENTS { get; private set; }

public void ExampleConfig(ConfigFile cfg) : base("MyModName") {
    ConfigManager.Register(this);
    
    SYNC_TO_CLIENTS = cfg.BindSyncedEntry(ConfigCategory.GENERAL, "bSyncToClients", true,
            "As the host, should clients be forced to use our config values?\n" +
            "Setting this to `false` will allow clients to use their own config."
    );
    
    // This MUST be called after binding the entry.
    EnableHostSyncControl(SYNC_TO_CLIENTS);
}
```

# Subcribing to Events
CSync includes a decent amount of handy events you can hook into if needed.

`SyncComplete` - Invoked when synchronization finishes, even if the host disabled it. (>=2.0.0)\
`SyncReverted` - Invoked whenever the client instance is set back to default and is no longer synced. (>=2.1.0)\
`SyncRequested` - Invoked on the host when a client requests to sync. (>=2.2.0)\
`SyncReceived` - Invoked on the client when they receive the host config. (>=2.2.0)

Here is an example of how you would subscribe to one of these.
```cs
public ExampleConfig(ConfigFile cfg) : base("MyModName") {
    ConfigManager.Register(this);
    SyncComplete += DoSomethingAfterSync;

    // Bind entries etc.
}

void DoSomethingAfterSync(object s, EventArgs e) {
    // Run some logic here
}
```

# Resyncing the config
> [!NOTE]
> This feature is only available in v2.3.0 and above.

Once the initial config synchronization has finished after the client joins, you are able to do this again for your own mod.

While the initial sync will usually be enough, there may be edge cases where this is useful.\
For example if the clients fall out of sync with the host for whatever reason, you can simply call it like so.
```cs
[HarmonyPostfix]
[HarmonyPatch("ExampleMethod")]
static void DoSomething() {
    // Your code here

    Plugin.Config.Resync();
}
```