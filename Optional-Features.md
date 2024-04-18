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
CSync includes a decent amount of handy events you can hook into if needed.\
Here is an example of how you would subscribe to one of these.

**NOTE**: You can subscribe to events anywhere within the constructor - the example below is personal preference.
```cs
public ExampleConfig(ConfigFile cfg) : base("MyModName") {
    ConfigManager.Register(this);

    SyncComplete += DoSomethingAfterSync;
    SyncReverted += DoSomethingAfterRevert;

    SyncRequested += DoSomethingOnRequest;
    SyncReceived += DoSomethingOnReceive;

    // Bind entries etc.
}
```

### Event List
While some of these were introduced in `v2.x.x`, they were of the [EventHandler](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler?view=net-8.0) type and less intuitive compared to [Actions](https://learn.microsoft.com/en-us/dotnet/api/system.action-1?view=net-8.0).\
Essentially, the syntax `(object sender, EventArgs e)` is no longer needed.

The examples below should show you how to easily use the new `v3.0.0` events.

<details>
  <summary><code>SyncComplete</code></summary>
<p>Invoked when synchronization finishes, even if the host disabled it.<br>
To subscribe to this event, a <code>bool</code> parameter is required.</p>

```cs
void DoSomethingAfterSync(bool success) {
    if (!success) {
        // Handle fail
        return;
    }

    // Succeeded
}
```
</details>

<details>
  <summary><code>SyncReverted</code></summary>
<p>Invoked whenever the client instance is set back to default and is no longer synced.<br>
No parameters are required to subscribe to this event.

```cs
void DoSomethingAfterRevert() {
   // Your logic here
}
```
</details>

<details>
  <summary><code>SyncRequested</code></summary>
<p>Invoked on the host when a client requests to sync.<br>
To subscribe to this event, a <code>ulong</code> parameter is required.

```cs
void DoSomethingOnRequest(ulong clientId) {
    // Your logic here
}
```
</details>

<details>
  <summary><code>SyncReceived</code></summary>
<p>Invoked on the client when they receive the host config.<br>
No parameters are required to subscribe to this event.

```cs
void DoSomethingOnReceive() {
    // Your logic here
}
```
</details>

# Resyncing the config
> [!WARNING]
> This feature is only available in v3.1.0 and above, which is not yet released.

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