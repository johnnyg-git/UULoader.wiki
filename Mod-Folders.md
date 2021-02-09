Each mod folder must contain a `mod.json`, if it does not then nothing will be loaded inside of it

Each mod folder must not be contained inside of another mod folder.

***
### mod.json setup
A mod.json must be called exactly mod.json, this is a requirement for it to be found. It must also be conforming to json syntax and contain atleast the `stringname` identifier

It may also contain these identifiers:
* `List<Mod.Assembly> assemblies`
* `List<Mod.Bundle bundles`

***
### Example Mod Folder Layout
```
>Game Directory
    >UULoader
        >Mods
            >ExampleModFolder
                >mod.json
                >UUExampleMod.dll
                >UUExampleModBundle.bundle
```

***
### Example mod.json
```json
{
	"name": "Example Mod",
	"assemblies": [
		{
			"assembly": "UUExampleMod.dll"
		},
		{
			"assembly": "ExampleLibrary.dll"
		}
	],
	"bundles": [
		{
			"bundle": "UUExampleBundle.bundle",
			"assets": [
				"ExampleObject.prefab",
				"ExampleMaterial.mat",
				"ExamplePicture.png"
			]
		},
		{
			"bundle": "UUExampleBundle2.bundle",
			"assets": [
				"ExampleObject21.prefab",
				"ExampleTexture.jpg"
			]
		}
	]
}
```