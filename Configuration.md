The configuration of a website is stored in the file ```_config.yml``` the contents of this file:

```
pretzel: 
    engine: liquid
```

The engine used for managing the website is liquid in this example.
## Exclude
Exclude items from being included when (re)generating the site (bake and taste command)
```
exclude:
  - .gitignore
  - .git
  - taste.bat
  - Pretzel.exe
```
Where the excluded file is part of the path of a file. So `- example` would not include any file that contains `example` in the file or folder name.