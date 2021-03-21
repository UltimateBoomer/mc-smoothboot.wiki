If you are a mod developer, you can include Smooth Boot in your workspace.
This makes Minecraft launch faster and smoother, which makes mod development more efficient.

To use Smooth Boot, add the following to your `build.gradle` dependencies. There are two methods:

## Jitpack (new)

### Fabric

```
modRuntime "com.github.ultimateboomer:mc-smoothboot:{smoothboot_version}"
```

## JCenter (legacy)

### Fabric

```
modRuntime "io.github.ultimateboomer:smoothboot-fabric:{smoothboot_version}"
```

### Forge

```
runtime fg.deobf('io.github.ultimateboomer:smoothboot-forge:{smoothboot_version}')
```

Replace `smoothboot_version` to the desired Smooth Boot version.
The version should be in the format of `{minecraft_version}-{mod_version}`.
You can find the available versions [here](https://bintray.com/ultimateboomer/maven).

Note: the latest versions may not be on the Curseforge page if it does not add new features/bugfixes that are relevant for normal use.