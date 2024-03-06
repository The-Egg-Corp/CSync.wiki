# Setting up CSync
There are two ways to depend upon **CSync**, but I recommend using the [NuGet package](https://www.nuget.org/packages/Owen3H.BepInEx.CSync).<br>
This will automatically include both an assembly reference and documentation as opposed to doing it manually.

## NuGet (Recommended)
**1**. Open the terminal in Visual Studio.<br>
**2**. Run the following command.
  ```console
  dotnet add package Owen3H.BepInEx.CSync
  ```

Alternatively, you can install it visually via the **NuGet** package manager.

**1**. Head to `Project > Manage NuGet Packages`.<br>
**2**. Search and select the `Owen3H.BepInEx.CSync` package.<br>
**3**. Choose the latest version and hit Install.

## Manual Reference
**1**. Download the latest version of this library.<br>
**2**. Extract the zip into your game directory root.<br>
**3**. In your mod's project, add an Assembly Reference to `../BepInEx/plugins/CSync/CSync.dll`.<br>

