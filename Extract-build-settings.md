# Extract build settings

Phoenx can extract all build settings of any `xcodeproj` file into separate `xcconfig` files per target. These files can then be used to setup the project to only use `xcconfig` files for build settings.

```
phoenx project extract
```

Phoenx will create a new folder called `xcconfig` that contains subfolders for each target in which you will find the `xcconfig` files for each build configuration. The project build settings will be extracted directly into the `xcconfig` folder.