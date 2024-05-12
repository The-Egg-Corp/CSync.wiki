<p align="center">
  <img width="230" height="230" src="https://gcdn.thunderstore.io/live/repository/icons/Owen3H-CSync-2.2.4.png.256x256_q95.png">
</p>
<p align="center">
This wiki showcases how to setup and use the library and its features.<br>
<b>NOTE</b>: This documentation refers to v2.0.0 and higher.<br><br>
CSync will work automatically with games that use Unity NGO.<br>
Games with custom networking (Valheim, ROR2) are <b>not</b> supported yet!
</p>

<h2 align="center">FAQ</h2>
<p align="center"> <b>Q</b>: Why are my variables not synced?<br>
<b>A</b>: There may be multiple reasons for this, but the most common solutions are:<br><br>
<b>1</b>. Making sure your <code>SyncedEntry</code> variables are not prefixed with the <code>static</code> keyword.<br>
<b>2</b>. Referencing via <code>.Instance</code>. Good: <code>if (Config.Instance.EXAMPLE_VAR)</code>. Bad: <code>if (Plugin.Config.EXAMPLE_VAR)</code><br>
<b>3</b>. Only using synced variables once the sync has completed. Use the <code>SyncComplete</code> event if necessary.

<p align="center">If these don't solve your problem, please make an issue as it could possibly be a bug.

<br>
<h2 align="center"> If your problem is still not fixed or is not covered, please join the discord where I can help you further.