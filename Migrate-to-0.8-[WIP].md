All extensions must have the explicit `Export` attribute and not just inherit from the interface.
Example:
``` cs
// TODO
```

`ISiteEnginInfo` and `ICommandInfo` doesn't exists anymore, you just have to use the corresponding attributes `SitenEnginInfoAttribute` and `CommandInfoAttribute`.