To start off, you must make a class that inherits from `ModModule`. This is done so that the mod loader can find your class and create an instance of it when needed. (This class cannot be static however it does not matter if it is public or private)

`ModModule` inherits from `MonoBehaviour` and an instance will be created as soon as the Mod Loader has loaded and all modded assets are loaded. This means that you will have straight access to the main Unity thread and all aspects of a `MonoBehaviour` such as Update, Awake and all the rest. 

## **WARNING - THERE IS CURRENTLY A BUG WITH THE START METHOD CAUSING A CRASH, PLEASE DO NOT USE THIS IN ANY MODMODULES**

Example:
```cs
public class Example : ModModule
{
    void Awake()
    {
        print("Awake ran");
    }

    void Update()
    {
        print("Update");
    }
}
```
[More advanced example](https://github.com/johnnyg-git/UULoader/tree/main/UULoader/UUExampleMod)

[Next: Mod Class](https://github.com/johnnyg-git/UULoader/wiki/Mod-Class)