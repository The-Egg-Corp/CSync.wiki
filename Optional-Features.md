# Allow host to control syncing.
Some mod authors may want to let the host decide if the clients can use their own configs.
To do this, you can use the `EnableHostSyncControl` method.
```cs
[DataMember] public SyncedEntry<bool> SYNC_TO_CLIENTS { get; private set; }

public void ExampleConfig(ConfigFile cfg) : base("MyModName") {
    ConfigManager.Register(this);
    
    SYNC_TO_CLIENTS = NewSyncedEntry(ConfigCategory.GENERAL, "bSyncToClients", true,
            "As the host, should clients be forced to use our config values?\n" +
            "Setting this to `false` will allow clients to use their own config."
    );
    
    // This MUST be called after binding the entry.
    EnableHostSyncControl(SYNC_TO_CLIENTS);
}
```

# Subcribing to Events
CSync includes a decent amount of handy events you can hook into if you need.

**SyncComplete** - Invoked when synchronization finishes, even if the host disabled it.
**SyncReverted** - Invoked whenever the client instance is set back to default and is no longer synced.
**SyncRequested** - Invoked on the host when a client requests to sync.
**SyncReceived** - Invoked on the client when they receive the host config.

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