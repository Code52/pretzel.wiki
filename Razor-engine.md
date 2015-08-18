Razor is one of the supported template engines.

You have an example of the syntax on the default [index](https://github.com/Code52/pretzel/blob/master/src/Pretzel.Logic/Resources/Razor/Index.cshtml) page or on the [layout](https://github.com/Code52/pretzel/blob/master/src/Pretzel.Logic/Resources/Razor/Layout.cshtml).

The filters are used like this:
```
@Filter.PrettifyUrl(\"http://mysite.com/index.html\")
@Filter.Slugify(\".ASP.NET MVC\")
```
