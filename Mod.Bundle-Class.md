The `Mod.Bundle` class is rather simple, it is used to store bundle information and loaded AssetBundles and objects.

***
### How to get an instance of a Mod.Bundle
An instance of a `Mod.Bundle` can be found through 2 methods, you will either use an instance of `Mod` and call `GetBundleByName(string bundleName)` [(More info here)](https://github.com/johnnyg-git/UULoader/wiki/Mod-Class)

Or you will call `UULoaderMain.GetBundle(string bundleName)`. This static method will search all mods for the specific bundle, this is not recommended though however as if any bundles have the same name then it may return the wrong one.

***
### Fields
* `string bundle` - Name of the bundle
* `string[] assets` - Used to store all assets that should be located by the mod loader, mainly used to store info in the mod.json
* `UnityEngine.AssetBundle loadedBundle` - The loaded AssetBundle
* `List<UnityEngine.Object> loadedAssets` - All successfully loaded assets from the bundle

### Methods
* `UnityEngine.Object GetObject(string objectName)` - Will attempt to find a specific loaded asset by the name of `objectName`
* `bool Contains(string objectName)` - Will check if the bundle contains any loaded assets by the name of `objectName`

[Next: Mod Folders](https://github.com/johnnyg-git/UULoader/wiki/Mod-Folders)