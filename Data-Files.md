You can add additional data files to be able to access it from your templates. It supports `.yml` files. Feel free to use it in addition for `_config.yml` variables.

## How to use

**Step 1:** Create `_data` folder at your website structure.

**Step 2:** Add some ``.yml` file(-s) there. For example, let's create for website tags some readble titles. So we create `tags.yml` file.

```yml
tag1:
    title: Some cool tag 1

tag2:
    title: Some cool tag 2

tag3:
    title: Some cool tag 3
```

**Step 3:** Now you're able to access this data at page template through `site.data` property. For our example it would be `site.data.tags`.

```liquid
Tag1 is {{ site.data.tags["tag1"] }}
```

You can do that with other names. For example, if you add `test1.yml`, `test2.yml` (and so on) files at `_data` folder, you'll be able to access it with `site.data` as `site.data.test1`, `site.data.test2` etc.