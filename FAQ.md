<h2 align="center">Why are my variables not synced?<br></h2>
There may be multiple reasons for this, but the most common solutions are:<br><br>

- **1**. Making sure your <code>SyncedEntry</code> variables are not prefixed with the <code>static</code> keyword.
- **2**. Referencing via `.Instance` and not through other means.
```cs
// GOOD
if (MyConfig.Instance.EXAMPLE_VAR)

// BAD
if (MyConfig.Default.EXAMPLE_VAR)
if (Plugin.MyConfig.EXAMPLE_VAR)
```
- **3**. Only using synced variables once the sync has completed.
   - Use the `SyncComplete` event if necessary.

<p>If these don't solve your problem, please make an issue as it could possibly be a bug.

<br>
<h3 align="center"> If your problem is still not fixed or is not covered, please join the discord where I can help you further.