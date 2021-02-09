The `Mod` class is used to store information about mods, this includes:
* Name
* List of loaded assemblies
* List of loaded bundles
* Mod path

It also includes methods for gathing assemblies and bundles however these can be avoided entirely but using the functions in UULoaderMain if you want an easy but less efficient method.

***

### How to get the instance of a Mod
An instance of a Mod can be found by calling `UULoaderMain.GetModByName(string name)`. This will return the instance of the Mod or null if not found.

Name should be equivalent to the name given in mod.json

***

### Fields
* `string name` - Stores the given name of the mod
* `List<Mod.Assembly> assemblies` - Stores a list of all assemblies given by the mod (List of Mod.Assembly class)
* `List<Mod.Bundle> bundles` - Stores a list of all bundles given by the mod (List of Mod.Bundle class)
* `string modPath` - Stores the path to the mod (Does not include mod.json, this is just to the directory)

### Methods
* `Mod.Assembly GetAssemblyByName(string name)` - Will attempt to find an `Mod.Assembly` with `name` and return it if found or null.
* `Mod.Bundle GetBundleByName(string bundleName)` - Will attempt to find a `Mod.Bundle` with `name` and returns it if found or null. `Mod.Bundle`s can be used to easily locate loaded assets as they are automatically loaded if specified in the mod.json.
* `UnityEngine.AssetBundle GetAssetBundleByName(string bundleName)` - Will attempt to find an `AssetBundle` with `name` and return it if found or null. UnityEngine.AssetBundles can be used to locate assets that are not specified in the mod.json or other things you may want to do.
* `List<UnityEngine.Assetbundle> GetAssetBundles()` - Finds all loaded `Assetbundle`s in the mod instance.
* `UnityEngine.Object GetObjectFromBundle(string objectName, string bundleName)` - Will attempt to find a bundle by `bundleName` and then locate an object called `objectName` inside of it and return it as UnityEngine.Object. **WILL ONLY FIND LOADED ASSETS IN MOD.JSON**
* `UnityEngine.Object GetObject(string objectName)` - Will locate an object by the name of `objectName`, this will search all loaded bundles and is very inefficient. **WILL ONLY FIND LOADED ASSETS IN MOD.JSON**


[Next Mod.Bundle Class](https://github.com/johnnyg-git/UULoader/wiki/Mod.Bundle-Class)