You specify how your project should look like and Phoenx generates it for you. No more merge conflicts, no more messed up build settings, no more missing schemes.

### Step 1: Extract build settings

Xcode can load build settings for a project from configuration files (`xcconfig` files). Phoenx can extract your project's build settings into separate `xcconfig` files. Just run 

```phoenx project extract```

in the folder where your `xcodeproj` file is located. You will find the configuration files in a new sub folder called `xcconfig`.

### Step 2: Create pxproject file
