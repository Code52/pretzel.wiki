You have two options to create plugin for Pretzel: reference [Pretzel.Logic](https://www.nuget.org/packages/Pretzel.Logic/) or use [ScriptCs](https://scriptcs.net) by installing Pretzel.ScriptCs: [GitHub](https://github.com/Code52/pretzel/releases) | [Chocolatey](https://chocolatey.org/packages/pretzel.scriptcs).

After that you have to implement one of the available interfaces:
- ITransform: called after the site compilation
- IContentTransform: called during compilation for each page
- ISiteEngine + SiteEngineInfoAttribute: new template engine
- IFilter: new filter, usable in your pages
- ITag: new tag / block, usable in your pages
- [IHaveCommandLineArgs](https://github.com/Code52/pretzel/blob/master/src/Pretzel.Logic/Extensibility/IHaveCommandLineArgs.cs): your plugins have his own command line arguments; [Example](https://github.com/Code52/pretzel/blob/master/src/Pretzel.Logic/Extensibility/Extensions/AzureHostSupport.cs)
- IBeforeProcessingTransform: allow to add modify posts and pages before processing