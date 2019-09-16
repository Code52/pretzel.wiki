All extensions must have the explicit `Export` attribute and not just inherit from the interface.
Example:
``` cs
[Export(typeof(IAdditionalIngredient))]
[Export(typeof(IHaveCommandLineArgs))]
public class AzureHostSupport : IAdditionalIngredient, IHaveCommandLineArgs
```

`ISiteEnginInfo` and `ICommandInfo` doesn't exists anymore, you just have to use the corresponding attributes `SitenEnginInfoAttribute` and `CommandInfoAttribute`.

ScriptCs isn't working anymore (but will be replaced).