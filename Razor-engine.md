Razor is one of the supported template engines.

You have an example of the syntax on the default [index](https://github.com/Code52/pretzel/blob/master/src/Pretzel.Logic/Resources/Razor/Index.cshtml) page, the [layout](https://github.com/Code52/pretzel/blob/master/src/Pretzel.Logic/Resources/Razor/Layout.cshtml) or the [rss feed](https://github.com/Code52/pretzel/blob/master/src/Pretzel.Logic/Resources/Razor/Rss.cshtml).

Don't hesitate to launch a `pretzel create newsite --t=razor` and study the files generated.

The filters are used like this:
```
@Filter.PrettifyUrl(\"http://mysite.com/index.html\")
@Filter.Slugify(\".ASP.NET MVC\")
```

Config data like this:
```
@Model.Site.Config["author"]
```
