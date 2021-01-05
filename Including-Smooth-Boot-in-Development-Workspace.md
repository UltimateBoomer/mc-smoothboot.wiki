Smooth Boot is available on JCenter. If you are a mod developer, you can include Smooth Boot in your workspace.
This makes Minecraft launch faster and smoother, which makes developing mods more efficient.

To use Smooth Boot, add the following to your `build.gradle` dependencies:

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